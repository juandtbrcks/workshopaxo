%md
# 📖 Workshop Lakeflow - Grupo Axo

## Descripción General

Este workshop cubre dos temas principales de ingenieria de datos en Databricks:

1. **Auto Loader** — Ingesta incremental de archivos con Structured Streaming
2. **Declarative Pipelines** — Pipelines declarativos con arquitectura medallion (Bronze → Silver → Gold)

## Datos
Se utiliza un dataset sintético de ventas de Grupo Axo (`ventas_axo.parquet`) con 500 transacciones que incluyen marcas como Guess, Coach, Tommy Hilfiger, Brooks Brothers y Emporio Armani.

## ✅ Prerequisitos

### 1. Acceso a Unity Catalog
- Contar con acceso a un catálogo en el workspace (ej. `mi_catalogo`)
- Permiso `USE CATALOG` sobre el catálogo

### 2. Permisos de escritura sobre un schema
- Crear o tener acceso a un schema dedicado para el workshop
- Permisos necesarios: `CREATE TABLE`, `CREATE VOLUME`, `USE SCHEMA`
- Si no existe el schema:sql CREATE SCHEMA IF NOT EXISTS mi_catalogo.workshop_axo;

Preparación del Ambiente
Paso 1: Crear el volumen para datos fuente
sql CREATE VOLUME IF NOT EXISTS mi_catalogo.workshop_axo.datos_fuentes;

Paso 2: Cargar el archivo de datos sintéticos
Subir ventas_axo.parquet al volumen creado. Ruta final esperada:

/Volumes/mi_catalogo/workshop_axo/datos_fuentes/ventas_axo.parquet

Opciones para subir:

UI: Catalog Explorer → Seleccionar volumen → Botón "Upload"
CLI: databricks fs cp ventas_axo.parquet /Volumes/mi_catalogo/workshop_axo/datos_fuentes/
Paso 3: Configurar _Config
Abrir el notebook _Config en la raíz de AxoWorkshop/ y modificar las 3 variables:

python CAT = "mi_catalogo" # Tu catálogo SCH = "workshop_axo" # Tu schema VOL = "datos_fuentes" # Nombre del volumen

⚠️ Importante: Todos los notebooks heredan estas variables vía %run ../_Config. Solo necesitas configurarlas una vez.

📂 Estructura del Workshop
AxoWorkshop/ ├── 00_README_Instrucciones ← Este notebook ├── _Config ← Variables compartidas (catálogo, schema, volumen) ├── Autoloader/ │ ├── 01_Discovery_Checkpoint ← Directory Listing vs File Notification + Checkpoint │ ├── 02_Metadata_Schema ← Columna _metadata + Inferencia/evolución de esquema │ ├── 03_Data_Quality ← Archivos corruptos + rescued data │ └── 04_Monitoring ← cloud_files_state(), StreamingQueryListener └── Pipelines y Jobs/ ├── 01_Introduccion_Declarative_Pipelines ← Conceptos + actividad ├── 02_Orquestacion_Jobs ← Programación con Jobs └── pipelines/ ├── pipeline_bronze.sql ← Streaming Table (ingesta) ├── pipeline_silver.sql ← Streaming Table (limpieza + expectations) └── pipeline_gold.sql ← Materialized Views (KPIs)

