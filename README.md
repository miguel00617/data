Pipeline de Datos ETL: Clima
Este proyecto de Ingeniería de Datos implementa un proceso ETL (Extracción, Transformación y Carga) de extremo a extremo (End-to-End). Extrae datos de temperatura por hora desde una API pública, los procesa y los almacena en una arquitectura moderna basada en Data Lake y Data Warehouse.

Todo el flujo de datos está automatizado, 100% contenerizado y listo para ser utilizado en análisis de datos, visualización o modelos predictivos.


1) Extracción: Se consumen datos climáticos en formato crudo (JSON) desde la API de Open-Meteo y se ingieren en la zona *Raw* del Data Lake(Minio)
2) Transformación: Mediante Python y Pandas, se limpian los datos, se eliminan valores nulos y se estructuran en formato tabular (CSV), guardándose en la zona *Processed* del Data Lake.
3) Carga (Load): Los datos estructurados se insertan en una base de datos relacional usando PostgreSQL (Data Warehouse) listos para su consumo.
4) Orquestación: Un DAG en Apache Airflow coordina y automatiza la ejecución secuencial de estas tareas.

#Tencnologías: Python, Airflow, Minio, PostgreSQL y Docker. 
#Fuente de Datos: https://api.open-meteo.com/v1/forecast?latitude=-34.61&longitude=-58.38&hourly=temperature_2m . 

