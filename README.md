<p align="center">
  <img src="assets/portada.jpg" alt="Vendedora ordenando prendas en una tienda de ropa" width="100%">
</p>

<h1 align="center">Analítica de Ventas para Retail de Moda</h1>
<p align="center">Reúne las ventas de 7 países en una sola moneda para comparar tiendas, márgenes y descuentos</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python: 3.10+">
  <img src="https://img.shields.io/badge/Polars-ETL-CD792C?logo=polars&logoColor=white" alt="Polars: ETL">
  <img src="https://img.shields.io/badge/PostgreSQL-15+-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL: 15+">
  <img src="https://img.shields.io/badge/estado-en%20dise%C3%B1o-F59E0B" alt="estado: en diseño">
</p>

| Ficha |  |
| :--- | :--- |
| **Sector** | Retail · moda |
| **Usuarios** | Gerencia comercial y jefes de tienda |
| **Entrada** | Ventas, tiendas, productos, empleados, clientes, descuentos y tipos de cambio |
| **Salida** | Modelo de ventas en SQL y tableros en Power BI |
| **Estado** | Diseño documentado; el código aún no está publicado |

## Contenido

[Resumen](#resumen) · [Problema de negocio](#problema-de-negocio) · [Cómo funciona](#cómo-funciona) · [Arquitectura](#arquitectura) · [Modelo de datos](#modelo-de-datos) · [Indicadores](#indicadores) · [Tecnologías](#tecnologías) · [Estructura](#estructura-del-repositorio) · [Uso](#instalación-y-uso) · [Estado](#estado-del-proyecto) · [Datos](#datos-de-referencia) · [Documentación](#documentación) · [Autor](#autor)

## Resumen

Este proyecto propone una plataforma de análisis para una cadena de moda con 35 tiendas en 7 países y ventas en 4 monedas (`USD`, `EUR`, `CNY` y `GBP`). Limpia los datos de cada país, convierte los importes a dólares y los organiza en un modelo listo para Power BI.

> Por ahora el repositorio contiene el diseño de la solución: problema, arquitectura, modelo de datos e indicadores. El código se publicará por etapas.

## Problema de negocio

Cada país reporta en su propia moneda y en archivos separados. Así no se puede saber qué tienda rinde mejor ni si una promoción dejó ganancia.

| Pregunta | Cómo la responde |
| :--- | :--- |
| ¿Qué tiendas y países venden más? | Convierte cada venta a dólares con el tipo de cambio de su fecha |
| ¿Los descuentos dejan ganancia? | Compara unidades y margen con y sin campaña |
| ¿Qué categorías son más rentables? | Cruza el precio de venta con el costo de producción |
| ¿Dónde se concentran las devoluciones? | Mide la tasa por tienda y por producto |

## Cómo funciona

<p align="center">
  <img src="assets/diagrama_como_funciona.svg" alt="Cómo funciona: Analítica de Ventas para Retail de Moda" width="100%">
</p>

## Arquitectura

Los datos pasan por tres capas: **Bronze** guarda el archivo original, **Silver** lo limpia y convierte la moneda, y **Gold** lo organiza para el análisis.

<p align="center">
  <img src="assets/diagrama_arquitectura.svg" alt="Arquitectura: Analítica de Ventas para Retail de Moda" width="100%">
</p>

## Modelo de datos

El importe se conserva en moneda local y en dólares: el primero sirve para auditar cada tienda y el segundo para comparar países.

<p align="center">
  <img src="assets/diagrama_modelo_datos.svg" alt="Modelo de datos: Analítica de Ventas para Retail de Moda" width="100%">
</p>

## Indicadores

| Indicador | Cómo se calcula |
| :--- | :--- |
| **Ventas totales (USD)** | Suma del importe de cada línea convertido a dólares |
| **Ticket promedio** | Ventas totales ÷ número de facturas |
| **Margen bruto** | (Ventas − costo de producción) ÷ ventas |
| **Tasa de devolución** | Líneas devueltas ÷ total de líneas |

Las fórmulas DAX están en el [detalle técnico](docs/detalle_tecnico.md).

## Tecnologías

| Tecnología | Para qué se usa | Estado |
| :--- | :--- | :--- |
| **Python** | Coordinar el proceso completo | Previsto |
| **Polars** | Procesar millones de ventas con rapidez | Previsto |
| **Parquet** | Guardar cada capa en archivos livianos | Previsto |
| **PostgreSQL** | Alojar el modelo de ventas y las vistas SQL | Previsto |
| **SQLAlchemy** | Cargar los datos a la base por lotes | Previsto |
| **Power BI** | Mostrar ventas, campañas y desempeño de tiendas | Previsto |

## Estructura del repositorio

```text
analitica-ventas-moda/
├── docs/          # Detalle técnico de la solución
└── assets/        # Imágenes y diagramas
```

La estructura prevista para el código está en el [detalle técnico](docs/detalle_tecnico.md).

## Instalación y uso

```bash
git clone https://github.com/GuillermoSuero/analitica-ventas-moda.git
cd analitica-ventas-moda

# Disponible cuando se publique el código
pip install -r requirements.txt
psql -d retail_dw -f sql/01_schema.sql    # crea las tablas
python main.py                            # ejecuta el proceso completo
```

## Estado del proyecto

- [x] Problema, preguntas de negocio e indicadores
- [x] Arquitectura y modelo de datos
- [ ] Código de extracción, limpieza y conversión de moneda
- [ ] Tablas y vistas en PostgreSQL
- [ ] Tableros en Power BI

## Datos de referencia

La cadena, las tiendas y las cifras se usan solo como referencia. No se incluyen datos reales ni información confidencial de ninguna empresa.

La foto de portada fue generada con IA y es solo ilustrativa.

## Documentación

- **[Detalle técnico](docs/detalle_tecnico.md)**: capas, conversión de moneda, vistas SQL, medidas DAX y controles de calidad

## Autor

**Guillermo Suero** · Data Analyst y Data Engineer Jr.

[LinkedIn](https://www.linkedin.com/in/guisu2001/) · [GitHub](https://github.com/GuillermoSuero) · [guisudelacruz01@gmail.com](mailto:guisudelacruz01@gmail.com)
