# Proceso de consolidación y análisis de ventas

[← Volver al README](../README.md)

| Ficha del proceso |  |
| :--- | :--- |
| **Objetivo** | Comparar las ventas de todos los países con una misma moneda y las mismas reglas. |
| **Alcance** | Empieza con el envío de archivos de cada país. Termina con la decisión comercial. |
| **Frecuencia** | Por definir con el negocio |
| **Entradas** | Ventas, tiendas, productos, empleados, clientes, descuentos y tipos de cambio |
| **Salidas** | Modelo de ventas, vistas SQL y tableros |
| **Estado** | Es el diseño previsto. Todavía no está implementado. |

## Diagrama

<p align="center">
  <img src="../assets/diagrama_proceso.svg" alt="Proceso de consolidación y análisis de ventas" width="100%">
</p>

El diagrama se lee de arriba hacia abajo. Cada columna es un responsable y cada franja horizontal, una fase.

## Responsables

| Responsable | Función |
| :--- | :--- |
| Países y tiendas | Envían y corrigen los archivos |
| Pipeline de datos | Extrae, limpia, convierte y modela |
| Base de datos SQL | Guarda las tablas y ejecuta los controles |
| Gerencia comercial | Revisa los tableros y decide |

## Actividades

| N.° | Actividad | Responsable | Detalle | Documento o sistema |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Enviar ventas y datos maestros | Países y tiendas | Enviar las ventas y los datos maestros | Excel / CSV |
| 2 | Extraer y guardar la copia original | Pipeline de datos | Guardar cada archivo sin cambios, con su fecha de carga | Bronze |
| 3 | ¿Estructura válida? | Pipeline de datos | Comprobar columnas y tipos esperados | — |
| 4 | Corregir los archivos observados | Países y tiendas | Corregir el archivo señalado y volver al paso 1 | — |
| 5 | Limpiar textos, fechas y duplicados | Pipeline de datos | Unificar textos y fechas, y quitar facturas duplicadas | Silver |
| 6 | Convertir los importes a dólares | Pipeline de datos | Aplicar el tipo de cambio de la fecha de venta | — |
| 7 | Construir el modelo de ventas | Pipeline de datos | Organizar una tabla de ventas y siete dimensiones | Gold |
| 8 | Cargar tablas de hechos y dimensiones | Base de datos SQL | Reemplazar el contenido de las tablas | PostgreSQL |
| 9 | ¿Supera los controles? | Base de datos SQL | Revisar claves, nulos, duplicados y totales | — |
| 10 | Corregir la regla y reprocesar | Pipeline de datos | Ajustar la regla que falló y volver al paso 7 | — |
| 11 | Actualizar las vistas de negocio | Base de datos SQL | Refrescar las vistas de margen, descuentos y devoluciones | PostgreSQL |
| 12 | Revisar ventas, margen y devoluciones | Gerencia comercial | Comparar tiendas, categorías y campañas | Power BI |
| 13 | Decidir acciones comerciales | Gerencia comercial | Definir cambios en precios, campañas o surtido | — |

## Decisiones

| Decisión | Si la respuesta es sí | Si la respuesta es no |
| :--- | :--- | :--- |
| 3. ¿Estructura válida? | Continúa en el paso 5 | Vuelve al país, paso 4 |
| 9. ¿Supera los controles? | Se actualizan las vistas, paso 11 | Se corrige y reprocesa, paso 10 |

## Excepciones

| Situación | Tratamiento |
| :--- | :--- |
| Falta el tipo de cambio de una fecha | La venta queda observada hasta completar la tasa |
| Una factura llega repetida | Se conserva una sola línea por factura y número de línea |
| La carga se interrumpe | Se repite completa; el reemplazo evita duplicados |

## Indicadores del proceso

| Indicador | Cómo se calcula |
| :--- | :--- |
| Ventas totales (USD) | Suma del importe de cada línea convertido a dólares |
| Ticket promedio | Ventas totales ÷ número de facturas |
| Margen bruto | (Ventas − costo de producción) ÷ ventas |
| Tasa de devolución | Líneas devueltas ÷ total de líneas |
