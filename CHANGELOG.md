
## [Día 1] - Ejercicio 01 -Inicialización de Git y Estructura de Carpetas.
### Cambiado
- Creación de repositorio.
- Creación de estructura de carpetas.
- Creación de directorios `data/raw`, `data/interim/plots` y `data/processed`.
- Implementación de verificaciones de existencia (`os.path.exists`) para evitar redundancia en el Runtime.

## [Día 2] - Ejercicio 02
### Agregado
- Ingesta exitosa del dataset `speeding_fines.csv` en la carpeta `raw`.
- Análisis exploratorio inicial mediante visualización de cabecera (`head`), tipos de datos (`dtypes`) y detección de nulos (`isnull`).
### Observaciones Técnicas
- Se detectaron valores nulos significativos en las columnas `patente`, `velocidad_registrada` y `radar_id`.
- Se identificaron textos de error como 'invalid_date' e 'invalid_hour' en las primeras filas de las columnas de tiempo.
- Se observó que las columnas de fecha y hora se cargaron como objetos de texto.

## [Día 3] - Ejercicio 03
### Cambiado
- Fechas a ISO 8601 (YYYY-MM-DD) y horas a formato 24h.
- Limpieza de caracteres especiales mediante Regex y estandarización a mayúsculas en 'ubicacion' y 'patente'.
### Agregado
- Valores predeterminados para fechas (1932-01-01) y horas (00:00) inválidas.
- Eliminación de registros con nulos en dimensiones críticas como patente, velocidades.
- Remoción de outliers en 'velocidad_registrada' mediante el método de Rango Intercuartílico IQR.
- Creación de columnas 'exceso_velocidad_real' y 'exceso_velocidad' incluyendo margen técnico del 5%.
- Eliminación de registros que no constituyen infracción bajo el umbral legal.
- Almacenamiento del dataset procesado en 'data/interim/'.

## Día 4
- Análisis de infracciones por ubicación completado.

## Día 4
- Calculo de exceso de velocidad.
- Creacion de la clase FineAnalyzer.
- Creacion de los rankings.

## Día 4
- Análisis de infracciones por ubicación completado.
- Calculo de exceso de velocidad.
- Creacion de la clase FineAnalyzer.
- Creacion de los rankings.

## Día 4
- Calculo de exceso de velocidad.
- Creacion de la clase FineAnalyzer.
- Creacion de los rankings.

## Día 5
- Creación de gráficos de barras (meses), torta (horas) e histogramas (patentes).
- Implementación de gráficos de líneas para análisis de variabilidad en datos recuperados.
- Validación de infracciones reales (velocidad registrada > permitida) en los gráficos de líneas.
- Exportación automática de visualizaciones a la carpeta interim/plots.

## Día 6
- Cálculo del porcentaje de infracciones con fecha de error (1932-01-01).
- Cálculo del porcentaje de infracciones ocurridas a las 00:00.

## Día 4
- Calculo de exceso de velocidad.
- Creacion de la clase FineAnalyzer.
- Creacion de los rankings.

## Día 5
- Creación de gráficos de barras (meses), torta (horas) e histogramas (patentes).
- Implementación de gráficos de líneas para análisis de variabilidad en datos recuperados.
- Validación de infracciones reales (velocidad registrada > permitida) en los gráficos de líneas.
- Exportación automática de visualizaciones a la carpeta interim/plots.

## Día 6
- Cálculo del porcentaje de infracciones con fecha de error (1932-01-01).
- Cálculo del porcentaje de infracciones ocurridas a las 00:00.

## Sprint 2

### [Día 1] - Ejercicio 01 - Configuración repo y branch
### Agregado
   - Creación de branch Sprint_2 desde Sprint_1.
   - Descarga y extracción del dataset de imágenes en data/raw/imgs/.

### [Día 2] - Ejercicio 02 - Clasificación de imágenes
### Agregado
   - Clasificación plates/completes por área promedio.
   - group_images.json en data/interim/.
   - Función mostrar_muestras.

### [Día 3] - Ejercicio 03 - Procesamiento de imagenes
### Agregado
- Creación de carpetas data/interim/imgs/03_01_gray_scale y data/interim/imgs/03_02_blur y data/interim/imgs/03_03_canny.
- Aplicación de escala de grises y guardado en data/interim/imgs/03_01_gray_scale.
- Aplicación de suavizado y guardado en data/interim/imgs/03_02_blur.
- Aplicación de detección de bordes y guardado en data/interim/imgs/03_03_canny.
- Exportación de imágenes procesadas en data/interim/imgs/.

### [Día 4] - Ejercicio 04 - Extracción de Información Visual e Integración
- Se implementó la extracción automática de texto de patentes mediante la librería EasyOCR sobre el dataset de imágenes.
- Se actualizó la estructura del archivo intermedio `group_images.json` guardando los textos detectados en la clave `patent`.
- Se desarrolló un algoritmo de coincidencia estricta de izquierda a derecha con un umbral de aceptación del 80% (ratio >= 0.80).
- Se cruzaron los datos de la evidencia visual con el DataFrame original de multas de velocidad (`speeding_fines.csv`).
- Se exportó el nuevo conjunto de datos combinado en `data/processed/speeding_fines_image.csv` incluyendo las tres columnas obligatorias (`imagen`, `patente_imagen` y `ratio`).

### [Día 5] - Ejercicio 05 - Análisis de métricas del dataset
### Agregado
- Cálculo de la cantidad de multas sin imágenes y con imágenes asociadas.
- Identificación y conteo de imágenes sin match en el dataset.
- Análisis de la cantidad de multas pendientes de pago (generales y con evidencia visual).

### [Día 6] - Ejercicio 06 - Conclusión del Trabajo Práctico
### Agregado
- Redacción de la conclusión general sobre la integración de imágenes y datos estructurados.
- Generación del archivo con la conclusión en `data/Readme.md`.

### [Día 5] - Ejercicio 08 - Población de Base de Datos Vectorial
### Agregado
   - Inicialización de cliente persistente de ChromaDB y modelo OpenCLIP.
   - Creación y población de la colección `patente_vectorial`.
   - Implementación de procesamiento por lotes (batching) para optimización de memoria.
   - Control de colisiones (DuplicateIDError) mediante estructuras set para imágenes procesadas.

### [Día 6] - Ejercicio 09 - Búsqueda de patentes por similitud
### Agregado
   - Desarrollo de la función `buscar_patente_imagen` para la vectorización de imágenes de consulta.
   - Integración de consultas híbridas: cruce de la distancia vectorial en ChromaDB con los registros transaccionales en SQLite.

### [Día 7] - Ejercicio 10 - Cierre del Sprint 3
### Agregado
   - Redacción de la conclusión técnica y justificación de la arquitectura híbrida adoptada (SQLAlchemy, DVC, ChromaDB).

## Sprint 3

### [Día 1] - Ejercicio 01 - Inicialización de rama Sprint_3
### Agregado
   - Creación de branch Sprint_3 desde Sprint_2.
   - Bloque de control de calidad para validar la existencia física de datasets previos.

### [Día 2] - Ejercicio 02 - Inicialización de DVC y migración de imágenes
### Agregado
   - Inicialización de las herramientas de Data Version Control (DVC) y vinculación al remoto local.
   - Generación y seguimiento del archivo de rastreo liviano data/raw/imgs.dvc en Git.
### Modificado
   - Desvinculación de la carpeta física de imágenes pesadas del control de Git, delegando el almacenamiento a DVC.

### [Día 3] - Ejercicio 06 - Migración de Datos a Base Relacional
### Agregado
   - Creación automática de la base de datos SQLite transito.db.
   - Generación de tablas relacionales mediante SQLAlchemy ORM.
   - Migración de registros desde speeding_fines_image.csv.
   - Persistencia de vehículos, radares, multas y evidencias.
### Modificado
   - Normalización de registros sin radar_id mediante identificadores generados.

### [Día 4] - Ejercicio 07 - Consultas Analíticas SQLAlchemy
### Agregado
   - Consulta Top 10 patentes con mayor cantidad de multas.
   - Consulta Top 10 multas sin evidencia visual.
   - Consulta de radares con mayor volumen de infracciones.
   - Consulta de patentes reincidentes por período.
   - Estadísticas de porcentaje de multas confirmadas visualmente.

### [Día 5] - Ejercicio 08 - Población de Base de Datos Vectorial
### Agregado
   - Inicialización de cliente persistente de ChromaDB y modelo OpenCLIP.
   - Creación y población de la colección `patente_vectorial`.
   - Implementación de procesamiento por lotes (batching) para optimización de memoria.
   - Control de colisiones (DuplicateIDError) mediante estructuras set para imágenes procesadas.

### [Día 6] - Ejercicio 09 - Búsqueda de patentes por similitud
### Agregado
   - Desarrollo de la función `buscar_patente_imagen` para la vectorización de imágenes de consulta.
   - Integración de consultas híbridas: cruce de la distancia vectorial en ChromaDB con los registros transaccionales en SQLite.

### [Día 7] - Ejercicio 10 - Cierre del Sprint 3
### Agregado
   - Redacción de la conclusión técnica y justificación de la arquitectura híbrida adoptada (SQLAlchemy, DVC, ChromaDB).

### [Día 2.5] - Ejercicios 03, 04 y 05 - Modelado Lógico y Relacional
### Agregado
   - Diseño del modelo lógico para las entidades Vehiculo, Multa, Radar y Evidencia.
   - Desarrollo de la función `procesar_fila_csv` para el mapeo de datos del archivo original.
   - Estructuración del modelo relacional con SQLAlchemy ORM, definiendo claves primarias y relaciones foráneas.
