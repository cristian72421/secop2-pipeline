# Monitoría SECOP 2: reporte de entregables y soportes

Diciembre de 2026 · Cristian Camilo Rodríguez Cagüeñas

Los tres entregables acordados de la monitoría están terminados, documentados y publicados en un repositorio público de GitHub. Este documento describe cada uno y enlaza los archivos que lo soportan.

## Datos generales

| Campo | Detalle |
| --- | --- |
| Monitor | Cristian Camilo Rodríguez Cagüeñas |
| Asesor | Juan Fernando Pérez Bernal |
| Programa | Maestría en Ingeniería Industrial, Universidad de los Andes |
| Financiación | Beca Avanza |
| Periodo del trabajo | 20 de agosto al 23 de noviembre de 2026 (79 commits en el repositorio) |
| Repositorio | [github.com/cristian72421/secop2-pipeline](https://github.com/cristian72421/secop2-pipeline) |
| Fuente de datos | SECOP 2, portal de datos abiertos de Colombia ([datos.gov.co](https://www.datos.gov.co)) |

## Objetivo y entregables acordados

La monitoría construye una herramienta en Python para descargar, limpiar y analizar los datos de contratación pública de SECOP 2. Es la base para, más adelante, detectar riesgos en la contratación de forma temprana.

Los entregables acordados con el asesor son:

1. Implementación inicial de un pipeline de extracción y procesamiento de datos de SECOP 2 del portal de datos abiertos de Colombia Compra Eficiente, considerando las diferentes tablas disponibles.
2. Parametrización y ajuste del pipeline para definir entidad o entidades, periodo de tiempo de extracción, entre otros.
3. Diseño e implementación de un reporte descriptivo de contratación con los datos extraídos y procesados.

Todos los scripts debían quedar en un repositorio de GitHub y documentados para su uso.

## Entregable 1: pipeline de extracción y procesamiento

El pipeline descarga datos de las cinco tablas de SECOP 2 que usa el estudio VigIA (Salazar, Pérez y Gallego, 2024), los limpia y los guarda listos para el análisis.

| Tabla | Qué contiene | Identificador en el portal |
| --- | --- | --- |
| Contratos | Un registro por contrato firmado (tabla principal) | `jbjy-vk9h` |
| Procesos | El proceso de contratación que originó cada contrato | `p6dx-8zbt` |
| Proveedores | Proveedores registrados | `qmzu-gj57` |
| Adiciones | Adiciones en dinero y prórrogas | `cb9c-h8sn` |
| SECOP Integrado | SECOP I y II juntos | `rpmr-utcd` |

Qué hace, paso a paso:

1. Extrae los datos del portal por páginas, con un orden fijo para no repetir ni saltar filas, y vuelve a intentar si el portal tarda en responder.
2. Limpia nombres de columnas, fechas y montos, y calcula duraciones en días (por ejemplo, de la firma al inicio del contrato).
3. Une contratos con procesos para dejar una fila por contrato. En la prueba con tres entidades (2022-2026), el 99,8 % de los contratos encontró su proceso.
4. Guarda el resultado en CSV y deja un registro de cada ejecución.

Enlaces:

- [`src/extraccion.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/extraccion.py): conexión y descarga desde el portal.
- [`src/procesamiento.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/procesamiento.py): limpieza y unión de tablas.
- [`src/pipeline.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/pipeline.py): orquesta extracción, limpieza y guardado.
- [`src/flujo_vigia.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/flujo_vigia.py): une contratos y procesos al nivel de contrato.
- [`src/procesar_csv.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/procesar_csv.py): procesa un CSV descargado a mano, sin usar el portal.
- [`notebooks/01_exploracion.ipynb`](https://github.com/cristian72421/secop2-pipeline/blob/main/notebooks/01_exploracion.ipynb): exploración inicial de las tablas.

## Entregable 2: parametrización del pipeline

Qué descargar se define sin tocar el código, de dos formas: en un archivo de configuración o desde una aplicación web.

**Archivo de configuración** ([`config/config.yaml`](https://github.com/cristian72421/secop2-pipeline/blob/main/config/config.yaml)). Permite definir:

- La tabla a descargar (cualquiera de las cinco).
- Una o varias entidades en la misma consulta.
- El periodo, como un rango de fechas.
- Otros filtros, como ciudad o modalidad.
- Cuántas filas traer y qué columnas limpiar como fecha o monto.

Se ejecuta con `python -m src.pipeline --config config/config.yaml`.

**Aplicación web** ([`app.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/app.py), en Streamlit). Se abre con `streamlit run app.py` y permite:

- Armar la consulta con menús y ver el texto de la consulta antes de lanzarla.
- Guardar consultas con nombre para repetirlas.
- Descargar el resultado en CSV o en Excel, con una hoja que dice qué filtros lo produjeron.
- Ver el resumen, los indicadores y el registro de ejecuciones en pestañas.

Soporte en código: [`src/pipeline.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/pipeline.py) (lectura de la configuración), [`src/exportar.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/exportar.py) (descarga a Excel) y [`src/cache_valores.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/cache_valores.py) (guarda los valores de los filtros para que la aplicación cargue rápido).

## Entregable 3: reporte descriptivo de contratación

El reporte es un cuaderno de Jupyter ejecutado ([`notebooks/reporte_descriptivo.ipynb`](https://github.com/cristian72421/secop2-pipeline/blob/main/notebooks/reporte_descriptivo.ipynb)). Analiza 60.933 contratos firmados entre enero de 2022 y noviembre de 2026 por tres entidades: la Agencia Nacional de Tierras (ANT, 40.441), la Unidad Nacional de Protección (UNP, 12.578) y la Agencia para la Reincorporación y la Normalización (ARN, 7.914).

Usa los datos del pipeline (entregables 1 y 2): para analizar otras entidades u otro periodo basta con cambiar una celda y volver a ejecutarlo. Cubre la calidad de los datos, la contratación por año, las modalidades y tipos de contrato, los valores, los tiempos, las ofertas, los proveedores, las prórrogas y los meses de firma.

Hallazgos principales:

- Más del 97 % de los contratos de las tres entidades se hizo por contratación directa, casi siempre por servicios profesionales.
- Los contratos de servicios profesionales son entre el 94 % y el 97 % del total, pero solo el 39 % del valor en la ANT, el 40 % en la ARN y el 5 % en la UNP. El resto del valor está en pocos contratos grandes.
- Los 10 proveedores más grandes de cada entidad tienen menos del 1 % de los contratos y entre el 34 % y el 50 % del valor.
- El 22,5 % de los contratos de la UNP tiene prórroga, frente al 9,8 % en la ANT y el 3,5 % en la ARN.

Las mismas cifras se pueden consultar de forma interactiva en las pestañas "Resumen" e "Indicadores de riesgo" de la aplicación web. Las calcula [`src/indicadores.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/indicadores.py).

## Trabajo adicional pedido en las reuniones

Además de los tres entregables, en las reuniones de seguimiento el asesor pidió estos avances hacia la detección de riesgos. Todos están en el repositorio.

| Avance | Qué hace | Enlace |
| --- | --- | --- |
| Cambios en el tiempo | Compara cada periodo con el mismo periodo de años anteriores para ver cambios en la contratación de una entidad. También está en la pestaña "Cambios en el tiempo" de la aplicación. | [`src/tendencias.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/tendencias.py) |
| Análisis exploratorio de las variables | Estadísticas descriptivas, correlaciones, histogramas, diagramas de caja y de violín de las variables que usa el modelo de prórrogas. | [`notebooks/exploratorio_prorrogas.ipynb`](https://github.com/cristian72421/secop2-pipeline/blob/main/notebooks/exploratorio_prorrogas.ipynb) |
| Modelo de prórrogas | Red neuronal que estima si un contrato de prestación de servicios se va a prorrogar, con datos disponibles al firmarlo (incluidos los tiempos del proceso). Sigue la metodología del curso Analítica Computacional para la Toma de Decisiones. También está en la pestaña "Modelo de prórrogas" de la aplicación. | [`notebooks/modelo_prorrogas.ipynb`](https://github.com/cristian72421/secop2-pipeline/blob/main/notebooks/modelo_prorrogas.ipynb), [`src/modelos.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/src/modelos.py) |

Resultados del modelo en los datos de prueba (umbral de 0,5): exactitud de 0,886, área bajo la curva ROC de 0,877 y recall de 0,321. El modelo distingue bien los contratos con y sin prórroga, pero con ese umbral detecta solo uno de cada tres que sí se prorrogan. Si se baja el umbral, detecta más.

## Documentación, pruebas y cómo usarlo

El repositorio incluye dos niveles de documentación y pruebas automáticas:

- [`README.md`](https://github.com/cristian72421/secop2-pipeline/blob/main/README.md): instalación, uso del pipeline, de la aplicación y del reporte.
- [`docs/GUIA.md`](https://github.com/cristian72421/secop2-pipeline/blob/main/docs/GUIA.md): guía detallada de cada módulo, las decisiones tomadas y lo aprendido sobre los datos de SECOP 2.
- [`tests/`](https://github.com/cristian72421/secop2-pipeline/tree/main/tests): 40 pruebas automáticas que verifican la extracción, la limpieza, los indicadores y el modelo con datos de ejemplo, sin conectarse al portal.

Para usarlo en otro computador:

1. Clonar el repositorio: `git clone https://github.com/cristian72421/secop2-pipeline.git`
2. Instalar las librerías: `pip install -r requirements.txt -r requirements-dev.txt`
3. Correr las pruebas: `pytest`
4. Abrir la aplicación: `streamlit run app.py`, o abrir el reporte en `notebooks/reporte_descriptivo.ipynb`.

## Resumen de soportes

| Entregable | Estado | Soporte principal |
| --- | --- | --- |
| 1. Pipeline de extracción y procesamiento | Terminado | [`src/`](https://github.com/cristian72421/secop2-pipeline/tree/main/src) |
| 2. Parametrización del pipeline | Terminado | [`config/config.yaml`](https://github.com/cristian72421/secop2-pipeline/blob/main/config/config.yaml) y [`app.py`](https://github.com/cristian72421/secop2-pipeline/blob/main/app.py) |
| 3. Reporte descriptivo | Terminado | [`notebooks/reporte_descriptivo.ipynb`](https://github.com/cristian72421/secop2-pipeline/blob/main/notebooks/reporte_descriptivo.ipynb) |
| Documentación | Terminada | [`README.md`](https://github.com/cristian72421/secop2-pipeline/blob/main/README.md) y [`docs/GUIA.md`](https://github.com/cristian72421/secop2-pipeline/blob/main/docs/GUIA.md) |
| Historial de trabajo | 79 commits, agosto a noviembre de 2026 | [Historial de commits](https://github.com/cristian72421/secop2-pipeline/commits/main) |
