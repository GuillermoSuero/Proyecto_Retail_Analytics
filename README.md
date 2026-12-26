<h1 align="center">Proyecto de Inteligencia de Ventas para Moda Internacional</h1>
<p align="center">Reúne las ventas de una cadena de moda en 7 países, en una sola moneda, para comparar tiendas, márgenes y descuentos</p>

<p align="center">
  <img src="assets/portada.svg" alt="Vendedora ordenando prendas en una tienda de ropa" width="100%">
</p>

<p align="center">
  <img src="assets/logos.svg" alt="Herramientas: Python, Polars, Parquet, PostgreSQL, SQLAlchemy, Power BI" height="56">
</p>

| Ficha |  |
| :--- | :--- |
| **Sector** | Retail · moda |
| **Usuarios** | Gerencia comercial y jefes de tienda |
| **Entrada** | Ventas, tiendas, productos, empleados, clientes, descuentos y tipos de cambio |
| **Salida** | Modelo de ventas en SQL y tableros en Power BI |
| **Estado** | Diseño documentado; el código aún no está publicado |

## Contenido

[Resumen](#resumen) · [Problema de negocio](#problema-de-negocio) · [Proceso](#proceso) · [Arquitectura](#arquitectura) · [Modelo de datos](#modelo-de-datos) · [Indicadores](#indicadores) · [Tecnologías](#tecnologías) · [Estructura](#estructura-del-repositorio) · [Uso](#instalación-y-uso) · [Estado](#estado-del-proyecto) · [Datos](#datos-de-referencia) · [Documentación](#documentación) · [Autor](#autor)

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

## Proceso

<p align="center">
  <img src="assets/diagrama_proceso.svg" alt="Diagrama de proceso: Proyecto de Inteligencia de Ventas para Moda Internacional" width="100%">
</p>

| Fase | Qué ocurre | Resultado |
| :--- | :--- | :--- |
| **1 · Preparación** | Cada país envía sus archivos y se guarda una copia original | Capa Bronze |
| **2 · Transformación** | Se limpian los datos y se convierten los importes | Capa Silver en dólares |
| **3 · Control** | Se construye el modelo, se carga y se comprueba | Tablas verificadas |
| **4 · Análisis** | Gerencia revisa los resultados y decide | Acciones comerciales |

La ficha completa, con responsables, actividades y reglas, está en [docs/proceso.md](docs/proceso.md).

## Arquitectura

Los datos pasan por tres capas: **Bronze** guarda el archivo original, **Silver** lo limpia y convierte la moneda, y **Gold** lo organiza para el análisis.

<p align="center">
  <img src="assets/diagrama_arquitectura.svg" alt="Arquitectura: Proyecto de Inteligencia de Ventas para Moda Internacional" width="100%">
</p>

## Modelo de datos

El importe se conserva en moneda local y en dólares: el primero sirve para auditar cada tienda y el segundo para comparar países.

<p align="center">
  <img src="assets/diagrama_modelo_datos.svg" alt="Modelo de datos: Proyecto de Inteligencia de Ventas para Moda Internacional" width="100%">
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

<p align="center">
  <img src="assets/herramientas.svg" alt="Panel de herramientas del proyecto" width="100%">
</p>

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
git clone https://github.com/GuillermoSuero/Proyecto_Retail_Analytics.git analitica-ventas-moda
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

La portada es una ilustración de referencia. Los logos pertenecen a sus respectivos dueños y solo identifican las herramientas usadas.

## Documentación

- **[Proceso](docs/proceso.md)**: alcance, responsables, actividades, decisiones y excepciones
- **[Detalle técnico](docs/detalle_tecnico.md)**: capas, conversión de moneda, vistas SQL, medidas DAX y controles de calidad

## Autor

**Guillermo Suero** · Data Analyst y Data Engineer Jr.

[LinkedIn](https://www.linkedin.com/in/guisu2001/) · [GitHub](https://github.com/GuillermoSuero) · [guisudelacruz01@gmail.com](mailto:guisudelacruz01@gmail.com)
