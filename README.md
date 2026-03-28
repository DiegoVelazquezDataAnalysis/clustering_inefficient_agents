# Agrupacion en clusteres de agentes ineficientes
![Static Badge](https://img.shields.io/badge/-Python-%233776AB?logo=python&logoColor=white)

## Descripción del proyecto
Proyecto desarrollado para una hipotética compañía de servicio de telefonía. El dataset contiene información sobre las llamadas de agentes telefónicos para la compañía. Usando pruebas estadísticas, queremos encontrar operadores ineficaces dentro del dataset.

## Objetivo del Proyecto 
El objetivo principal es identificar operadores telefónicos ineficaces. Se considera  que un operador es ineficaz si tiene una gran cantidad de llamadas entrantes perdidas (internas y externas) y un tiempo de espera prolongado para las llamadas entrantes.

## Metodología
1. Cargar dataset
2. Data Cleaning (Preparación): Remover errores, inconsistencias, duplicados, procesar datos faltantes y unir varias tablas.
3. Análisis exploratorio de los datos (EDA): Realizar un análisis preliminar del comportamiento de los agentes telefónicos
4. Modelado de datos e interpretación: Aplicar modelo de agrupación K-Means, separar agentes basados en su desempeño 
5. Visualización (Matplotlib) y reportar

## Descripción de los datos
* La tabla ‘telecom_dataset’ contiene las siguientes columnas:
* user_id: ID de la cuenta del cliente
* date: fecha en la que se recuperaron las estadistica
* direction: out para saliente, in para entrante
* internal: si la llamada fue interna 
* operator_id: identificador del operador
* is_missed_call: si fue una llamada perdida
* calls_count: número de llamadas
* call_duration: duración de la llamada (sin incluir el tiempo de espera)
* total_call_duration: duración de la llamada (incluido el tiempo de espera).
