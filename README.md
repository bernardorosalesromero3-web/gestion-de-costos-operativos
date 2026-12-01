# Gestión de costos operativos en un proyecto de construcción

Prueba técnica de Ciencia de Datos. El objetivo es entender si los precios de algunas materias primas explican el costo de adquisición de dos tipos de equipos de construcción, y usar lo que se encuentre para proyectar esos costos en los meses del proyecto, con su rango de incertidumbre.

Es un proyecto en construcción. Soy científico de datos para los negocios en etapa inicial de carrera, así que dejo explícito qué hice, por qué lo hice y qué limitaciones tiene. Cualquier comentario o corrección es bienvenido.

## Planteamiento del caso

Una empresa constructora ha tenido desviaciones presupuestales recurrentes porque no logra anticipar el precio de dos equipos críticos. La gerencia sospecha que ese precio se relaciona con ciertas materias primas, pero no tiene un modelo que lo respalde ni sabe cuáles insumos son realmente determinantes.

Preguntas que busco responder:

1. ¿Qué materias primas explican el precio de cada equipo y cuáles son ruido?
2. ¿Cuánto costará cada equipo en los próximos meses y con qué margen de error?
3. ¿Cómo hacer que este proceso sea reproducible y fácil de actualizar?

## Datos

Cuatro tablas en Databricks (esquema `gco`): precios diarios de las materias primas X, Y y Z, y el histórico de precios de los dos equipos. Las uní por fecha con un `FULL OUTER JOIN` en la vista `gco.precios_unificados`.

- 3,530 días completos, del 2010-01-04 al 2023-08-31.
- Al agregar por mes quedan 163 retornos mensuales.
- Validé que la unión no alterara los datos: 0 diferencias en `price_x` contra el histórico original.

## Enfoque

El análisis sigue el orden de un proyecto de analítica normal: entender los datos, seleccionar variables, modelar, proyectar, validar y comunicar.

| Etapa | Herramienta | Por qué la elegí |
|---|---|---|
| Unión y limpieza de series | SQL, pandas | Unir las cuatro tablas por fecha y trabajar con índices de fecha |
| Estacionariedad | statsmodels (ADF) | Los precios en nivel no son estacionarios; se modela con retornos logarítmicos |
| Selección de variables | causal-learn (PC Algorithm) | Distingue causas directas de correlaciones; incorpora una regla previa: un equipo no puede causar el precio de una materia prima |
| Modelo por equipo | statsmodels (OLS) | Simple y con coeficientes interpretables: cuánto se mueve el equipo cuando se mueve un insumo |
| Sensibilidad | SALib (Morris, Sobol, FAST, Delta, PAWN) | Cinco métodos independientes para confirmar qué insumo domina |
| Proyección con incertidumbre | Bootstrap conjunto por mes (numpy) | No supone normalidad y conserva la correlación entre insumos |
| Validación | Origen móvil contra pronóstico ingenuo | Dice cuántos meses hacia adelante se puede confiar en la proyección |
| Plataforma | Databricks, Delta | Ejecución y almacenamiento de resultados por capas |

### Decisiones de método

- **Retornos logarítmicos.** Las pruebas ADF no rechazan la no estacionariedad de ninguno de los precios en nivel (p entre 0.20 y 0.39), pero sí la de los retornos (p cercano a 0).
- **Frecuencia mensual.** A nivel diario el mismo modelo explica poco (R² de 0.14 y 0.16). El precio de Y se repite en el 55.5% de los días y hay un rezago de aproximadamente un mes entre Y y el Equipo 1. Al agregar por mes, el R² sube a 0.89 y 0.81. El PC arroja las mismas relaciones en diario y en mensual.
- **Proyección por bootstrap.** En cada simulación se sortea un mes histórico completo (retornos de los insumos y residuo del modelo), se acumulan los retornos y se vuelve a nivel de precio con el último dato observado.
- **Validación con origen móvil.** En cada fecha se reajusta el modelo solo con la información disponible, se proyecta y se compara contra lo que ocurrió, frente a un pronóstico ingenuo que repite el último precio.

## Resultados

**Qué explica a cada equipo**

| Equipo | Insumos relevantes | R² mensual | Lectura |
|---|---|---|---|
| Equipo 1 | Y | 0.886 | El coeficiente de Y es 0.987: casi se traslada completo |
| Equipo 2 | Y y Z | 0.806 | Coeficientes de 0.250 (Y) y 0.749 (Z); Z explica cerca del 89% de la varianza (Sobol S1: 0.887 contra 0.113 de Y) |

X no aparece como causa directa de ningún equipo, ni con alpha de 0.05 ni de 0.01.

**Proyección (semilla 42, último dato de agosto de 2023)**

| Equipo | Último precio | Mes 3 (P10 a P90) | Mes 6 (P10 a P90) |
|---|---|---|---|
| Equipo 1 | 451.73 | 387 a 527 | 364 a 558 |
| Equipo 2 | 955.35 | 841 a 1,084 | 796 a 1,146 |

**Horizonte.** Con un error porcentual tolerado de 15% (parámetro ajustable), el horizonte confiable es de 4 meses para el Equipo 1 y de 7 para el Equipo 2. Recomiendo 4 meses, el más conservador, y tratar lo que va más allá como escenario indicativo.

## Limitaciones

- **El modelo no supera al pronóstico ingenuo en exactitud puntual.** Para proyectar hay que simular también los insumos, y su futuro no se conoce, así que el modelo no agrega información sobre la tendencia. Su valor está en cuantificar la incertidumbre, explicar qué insumo mueve cada equipo y calcular escenarios condicionales (por ejemplo, qué pasa con el equipo si Y sube 10%).
- **Las bandas son algo optimistas.** El intervalo P10 a P90 debería contener el valor real el 80% de las veces; en la validación lo hace entre el 48% y el 79%, según el equipo y el horizonte.
- **Pocos datos mensuales.** 163 observaciones y 34 orígenes de validación por horizonte, traslapados entre sí, así que las coberturas medidas son ruidosas.
- **El PC puede ser inestable.** Con otros parámetros o frecuencias podría cambiar la orientación de algunas aristas; por eso se usa una regla previa y se comprobó la robustez con dos frecuencias y dos niveles de alpha.

## Mejoras pendientes

- Modelo de corrección de errores (ECM): Y con Equipo 1 y Z con Equipo 2 parecen cointegradas.
- Rezago de un mes del insumo (correlación de 0.27 entre Y rezagada y Equipo 1).
- Volatilidad variable (GARCH o bootstrap por régimen) para corregir la cobertura por debajo de la nominal.
- Comparar contra ARIMAX y Prophet con las mismas métricas de validación.
- Reentrenamiento y alerta automática cuando el error reciente supere el umbral.

## Arquitectura en la nube

Propuesta en AWS con Databricks como núcleo: los CSV entran a S3, un job mensual de Databricks recalcula el modelo y deja los resultados en tablas Delta (bronze, silver y gold), registra el error en MLflow y lanza una alerta si supera el umbral. Un dashboard consulta las tablas gold mediante un SQL Warehouse. IAM, KMS, Unity Catalog y CloudWatch cubren permisos, cifrado y monitoreo.

Es un diseño y no un despliegue: no se creó infraestructura ni se estimó costo. El diagrama y la tabla de equivalencias con Azure y GCP están en `arquitectura/`.

## Agente de IA (extra, fuera de la arquitectura)

El notebook incluye un agente con el SDK de Anthropic que consulta las tablas de resultados, calcula escenarios y puede buscar contexto de mercado. Toda cifra sale de las tablas, no del modelo de lenguaje. La llave de la API se guarda en Databricks Secrets y nunca en el código. Queda como complemento, no forma parte de la arquitectura propuesta.

## Estructura del repositorio

```
gestion-de-costos-operativos/
├── README.md
├── informe/                  # Informe con los títulos solicitados
├── notebooks/
│   └── Unión_de_datos_operativos # Unión de las tablas (vista gco.precios_unificados)
│   └── gestion_costos_operativos.ipynb   # Análisis completo, de los datos al agente
├── sql/                      # Unión de las tablas (vista gco.precios_unificados)
├── arquitectura/             # Diagrama de la arquitectura en la nube
├── requirements.txt
└── .gitignore
```

## Cómo reproducirlo

1. Cargar las cuatro tablas en el esquema `gco` de Databricks y crear la vista `gco.precios_unificados` con el SQL de `sql/`.
2. Abrir el notebook y ejecutarlo en orden. Los parámetros (frecuencia, alpha, horizonte, número de simulaciones, semilla y error máximo) están en el paso 2.
3. El paso 10 guarda los resultados como tablas `gco.proyeccion`, `gco.validacion`, `gco.modelos`, `gco.sensibilidad` y `gco.parametros`.
4. Para el agente, crear el secreto `anthropic_api_key` en el scope `gco`.
