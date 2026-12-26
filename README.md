# Dashboard de conversiones y análisis de campañas publicitarias

## Descripción del proyecto

Proyecto de analítica de datos desarrollado con Python, orientado al análisis del comportamiento de los usuarios en una plataforma educativa, mediante el seguimiento de visitas, registros y conversiones.

La solución integra información procedente de archivos de datos, servicios API y registros de campañas publicitarias, permitiendo construir un flujo de procesamiento y análisis para evaluar la evolución del tráfico, la adquisición de usuarios y la efectividad de las acciones de marketing.

El proyecto comprende actividades de extracción, transformación, limpieza, integración, cálculo de métricas y visualización de datos, con el propósito de convertir información operativa en indicadores útiles para la toma de decisiones.

## Objetivo

Analizar el comportamiento de los visitantes y su conversión en usuarios registrados, identificando tendencias, diferencias entre plataformas y posibles relaciones entre la actividad de marketing y los resultados obtenidos.

El análisis aborda los siguientes aspectos:

- :chart_with_upwards_trend: Evolución temporal de las visitas y los registros.
- :globe_with_meridians: Distribución del tráfico y las conversiones por plataforma.
- :money_with_wings: Cálculo de tasas de conversión.
- :robot: Identificación y exclusión de tráfico automatizado (bots).
- :loudspeaker: Integración de datos de campañas publicitarias y sus costos.
- :chart_with_upwards_trend: Análisis de la evolución de la actividad durante los períodos de ejecución de campañas.
- :bar_chart: Generación de indicadores y visualizaciones para interpretar el comportamiento de los usuarios.

## Tecnologías y herramientas utilizadas
- **Python:** lenguaje principal para el procesamiento y análisis de datos.
- **Pandas:** manipulación, transformación, agrupación e integración de DataFrames.
- **NumPy:** operaciones numéricas y cálculos.
- **Requests:** consumo de servicios API mediante solicitudes HTTP.
- **Matplotlib:** elaboración y exportación de gráficos.
- **Seaborn:** visualización y análisis gráfico.
- **Plotly:** generación de visualizaciones.
- **Python-dotenv:** administración de variables de entorno.
- **Jupyter Notebook:** desarrollo y documentación del flujo de análisis.
- **Git y GitHub:** control de versiones y documentación del proyecto.

## Instalación y configuración
### 1. Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd <NOMBRE_DEL_REPOSITORIO>
```

### 2. Crear un entorno virtual

```bash
python -m venv venv
```

Activar el entorno:

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### 3. Instalar las dependencias

```bash
pip install pandas numpy requests matplotlib seaborn plotly python-dotenv jupyter
```

### 4. Configurar las variables de entorno

Crear un archivo `.env` en la raíz del proyecto:

```env
API_URL=https://data-charts-api.hexlet.app
DATE_BEGIN=2023-03-01
DATE_END=2023-09-01
```

Estas variables permiten configurar la dirección de la API y el período de consulta sin modificar el código fuente.

### 5. Preparar los datos de campañas

Ubicar el archivo `ads.csv` en el directorio raíz del proyecto, de acuerdo con la estructura requerida por el notebook.

## Instrucciones de uso

:one: Activar el entorno virtual.

:two: Verificar la configuración del archivo `.env`.

:three: Comprobar que `ads.csv` se encuentre en el directorio del proyecto.

:four: Ejecutar el notebook `charts_project.ipynb`.

Para ejecutar el notebook mediante línea de comandos:

```bash
jupyter execute charts_project.ipynb
```

El procesamiento obtiene las visitas y los registros mediante los endpoints de la API, integra la información de campañas y calcula las métricas de conversión.

## Resultados obtenidos

El proyecto genera:

- :1234: DataFrame consolidado con visitas, registros, plataformas y tasas de conversión.
- :floppy_disk: Archivo `conversion.json` con las métricas de conversión.
- :mega: Archivo `ads.json` con la información integrada de campañas publicitarias.
- :bar_chart: Visualizaciones exportadas en formato PNG dentro del directorio `charts/`.

Entre las visualizaciones se incluyen:

- :chart_with_downwards_trend: Visitas totales.
- :chart_with_upwards_trend: Visitas por plataforma.
- :bar_chart: Registros totales.
- :computer: Registros por plataforma.
- :iphone: Conversión general y por plataforma.
- :moneybag: Evolución de los costos publicitarios.
- :bar_chart: Comportamiento de visitas y registros durante las campañas.

## Valor analítico del proyecto

Este ejercicio demuestra la capacidad para desarrollar procesos de extracción y transformación de datos, integrar fuentes externas, construir indicadores de desempeño y comunicar resultados mediante visualizaciones.

Las competencias aplicadas son transferibles a escenarios empresariales relacionados con analítica digital, seguimiento de indicadores, evaluación de campañas y monitoreo de procesos de adquisición y conversión de usuarios.
