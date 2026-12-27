# Centro de Mascotas — Dashboard en Power BI

Análisis comercial y operativo de una cadena de centros de mascotas conectado a la base de datos PostgreSQL (`centro_mascotas_v2`).

*(Opcional: añadir enlace al repositorio SQL del proyecto)*

## 1. Conexión y ETL (Power Query)

- **Origen:** PostgreSQL (`localhost:5432`), modo **Import** (16 tablas).
- **Limpieza estructural:** eliminación del prefijo `public ` en nombres de tabla y de las columnas de navegación automática (`public.*`) para conservar únicamente las claves foráneas y atributos reales.
- **Tipado de datos:**
  - Importes monetarios (`precio_unitario`, `coste_unitario`, `coste_envio`, `precio`, `coste`, `precio_base`) convertidos a **Número decimal fijo** para garantizar precisión exacta en cálculos de ingresos y margen.
  - `clientes[telefono]` mantenido como **Texto**.
  - Columnas de fecha/hora: en `citas` se extrajeron `Fecha` y `Hora` (entero, para agrupar franjas); en `tickets` se extrajo una columna de solo fecha (`Fecha.1`, renombrable a `fecha_dia`) para relacionarla con el calendario.

## 2. Modelado de datos

![Modelo de datos en Power BI](img/modelo_datos.png)

- **Relación `envios` → `tickets`:** cardinalidad `*:1` ajustada a dirección de filtro cruzado **Única** (por defecto venía como *Ambas*) para asegurar una propagación limpia de filtros desde `tickets` hacia `envios`.
- **Relaciones inactivas:** se mantienen inactivas las 5 rutas secundarias detectadas (`ciudades`–`tarifas_envio`, `centros`–`tickets`, `clientes`–`mascotas`, `razas`–`especies`, `especies`–`productos`) para evitar ambigüedad en el modelo.
- **Tabla `Calendario` (DAX):** generada a partir del rango de años completos de `tickets`, con columnas `Año`, `MesNum`, `Mes` (ordenado por `MesNum`), `MesAño` y `Trimestre`, y marcada como tabla de fechas. El código completo está en [`dax/calendario_y_medidas.dax`](dax/calendario_y_medidas.dax).

## 3. Dashboards y validación con SQL *(en progreso)*

- **Página 1 — Ventas, estacionalidad y canal:** réplica y validación frente a las consultas `2.1`, `2.2` y `2.3` de `03_queries.sql`.
