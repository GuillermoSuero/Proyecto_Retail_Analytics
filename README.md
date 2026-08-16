# Retail Analytics Platform — International Fashion Chain
### *End-to-End Multi-Currency Data Pipeline, Dimensional Modeling & Executive BI*

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Polars](https://img.shields.io/badge/Polars-Fast%20DataFrame-CD792C?logo=polars&logoColor=white)](https://pola.rs/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15%2B-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Power BI](https://img.shields.io/badge/Power_BI-Executive_Dashboards-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-Medallion%20(Bronze%20%E2%86%92%20Silver%20%E2%86%92%20Gold)-orange)](#-arquitectura-de-la-solución)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Tabla de Contenidos

- [Resumen del Proyecto](#-resumen-del-proyecto)
- [Contexto y Problemática de Negocio](#-contexto-y-problemática-de-negocio)
- [Arquitectura de la Solución (Medallion)](#-arquitectura-de-la-solución)
- [Modelo Dimensional (Esquema Estrella)](#-modelo-dimensional)
- [Estrategia Multi-Moneda (FX Normalization)](#-estrategia-multi-moneda)
- [Stack Tecnológico](#-stack-tecnológico)
- [Estructura del Repositorio](#-estructura-del-repositorio)
- [Instalación y Guía de Ejecución](#-instalación-y-guía-de-ejecución)
- [Vistas SQL & Consultas Analíticas](#-vistas-sql--consultas-analíticas)
- [Métricas Clave & Medidas DAX](#-métricas-clave--medidas-dax)
- [Tableros en Power BI](#-tableros-en-power-bi)
- [Pruebas de Calidad de Datos](#-pruebas-de-calidad-de-datos)
- [Autor](#-autor)

---

## Resumen del Proyecto

Este proyecto implementa una plataforma analítica **End-to-End** para una cadena internacional de retail de moda con presencia física en **7 países** (EE. UU., Reino Unido, Francia, Alemania, España, Portugal y China) y transacciones en **4 monedas** (`USD`, `EUR`, `CNY`, `GBP`).

Diseñado para resolver la fragmentación de datos y la falta de normalización financiera cross-country, el pipeline procesa la información transaccional y maestra a través de una arquitectura por capas **Medallion (Bronze → Silver → Gold)** construida en Python con **Polars** (procesamiento multithread y optimizado para grandes volúmenes), carga por lotes hacia **PostgreSQL/SQL Server**, modelado dimensional en **Esquema Estrella** y explotación ejecutiva en **Power BI**.

```
┌──────────────────────────────────────────────────────────┐
| [ Excel / CSV Sources ] + [ FX API (exchangerate.host) ] |
└──────────────────────────────────────────────────────────┘
                             │
              (Lectura multithread con Polars)
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│   CAPA BRONZE : Ingesta Cruda en Parquet + Metadata      │ 
└──────────────────────────────────────────────────────────┘
                             |
      (Limpieza UTF-8, Deduplicación, Tipado, FX Match)
                             |
                             ▼ 
┌──────────────────────────────────────────────────────────┐
│   CAPA SILVER : Entidades Limpias y Montos *_usd         │
└──────────────────────────────────────────────────────────┘
                             |
        (Generación SKs, Dimensiones y Fact Table)
                             |
                             ▼ 
┌──────────────────────────────────────────────────────────┐
│   CAPA GOLD   : Esquema Estrella en Parquet              │
└──────────────────────────────────────────────────────────┘
                             |
           (Carga por Lotes / Chunksize / COPY)
                             |
                             ▼ 
┌──────────────────────────────────────────────────────────┐
│   BASE DE DATOS SQL (PostgreSQL / SQL Server)            │
│     ├── Fact: fact_transactions                          │
│     ├── Dims: dim_customers, dim_products, dim_stores,etc│
│     └── Views: vw_ventas_por_pais, vw_rentabilidad,etc   │
└──────────────────────────────────────────────────────────┘
                             |
            (Conexión Nativa + Modelado DAX)
                             |
                             ▼  
┌──────────────────────────────────────────────────────────┐
│        POWER BI : Dashboards Ejecutivos Multimoneda      |
└──────────────────────────────────────────────────────────┘
```
## Diagrama de proceso
```mermaid
flowchart TD
    %% Global Styling
    classDef source fill:#EBF3FB,stroke:#1E56A0,stroke-width:1.5px,color:#0F172A,font-weight:600;
    classDef bronze fill:#F6ECE4,stroke:#9C4221,stroke-width:1.5px,color:#0F172A;
    classDef silver fill:#EEF2F6,stroke:#4B5563,stroke-width:1.5px,color:#0F172A;
    classDef gold fill:#FEF9C3,stroke:#A16207,stroke-width:1.5px,color:#0F172A;
    classDef dw fill:#E0E7FF,stroke:#3730A3,stroke-width:1.5px,color:#0F172A;
    classDef bi fill:#FEF3C7,stroke:#D97706,stroke-width:1.5px,color:#0F172A;
    classDef action fill:#FFFFFF,stroke:#64748B,stroke-dasharray: 4 4,color:#334155,font-size:12px;

    F1[("<b>1. INGESTION SOURCES</b><br> a.📄 Files (Excel / CSV) <br> b.🌐 FX API")]:::source

    E1["⚡ Multi-threading Ingestion<br><code>Polars + ThreadPoolExecutor</code>"]:::action

    B1["<b>2. RAW LAKEHOUSE LAYER</b><br>🥉 Bronze Stage (Parquet)<br>• Data inmutable tal cual llega<br>• Metadata: <code>_ingested_at</code>, <code>_source</code>"]:::bronze

    T1["🧹 Cleaning & Currency Alignment<br><code>cleaner.py</code> (UTF-8, deduplicación, tipos)<br><code>currency.py</code> (Normalización a USD)"]:::action

    S1["<b>3. CONFORMED ENTITIES LAYER</b><br>🥈 Silver Stage (Parquet)<br>• Entidades normalizadas y tipadas<br>• Columnas calculadas <code>*_usd</code>"]:::silver

    T2["🧩 Dimensional Modeling Engine<br><code>modeller.py</code> (Generación de Surrogate Keys)"]:::action

    G1["<b>4. CURATED ANALYTICAL LAYER</b><br>🥇 Gold Stage (Parquet)<br>• 1 Fact: <code>fact_transactions</code><br>• 7 Dims: Customer, Product, Store, Date..."]:::gold

    L1["🚀 Chunked Batch Loader<br><code>loader.py</code> (TRUNCATE + INSERT / COPY)"]:::action

    DW["<b>5. SERVING DATA WAREHOUSE</b><br>🗄️ PostgreSQL / SQL Server<br>• Índices B-Tree en FKs y Fechas<br>• Vistas Analíticas (<code>vw_*_kpis</code>)"]:::dw

    B_CON["🔌 Direct Connect / Import<br>Modelado DAX & Time Intelligence"]:::action

    PBI["<b>6. EXECUTIVE BI LAYER</b><br>📊 Power BI Dashboards<br>• Ventas & Rentabilidad Cross-Currency<br>• Campañas, Tiendas y Staffing"]:::bi

    F1 --> E1
    E1 --> B1
    B1 --> T1
    T1 --> S1
    S1 --> T2
    T2 --> G1
    G1 --> L1
    L1 --> DW
    DW --> B_CON
    B_CON --> PBI

```
---

## Contexto y Problemática de Negocio

### Escenario Operativo
- **Volumetría real:** Catálogo de >17,900 productos, 35 tiendas, >400 empleados y más de **4 millones de transacciones** a lo largo de 2 años de historial.
- **Entorno:** Operación descentralizada con reportes aislados en hojas de cálculo (Excel/CSV).

### Preguntas de Negocio Resueltas
1. **Rendimiento Global Homogéneo:** ¿Qué tiendas y países generan mayor volumen y margen real al convertir transacciones locales a moneda base (`USD`)?
2. **Impacto de Promociones:** ¿Las campañas de descuento aumentan las unidades vendidas o únicamente deterioran el margen neto?
3. **Rentabilidad por Categoría:** ¿Cuáles son las categorías y líneas de producto más rentables comparando precio de venta vs. costo de producción?
4. **Eficiencia Comercial:** ¿Qué empleados y tiendas presentan el mejor ratio de ventas y ticket promedio por transacción?
5. **Control de Devoluciones:** ¿Cuál es la tasa de retornos (`Return`) y en qué tiendas o productos se concentra?

---

## Arquitectura de la Solución

La ingeniería del proyecto sigue el patrón de **Arquitectura Medallion**, aislando responsabilidades y garantizando idempotencia en cada etapa:

| Capa | Script / Módulo | Formato Salida | Descripción y Transformaciones |
| :--- | :--- | :---: | :--- |
| **Fuentes** | `data/raw/` | `.xlsx` / `.csv` | 6 entidades transaccionales y maestras + cotizaciones históricas de divisas (FX). |
| **Bronze** | `src/extract/extractor.py` | `.parquet` | Ingesta cruda concurrente (`ThreadPoolExecutor` + Polars). Adiciona metadatos técnicos (`_ingested_at`, `_source_file`). |
| **Silver** | `src/transform/cleaner.py`<br>`src/transform/currency.py` | `.parquet` | Normalización de texto (UTF-8/mojibake en países e idiomas), deduplicación por (`Invoice ID`, `Line`), casteos de fechas, imputación de nulos y cálculo de importes normalizados a `USD` (`*_usd`). |
| **Gold** | `src/transform/modeller.py` | `.parquet` | Construcción del esquema dimensional estrella, generación de llaves subrogadas (*Surrogate Keys*) enteras y tablas listas para SQL. |
| **Serving**| `src/load/loader.py` | SQL Tables | Inserción por lotes (*chunked load* / `COPY`) hacia PostgreSQL/SQL Server con estrategia idempotente `TRUNCATE + INSERT`. |

---

## Modelo Dimensional

El esquema estrella en la capa **Gold** desacopla las métricas transaccionales de los atributos descriptivos para garantizar alto rendimiento analítico:

```mermaid
erDiagram
    DIM_CUSTOMERS ||--o{ FACT_TRANSACTIONS : "1:N"
    DIM_PRODUCTS ||--o{ FACT_TRANSACTIONS : "1:N"
    DIM_STORES ||--o{ FACT_TRANSACTIONS : "1:N"
    DIM_EMPLOYEES ||--o{ FACT_TRANSACTIONS : "1:N"
    DIM_DISCOUNTS ||--o{ FACT_TRANSACTIONS : "1:N"
    DIM_DATE ||--o{ FACT_TRANSACTIONS : "1:N"
    DIM_CURRENCY ||--o{ FACT_TRANSACTIONS : "1:N"

    FACT_TRANSACTIONS {
        int transaction_sk PK
        int customer_sk FK
        int product_sk FK
        int store_sk FK
        int employee_sk FK
        int discount_sk FK
        int date_key FK
        int currency_sk FK
        int quantity
        decimal unit_price_local
        decimal discount_amount_local
        decimal line_total_local
        decimal invoice_total_local
        decimal unit_price_usd
        decimal discount_amount_usd
        decimal line_total_usd
        decimal invoice_total_usd
    }

    DIM_CUSTOMERS {
        int customer_sk PK
        varchar customer_id
        varchar full_name
        varchar email
        varchar city
        varchar country
        varchar gender
        date birth_date
    }

    DIM_PRODUCTS {
        int product_sk PK
        varchar product_id
        varchar category
        varchar sub_category
        varchar color
        varchar size
        decimal production_cost_usd
    }

    DIM_STORES {
        int store_sk PK
        varchar store_id
        varchar country
        varchar city
        int employee_count
        decimal latitude
        decimal longitude
    }

    DIM_EMPLOYEES {
        int employee_sk PK
        varchar employee_id
        varchar store_id
        varchar full_name
        varchar position
    }

    DIM_DISCOUNTS {
        int discount_sk PK
        varchar category
        varchar sub_category
        date start_date
        date end_date
        decimal discount_pct
        varchar campaign_name
    }

    DIM_DATE {
        int date_key PK
        date full_date
        int year
        int quarter
        int month
        varchar month_name
        int day
        varchar day_of_week
        boolean is_weekend
    }

    DIM_CURRENCY {
        int currency_sk PK
        varchar currency_code
        date rate_date
        decimal exchange_rate_to_usd
    }
```

---

## Estrategia Multi-Moneda

Dado que las ventas se registran en `USD`, `EUR`, `CNY` y `GBP`, el módulo `src/transform/currency.py` resuelve la normalización financiera:

$$	ext{Line Total USD} = 	ext{Line Total Local} 	imes 	ext{FX Rate}(	ext{Moneda}, 	ext{Fecha})$$

- **Mapeo exacto:** Cruce diario/mensual contra cotizaciones históricas obtenidas vía API FX.
- **Doble Perspectiva:** La capa Gold preserva tanto el importe original en moneda local (auditoría/operación local) como el importe estandarizado en USD (consolidación ejecutiva).

---

## Stack Tecnológico

| Dominio | Tecnología | Justificación y Uso |
| :--- | :--- | :--- |
| **Pipeline & ETL** | `Python 3.10+` | Lenguaje central para orquestación y transformaciones. |
| **Data Processing** | `Polars` | Procesamiento multithread en memoria con performance superior sobre grandes datasets. |
| **Almacenamiento Intermedio** | `Apache Parquet` | Formato columnar comprimido para persistencia entre capas Bronze, Silver y Gold. |
| **Conectividad & DB** | `SQLAlchemy` / `psycopg2` | Inserción por lotes parametrizada y gestión de conexiones. |
| **Base de Datos** | `PostgreSQL` | Motor relacional para albergar el Data Warehouse Gold y las vistas analíticas. |
| **Visualización & BI** | `Power BI Desktop` | Modelado dimensional, medidas DAX avanzadas y tableros interactivos. |
| **Control de Versiones** | `Git` & `GitHub` | Control de versiones, documentación y estructuración de portafolio. |

---

## Estructura del Repositorio

```text
Proyecto_Retail_Analytics/
├── .gitignore                      # Exclusiones de Git (.venv, __pycache__, logs)
├── README.md                       # Documentación principal del proyecto
├── requirements.txt                # Dependencias de Python
├── main.py                         # Script orquestador del pipeline end-to-end
│
├── config/
│   ├── __init__.py
│   └── settings.py                 # Centralización de rutas, credenciales y constantes
│
├── data/
│   ├── raw/                        # Archivos fuente originales (bd_modelo.xlsx)
│   └── processed/                  # Almacenamiento intermedio en formato Parquet
│       ├── bronze/                 # Ingesta cruda con metadatos
│       ├── silver/                 # Tablas limpias y normalizadas (FX)
│       └── gold/                   # Esquema dimensional listo para SQL
│
├── src/
│   ├── __init__.py
│   ├── extract/
│   │   ├── __init__.py
│   │   └── extractor.py            # Lectura concurrente con Polars -> Capa Bronze
│   ├── transform/
│   │   ├── __init__.py
│   │   ├── cleaner.py              # Limpieza, encoding, tipado y nulos -> Capa Silver
│   │   ├── currency.py             # Normalización de tipo de cambio multi-moneda
│   │   └── modeller.py             # Creación de Hechos, Dimensiones y SKs -> Capa Gold
│   ├── load/
│   │   ├── __init__.py
│   │   └── loader.py               # Carga por lotes (chunksize) a PostgreSQL
│   └── utils/
│       ├── __init__.py
│       └── logger.py               # Configuración de logs y auditoría de ejecución
│
├── sql/
│   ├── 01_schema.sql               # DDL de tablas, llaves e índices del esquema Gold
│   ├── 02_views_kpis.sql           # Vistas analíticas con consultas analíticas de negocio
│   └── 03_data_checks.sql          # Consultas de validación e integridad de datos
│
├── powerbi/
│   └── retail_analytics.pbix       # Archivo de Power BI con modelo y dashboards
│
├── diagrams/                       # Diagramas de arquitectura y modelo de datos
│   ├── arquitectura.png
│   └── modelo_estrella.png
│
└── docs/                           # Documentación de alcance y requerimientos
    └── documento_alcance.docx
```

---

## Instalación y Guía de Ejecución

### 1. Clonar el repositorio y configurar el entorno
```bash
git clone https://github.com/tu-usuario/Proyecto_Retail_Analytics.git
cd Proyecto_Retail_Analytics

# Crear y activar entorno virtual
python -m venv .venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt
```

### 2. Configurar variables de entorno
Crea un archivo `.env` en la raíz del proyecto tomando como base las siguientes variables:
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=retail_dw
DB_USER=postgres
DB_PASSWORD=tu_password
FX_API_KEY=tu_api_key_opcional
```

### 3. Crear el esquema en la base de datos
Ejecuta el script DDL en tu instancia de PostgreSQL:
```bash
psql -h localhost -U postgres -d retail_dw -f sql/01_schema.sql
```

### 4. Ejecutar el Pipeline ETL Completo
Ejecuta el orquestador general para procesar las capas **Bronze → Silver → Gold** y cargar a la base de datos:
```bash
python main.py
```

### 5. Validar la Carga y Desplegar Vistas Analíticas
```bash
psql -h localhost -U postgres -d retail_dw -f sql/03_data_checks.sql
psql -h localhost -U postgres -d retail_dw -f sql/02_views_kpis.sql
```

---

## Vistas SQL & Consultas Analíticas

El repositorio incluye en `sql/02_views_kpis.sql` vistas precalculadas y optimizadas para reporting:

- `vw_ventas_por_pais_moneda`: Comparativo de facturación y ticket promedio en moneda local vs. USD.
- `vw_rentabilidad_categoria`: Margen bruto (*Unit Price* vs. *Production Cost*) consolidado por categoría.
- `vw_efectividad_descuentos`: Análisis de elevación (*uplift*) de ventas durante campañas promocionales.
- `vw_tasa_devoluciones`: Proporción de transacciones de tipo *Return* clasificadas por tienda y producto.
- `vw_ranking_tiendas`: Ingresos totales y facturación media por empleado.
- `vw_top_productos`: Ranking de artículos por volumen de unidades y margen generado.
- `vw_ventas_yoy_mom`: Series temporales con cálculo de variaciones interanuales y mensuales.

---

## Métricas Clave & Medidas DAX

Medidas principales implementadas en el modelo semántico de Power BI:

```dax
-- Ventas Totales en USD
Ventas Totales USD = 
SUM(fact_transactions[line_total_usd])

-- Ticket Promedio USD
Ticket Promedio USD = 
DIVIDE([Ventas Totales USD], DISTINCTCOUNT(fact_transactions[invoice_id]), 0)

-- Margen Bruto %
Margen Bruto % = 
VAR TotalCost = SUMX(fact_transactions, fact_transactions[quantity] * RELATED(dim_products[production_cost_usd]))
RETURN DIVIDE([Ventas Totales USD] - TotalCost, [Ventas Totales USD], 0)

-- Variación Interanual (YoY %)
Ventas YoY % = 
VAR VentasPrev = CALCULATE([Ventas Totales USD], SAMEPERIODLASTYEAR(dim_date[full_date]))
RETURN DIVIDE([Ventas Totales USD] - VentasPrev, VentasPrev, 0)

-- Tasa de Devolución %
Tasa Devolución % = 
VAR Devoluciones = CALCULATE(COUNTROWS(fact_transactions), fact_transactions[quantity] < 0)
VAR TotalTransacciones = COUNTROWS(fact_transactions)
RETURN DIVIDE(Devoluciones, TotalTransacciones, 0)
```

---

## Tableros en Power BI

El archivo `powerbi/retail_analytics.pbix` contiene 3 páginas de reporte interactivo:

1. **Ventas y Rentabilidad Global:** Visión ejecutiva multi-moneda con mapa geográfico de facturación por país, tendencias temporales, top productos y comparativas YoY.
2. **Campañas y Descuentos:** Análisis de elasticidad promocional, margen neto post-descuento y efectividad por categoría.
3. **Desempeño de Tiendas y Empleados:** Ranking de tiendas por volumen de facturación, ventas por empleado y dispersión geográfica.

---

## Pruebas de Calidad de Datos

El script `sql/03_data_checks.sql` automatiza las siguientes validaciones post-carga:
- [x] **Integridad Referencial:** Detección de llaves foráneas huérfanas en `fact_transactions`.
- [x] **Completitud:** Verificación de nulos en columnas obligatorias y claves primarias.
- [x] **Unicidad:** Validación de no duplicidad a nivel de grano (`Invoice ID` + `Line`).
- [x] **Reconciliación de Volumetría:** Comparación de conteo de registros entre archivos Parquet Gold y tablas SQL.
- [x] **Consistencia FX:** Verificación de la tasa de cambio aplicada sobre muestras de transacciones en distintas monedas.

---

## 👤 Autor

**Guillermo Suero**  
*Data Engineer Jr. & Data Analyst*  
- **LinkedIn:** [linkedin.com/in/guisu2001](https://www.linkedin.com/in/guisu2001/)  
- **GitHub:** [@GuillermoSuero](https://github.com/GuillermoSuero)  
- **Email:** guisudelacruz01@gmail.com