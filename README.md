# Procesamiento-Batch-y-Streaming-con-Apache-Spark-Dataset-de-Accidentes-de-Tr-nsito
Este proyecto implementa un sistema de procesamiento de datos utilizando Apache Spark para analizar un dataset de Accidentes de Tránsito.

## La solución contiene dos componentes:

* Procesamiento Batch: Limpieza, transformación, análisis exploratorio y almacenamiento de resultados.

* Procesamiento Streaming (documentado): Instructivo Kafka + Spark Streaming para simular la llegada de datos en tiempo real.

### El objetivo es comprender cómo Spark permite trabajar tanto con grandes volúmenes de datos históricos (batch) como con datos en tiempo real (streaming).

### Dataset utilizado

### Nombre: Accidentes_Viales_20251120.csv

#### Variables principales:

* Fecha de ocurrencia
* Barrio
* Dirección
* Vehículos involucrados
* Tipo de accidente
* Heridos
* Muertes

### Objetivo del análisis:
Identificar patrones de accidentalidad y generar estadísticas útiles para la toma de decisiones.

## Procesamiento Batch – Instrucciones de Ejecución

### 1. Ejecutar el script en Spark

#### En la terminal Linux de la máquina virtual:
spark-submit analisis_batch.py

### 2. Resultados generados

#### El procesamiento genera archivos Parquet en:
/home/vboxuser/bigdata/tarea3/salidas_batch/
Incluye:
* Datos limpios
* Métricas agrupadas
* Archivo _SUCCESS

### Procesamiento en Streaming – Documentación
##### Creación del topic Kafka
  * Simula accidentes en tiempo real.
##### Consumidor Spark Streaming
  * Procesa eventos por minuto.
##### Métricas simuladas:
* Accidentes por barrio
* Accidentes por tipo
* Frecuencia por minuto

### Estructura de los Scripts
#### analisis_batch.py
* Carga del dataset
* Normalización de columnas
* Limpieza de registros duplicados
* Análisis exploratorio
* Agrupaciones
* Exportación a Parquete

#### kafka_producer.py
* Generación simulada de accidentes
* Envío al topic accidentes_stream
(documentado, no ejecutado)

#### spark_streaming_consumer.py
* Lectura desde Kafka
* Procesamiento por ventanas de tiempo
(documentado, no ejecutado)
