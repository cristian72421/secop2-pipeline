# Pipeline de extracción y procesamiento de datos de SECOP 2

Pipeline en Python para extraer, procesar y analizar datos de contratación
pública de **SECOP 2** (Sistema Electrónico de Contratación Pública), a partir
del portal de datos abiertos de Colombia ([datos.gov.co](https://www.datos.gov.co))
mediante la **Socrata Open Data API (SODA)**.

Monitoría de investigación — Beca Avanza, Maestría en Ingeniería Industrial,
Universidad de los Andes. Asesor: prof. Juan Fernando Pérez.

## Objetivo

Sentar las bases para el análisis de datos de contratación pública con miras a
la **detección temprana de riesgos**. Este repositorio corresponde a los
primeros entregables de la monitoría:

1. **Extracción y procesamiento inicial** de datos de SECOP 2, considerando las
   diferentes tablas disponibles.
2. **Parametrización** del pipeline (entidad, periodo de tiempo, entre otros).
3. **Reporte descriptivo** de contratación a partir de los datos procesados.

## Estructura del repositorio

```
secop2-pipeline/
├── app.py                  # Interfaz web (Streamlit): consulta, resumen, indicadores,
│                           #   cambios en el tiempo y modelo de prórrogas
├── config/
│   └── config.yaml         # Parámetros de extracción (tabla, filtros, columnas)
├── src/
│   ├── extraccion.py       # Conexión y descarga desde la API de Socrata
│   ├── procesamiento.py    # Limpieza y estandarización de los datos
│   ├── pipeline.py         # Orquestador: extrae -> procesa -> guarda (+ logs)
│   ├── procesar_csv.py     # Procesa un CSV ya descargado (sin API)
│   ├── flujo_vigia.py      # Flujo multi-tabla: contratos + procesos
│   ├── indicadores.py      # Cifras del reporte descriptivo
│   ├── tendencias.py       # Series por periodo y cambios en el tiempo
│   ├── modelos.py          # Red neuronal para predecir prórrogas
│   ├── graficas.py         # Gráficas de la app (Plotly)
│   ├── formato.py          # Números en formato colombiano
│   ├── exportar.py         # Descarga a Excel con la consulta que la produjo
│   └── cache_valores.py    # Caché de los valores de los filtros
├── notebooks/
│   ├── 01_exploracion.ipynb          # Exploración inicial de las tablas
│   ├── reporte_descriptivo.ipynb     # Entregable 3: reporte descriptivo
│   ├── exploratorio_prorrogas.ipynb  # Análisis exploratorio de las variables del modelo
│   └── modelo_prorrogas.ipynb        # Red neuronal y métricas de clasificación
├── tests/                  # Pruebas automáticas (pytest), sin conexión a la API
├── docs/GUIA.md            # Guía detallada del código y de las decisiones
├── docs/SOPORTES_MONITORIA.md  # Reporte de entregables y soportes (también en PDF)
├── data/
│   ├── raw/                # Datos crudos (no se versionan)
│   └── processed/          # Datos procesados de salida (no se versionan)
├── requirements.txt        # Dependencias del pipeline y la app
└── requirements-dev.txt    # Dependencias de pruebas y cuadernos
```

## Tablas de SECOP 2 disponibles

El pipeline reconoce estas tablas (identificadores de dataset en Socrata):

| Clave         | Dataset                              | ID Socrata  |
|---------------|--------------------------------------|-------------|
| `contratos`   | SECOP II - Contratos Electrónicos    | `jbjy-vk9h` |
| `procesos`    | SECOP II - Procesos de Contratación  | `p6dx-8zbt` |
| `proveedores` | SECOP II - Proveedores Registrados   | `qmzu-gj57` |
| `adiciones`   | SECOP II - Adiciones                 | `cb9c-h8sn` |
| `integrado`   | SECOP Integrado (SECOP I + II)       | `rpmr-utcd` |

Estas son las tablas que usa **VigIA** (Salazar, Pérez & Gallego, 2024) para
construir los modelos e índices de riesgo: contratos es la tabla principal
(unidad = contrato); procesos aporta variables del proceso (ofertas, período
de publicación); proveedores aporta el tipo y antigüedad del contratista; y
adiciones registra sobrecostos y prórrogas (base de las variables objetivo).

> Los identificadores pueden cambiar; verifícalos en
> [datos.gov.co](https://www.datos.gov.co) si una tabla deja de responder.

## Instalación

```bash
# 1. Clonar el repositorio
git clone <url-del-repo>
cd secop2-pipeline

# 2. (Recomendado) crear un entorno virtual
python -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate

# 3. Instalar dependencias
pip install -r requirements.txt
pip install -r requirements-dev.txt   # pruebas y cuadernos
```

TensorFlow (solo para el modelo de prórrogas) requiere Python 3.13 o anterior.

## Uso

### 1. Configurar la extracción

Edita `config/config.yaml` para definir qué extraer, **sin tocar el código**:

```yaml
tabla: contratos               # contratos | procesos | integrado
limite_total: 5000             # usa un tope pequeño para pruebas; null = todo
filtros:
  nombre_entidad: "INSTITUTO NACIONAL DE VIAS (INVIAS)"
  # fecha_de_firma:
  #   desde: "2024-01-01"
  #   hasta: "2024-12-31"
```

### 2. Ejecutar el pipeline

```bash
python -m src.pipeline --config config/config.yaml
```

El resultado se guarda en `data/processed/` como un CSV con marca de tiempo,
por ejemplo `secop2_contratos_20260825_140501.csv`.

### App token (opcional pero recomendado)

El acceso es público, pero registrar un
[app token de Socrata](https://dev.socrata.com/docs/app-tokens.html) mejora los
límites de la API. Como este repositorio es público, el token no se guarda en
`config.yaml`: se pasa por variable de entorno.

```bash
export SECOP_APP_TOKEN="tu_token"        # En Windows: $env:SECOP_APP_TOKEN="tu_token"
```

### Interfaz web

Para armar la consulta sin editar el YAML:

```bash
streamlit run app.py
```

Se abre en el navegador con los valores de `config/config.yaml` como punto de
partida. Permite elegir la tabla, agregar filtros, definir un rango de fechas y
fijar el tope de filas; muestra la consulta SoQL resultante antes de lanzarla,
y al terminar deja descargar el CSV procesado y el YAML equivalente a lo
seleccionado.

### Flujo multi-tabla (estilo VigIA)

Además del pipeline de una sola tabla, `src/flujo_vigia.py` demuestra cómo
combinar varias tablas para dejar todo al nivel de contrato, replicando el
tratamiento del artículo VigIA:

```bash
python -m src.flujo_vigia --config config/config.yaml --limite 5000
```

Este flujo:
1. Extrae **contratos** y **procesos**.
2. Calcula **duraciones** entre las fechas clave del contrato (firma→inicio,
   inicio→fin). Nota: una firma posterior a la fecha de inicio produce una
   duración negativa, que se conserva porque es una señal de riesgo.
3. **Reconcilia** los procesos duplicados conservando la fecha de publicación
   más antigua ante conflictos.
4. **Une** contratos con procesos por el ID de proceso.

El resultado (`data/processed/base_contratos_vigia.csv`) es la base sobre la
que se construyen el reporte descriptivo (Entregable 3) y, más adelante, los
modelos e índices de riesgo.

## Notas sobre los datos

- En **SECOP II**, procesos y contratos son entidades distintas: un contrato es
  resultado de un proceso de contratación. Se relacionan por sus identificadores
  (`id_proceso` en procesos, `id_contrato` en contratos).
- Los nombres exactos de las columnas se verifican explorando cada dataset
  (ver `notebooks/01_exploracion.ipynb`), ya que pueden variar entre tablas.
- La API de Socrata omite columnas totalmente vacías, lo que puede generar
  diferencias con lo descrito en el portal.

### Reporte descriptivo (Entregable 3)

`notebooks/reporte_descriptivo.ipynb` extrae los datos con el mismo pipeline
(`construir_base_contratos` de `src/flujo_vigia.py`) y calcula las cifras con
`src/indicadores.py`. Las entidades y el periodo se
cambian en la celda de parámetros, al inicio del cuaderno. La primera ejecución
descarga los datos y los guarda en `data/processed/`; las siguientes los leen
de ahí.

### Pruebas

```bash
pytest
```

Las pruebas usan datos de ejemplo de `tests/datos/` y no se conectan a la API.
Las del modelo se omiten si TensorFlow no está instalado.

## Próximos pasos

- Definir con el asesor el alcance final del reporte descriptivo (entidades y
  periodo).
- Modelos de **detección temprana de riesgos**: ver la sección 8sexies de
  `docs/GUIA.md` para el modelo de prórrogas y sus resultados.
