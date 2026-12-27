# Centro de Mascotas — Dashboard en Power BI *(en desarrollo)*

Dashboard interactivo de ventas, estacionalidad, rentabilidad y logística para una cadena de centros de mascotas (tienda física, online, peluquería y veterinario). Conectado a la base de datos PostgreSQL 18 ([`centro_mascotas_v2`](https://github.com/elisaredondo/sql-postgresql-proyectos/tree/main/proyectos-propios/centro-mascotas/v2), 16 tablas) documentada en el repositorio `sql-postgresql-proyectos`, cuyas consultas en `03_queries.sql` sirven como fuente de validación cruzada frente a las medidas DAX.

<!-- Descomentar cuando esté terminada la Página 1:
![Página 1 — Ventas, estacionalidad y canal](pagina_1_ventas.png)
-->

## Estructura del repositorio

| Archivo | Contenido principal |
| :--- | :--- |
| `centro-mascotas.pbix` | Archivo principal de Power BI Desktop (conexión **Import**, ETL, modelo y visualizaciones) |
| `dax/calendario_y_medidas.dax` | Código DAX de la tabla `Calendario` y *(en curso)* columnas calculadas y medidas de negocio |
| `modelo_datos.png` | Captura de la Vista de modelo con las 17 tablas y sus relaciones |
| `README.md` | Documentación de conexión, limpieza, modelado y seguimiento de páginas |

## 1. Conexión y ETL (Power Query)

- **Origen:** PostgreSQL 18 (instancia local), modo **Import** (16 tablas).
- **Limpieza estructural:** eliminación del prefijo `public ` en los nombres de tabla y de las columnas de navegación automática (`public.*`), conservando únicamente claves primarias/foráneas y atributos reales.
- **Tipado de datos:**
  - Columnas monetarias (`detalle_ticket[precio_unitario]`, `detalle_ticket[coste_unitario]`, `envios[coste_envio]`, `productos[precio]`, `productos[coste]`, `tipo_servicio[precio_base]` y tarifas/servicios equivalentes) pasadas a **Número decimal fijo** para evitar imprecisiones de coma flotante en cálculos de ingresos y márgenes.
  - `clientes[telefono]` conservado como **Texto**.
  - **Fechas y horas:** en `citas` se extrajeron columnas de solo fecha (`Fecha`) y franja horaria entera (`Hora`); en `tickets` se conservó `fecha_hora` y se añadió una columna de solo fecha (`Fecha.1`) para enlazar con la tabla `Calendario`.

## 2. Modelado de datos

![Modelo de datos — Centro de Mascotas](modelo_datos.png)

- **Dirección de filtro cruzado:** la relación `envios[ticket_id]` → `tickets[id]` (`*:1`) se ajustó de *Ambas* a **Única** para que los filtros fluyan de forma limpia desde `tickets` hacia `envios`.
- **Relaciones inactivas:** se mantienen desactivadas las 5 rutas secundarias detectadas automáticamente (`ciudades`–`tarifas_envio`, `centros`–`tickets`, `clientes`–`mascotas`, `razas`–`especies`, `especies`–`productos`) para evitar ambigüedad en el modelo.
- **Tabla `Calendario` (DAX):** generada cubriendo años completos a partir de `tickets[Fecha.1]`, marcada como tabla de fechas sobre `Date`, con `Mes` ordenado por `MesNum` y resumen desactivado en `Año` y `MesNum`.

```dax
Calendario =
VAR FechaMin = DATE(YEAR(MIN(tickets[Fecha.1])), 1, 1)
VAR FechaMax = DATE(YEAR(MAX(tickets[Fecha.1])), 12, 31)
RETURN
ADDCOLUMNS(
    CALENDAR(FechaMin, FechaMax),
    "Año", YEAR([Date]),
    "MesNum", MONTH([Date]),
    "Mes", FORMAT([Date], "mmm"),
    "MesAño", FORMAT([Date], "yyyy-mm"),
    "Trimestre", "T" & QUARTER([Date])
)
```

> Relación activa: `Calendario[Date]` (`1`) → `tickets[Fecha.1]` (`*`).

## 3. Páginas y validación con SQL *(en curso)*

- **Página 1 — Ventas, estacionalidad y canal:** réplica y contraste en DAX frente a las consultas `2.1` (ingresos netos, tickets y % online), `2.2` (estacionalidad por `tipo_producto` y mes) y `2.3` (mix Producto vs. Servicio por año y canal).
- **Próximas páginas:** rentabilidad neta / margen por categoría y logística de envíos (tiempos de entrega y costes por ruta).

## Stack tecnológico

- **BI y visualización:** Power BI Desktop, Power Query (M), DAX
- **Fuente de datos:** PostgreSQL 18 (`sql-postgresql-proyectos/proyectos-propios/centro-mascotas`)
- **Control de versiones:** Git, GitHub

## Contexto

Proyecto propio de extremo a extremo conectado al esquema V2 diseñado en PostgreSQL (`centro-mascotas`), orientado a trasladar el análisis SQL a un modelo semántico y un dashboard interactivo con validación numérica entre ambas capas.

*Se ha utilizado IA como apoyo de revisión (redacción, formato Markdown y depuración de expresiones Power Query/DAX).*
