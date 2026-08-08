

# MIMICEL: Registro de Eventos MIMIC-IV para el Departamento de Urgencias

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Nota**
> Si encuentra problemas al importar un archivo XES en ProM, consulte [issue #4](https://github.com/ZhipengHe/MIMIC-IV-event-log-extraction-for-ED/issues/4), hemos actualizado `csv2xes.ipynb` y solucionado los errores. ¡No dude en enviar cualquier incidencia a este proyecto!

## Resumen
En este trabajo, extraemos un registro de eventos a partir de los conjuntos de datos MIMIC-IV-ED adoptando una metodología existente para la generación de registros de eventos, y denominamos a este registro MIMICEL. Las tablas de datos en los conjuntos de datos existentes se relacionan entre sí según el esquema de base de datos relacional, y cada tabla registra las actividades individuales de los pacientes a lo largo de su recorrido por el departamento de urgencias (ED). Si bien los conjuntos de datos MIMIC-IV-ED capturan instantáneas de un recorrido de paciente en el ED, el registro de eventos extraído MIMICEL tiene como objetivo capturar un proceso de principio a fin del recorrido del paciente. Esto nos permitirá analizar los flujos de pacientes existentes, mejorando así la eficiencia de un proceso en el ED.
## Requisitos previos

1. PostgreSQL >= 11
    Cargue MIMIC-IV-ED en una base de datos PostgreSQL, consultando:
    - [MIMIC-IV-ED Loading Scripts](https://github.com/MIT-LCP/mimic-code/tree/main/mimic-iv-ed/buildmimic/postgres)

2. Python >= 3.7,
    Paquetes requeridos:
    - `pm4py`
    - `pandas`
    - `jupyterlab`


## Uso

### 1. Extracción de datos: [1_extarct_eventlog](./1_extract_eventlog/)

Esta carpeta contiene scripts de PostgreSQL para extraer el registro de eventos de la base de datos MIMIC-IV-ED y exportarlos como archivos CSV. Incluye tres scripts SQL:

Los scripts SQL están diseñados para PostgreSQL. Si está utilizando otra base de datos SQL, puede adaptarlos libremente bajo la licencia MIT.

- [1_preprocessing.sql](./1_extract_eventlog/1_preprocessing.sql): preprocesamiento del módulo `ed` y preparación para convertirlos en actividades con marcas de tiempo
- [2_to_activity.sql](./1_extract_eventlog/2_to_activity.sql): conversión de las tablas procesadas en el módulo `ed` a tablas de actividad
- [3_to_eventlog.sql](./1_extract_eventlog/3_to_eventlog.sql): combinación de todas las tablas de actividad en un registro de eventos completo

### 2. Conversión de registros XES: [2_to_xes](./2_to_xes/)

Esta parte se ejecuta en un entorno de Python. Aquí se proporcionan tanto archivos `.py` como notebooks de Jupyter para convertir un archivo `.csv` a un archivo `.xes`.

### 3. Validación técnica: [3_validation](./3_validation/)

Esta parte utiliza el paquete R `DaQAPO` para validar la calidad de los datos del registro de eventos.

- [data_quality.Rmd](./3_validation/data_quality.Rmd): archivo R Markdown para detectar problemas de calidad de datos en el registro de eventos, como valores faltantes, casos incompletos, violaciones del orden de las actividades, etc.
- [data_quality.html](./3_validation/data_quality.html) & [data_quality_revised.html](./3_validation/data_quality_revised.html): la salida del archivo `data_quality.Rmd`. La versión revisada es la versión actualizada después de eliminar las listas largas de casos en la salida de algunas funciones de evaluación. Mejora de la legibilidad.

### 4. Postprocesamiento: [4_post_processing](./4_post_processing/)

Se realizó un paso de postprocesamiento para limpiar aún más el registro de eventos. Este paso resultó en una versión limpia del registro MIMICEL, facilitado por:

- [4_clean.sql](./1_extract_eventlog/4_clean.sql): limpieza de casos inválidos del registro de eventos donde la hora de entrada (`intime`) no es anterior a la hora de salida (`outtime`). 

### 5. Preparación del registro: [5_analysis/log_preparation](./5_analysis/log_preparation/)

Basado en el registro de eventos extraído, podemos realizar un análisis adicional generando información y filtrando el registro de eventos mediante scripts SQL. Luego, podemos utilizar el registro de eventos filtrado para un análisis posterior en herramientas de minería de procesos y en el entorno de Python.

- [5_insights.sql](./4_analysis/5_insights.sql): script SQL para generar información a partir del registro de eventos, como la estancia, atributos estáticos, etc.
- [6_filter.sql](./4_analysis/6_filter.sql): script SQL para filtrar el registro de eventos en función de la información generada en el paso anterior, eliminando eventos que ocurren antes o tienen la misma marca de tiempo que "Entrar en el ED".

### 6. Análisis del registro: [5_analysis/log_analysis](./5_analysis/log_analysis/)

El registro de eventos limpio se utilizó para un análisis adicional con herramientas de minería de procesos y el entorno de Python. Este análisis se centró en:

- [acuity_cohorts.sql](./4_analysis/log_analysis/acuity_cohorts.sql) & [throughput.sql](./4_analysis/log_analysis/throughput.sql): scripts SQL para extraer subregistros por niveles de acuidad y tipos de alta para análisis posteriores.
- [acuity_LoS.ipynb](./4_analysis/log_analysis/acuity_LoS.ipynb) & [crowdedness.ipynb](./4_analysis/log_analysis/crowdedness.ipynb): notebooks de Jupyter para un análisis adicional del registro de eventos filtrado, como la relación entre la acuidad y la estancia, la relación entre la aglomeración y la estancia, etc.


## Acerca del conjunto de datos

### Registro de eventos XES

XES es un formato de registro de eventos basado en XML. Concretamente, la "eXtensible Event Stream" (XES) es el formato estándar para el registro de eventos que puede ser soportado por la mayoría de las herramientas de minería de procesos. XES se convirtió en un estándar oficial de IEEE en 2016. XES mantiene la estructura general de un registro de eventos. En particular, un registro de eventos está compuesto por un conjunto de trazas, cada una conteniendo una secuencia de eventos. Además, XES registra atributos a nivel de traza y a nivel de evento, junto con sus valores correspondientes en el registro de eventos, como se ilustra en el siguiente esquema.

```xml
<trace>
    <!-- Trace attributes -->
    <event>
        <!-- Event attributes -->
    </event>
    ...
</trace>
```

En nuestra configuración, utilizamos etiquetas de nombre estándar en el estándar XES para CaseID, actividad, marca de tiempo y atributos de caso:

- Case ID --> case:concept:name
- Activity --> concept:name
- Timestamps --> time:timestamp
- Case attributes -->  comienza con `case:`

Al importar un archivo XES en [Disco](https://fluxicon.com/disco/), podría aparecer una advertencia sobre el clasificador de actividades. Puede ignorar el mensaje, ya que estamos utilizando un clasificador estándar.

![1](./assets/Disco_warning.png)

## Registro de cambios

Consulte [CHANGELOG.md](./CHANGELOG.md)
