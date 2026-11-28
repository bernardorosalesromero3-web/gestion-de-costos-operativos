Gestión de costos operativos en un proyecto de construcción

Prueba técnica de Ciencia de Datos. El objetivo es entender si los precios de algunas materias primas explican el costo de adquisición de dos tipos de equipos de construcción, y usar lo que se encuentre para proyectar esos costos en los meses del proyecto, con su rango de incertidumbre.

Es un proyecto en construcción. Soy científico de datos para los negocios en etapa inicial de carrera, así que dejo explícito qué hice, por qué lo hice y qué limitaciones tiene. Cualquier comentario o corrección es bienvenido.

Planteamiento del caso

Una empresa constructora ha tenido desviaciones presupuestales recurrentes porque no logra anticipar el precio de dos equipos críticos. La gerencia sospecha que ese precio se relaciona con ciertas materias primas, pero no tiene un modelo que lo respalde ni sabe cuáles insumos son realmente determinantes.

Preguntas que busco responder:

¿Qué materias primas explican el precio de cada equipo y cuáles son ruido?
¿Cuánto costará cada equipo en los próximos meses y con qué margen de error?
¿Cómo hacer que este proceso sea reproducible y fácil de actualizar?
Enfoque

El análisis sigue el orden de un proyecto de analítica normal: entender los datos, seleccionar variables, modelar, proyectar y comunicar.

Etapa	Herramienta	Por qué la elegí
Limpieza y alineación de series	pandas	Manejo de índices de fecha y unión de series por periodo
EDA	ydata-profiling, statsmodels	Reporte inicial rápido, más tendencia, estacionalidad y autocorrelación de las series
Selección de variables	statsmodels (ADF, Granger, cointegración)	Entrega significancia estadística, no solo importancia de variables
Contraste de la selección	SALib, causal-learn o tigramite	Segunda mirada para revisar si las variables elegidas se sostienen
Modelo y pronóstico	statsmodels (SARIMAX o VECM)	Devuelve el pronóstico con intervalos de confianza
Modelos de comparación	Prophet, CatBoost, Optuna	Línea base para saber si el modelo principal realmente aporta
Incertidumbre	Simulación Monte Carlo con numpy	Da una distribución de costos con percentiles útiles para presupuestar
Monitoreo	Cartas de control Shewhart	Detecta cuándo los residuos indican que hay que reentrenar
Agente de IA	SDK de anthropic con tool use, streamlit	Permite consultar resultados y combinarlos con contexto de mercado
Plataforma	Databricks, Delta, MLflow	Ejecución, almacenamiento por capas y registro de experimentos.

gestion-de-costos-operativos/
├── README.md
├── informe/                  # Informe con los títulos solicitados
├── notebooks/
│   ├── 01_eda.py
│   ├── 02_seleccion_variables.py
│   ├── 03_modelo_pronostico.py
│   ├── 04_montecarlo.py
│   └── 05_agente.py
├── src/                      # Funciones reutilizables
├── arquitectura/             # Diagrama de la arquitectura en la nube
├── requirements.txt
└── .gitignore
