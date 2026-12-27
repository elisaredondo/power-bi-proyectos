# Proyectos de Business Intelligence y Análisis de Datos (Power BI)

Repositorio de proyectos prácticos desarrollados en Power BI Desktop y Power BI Service, abarcando conexión a bases de datos relacionales, procesos ETL con Power Query, modelado dimensional, cálculos con DAX, diseño de dashboards interactivos.

## Proyectos y hoja de ruta

### Centro de Mascotas — Análisis comercial, márgenes y logística *(en desarrollo)*
Dashboard interactivo conectado directamente a la base de datos relacional **PostgreSQL 18** (`v2/`, 16 tablas) del repositorio de SQL ([`centro-mascotas`](<https://github.com/elisaredondo/sql-postgresql-proyectos>)).

- **Fuente y modelado:** conexión directa (`Import`) a PostgreSQL, preparación de tipos en Power Query y construcción de un modelo en estrella (tabla `Calendario`, hechos de ventas y envíos separados para evitar duplicar `coste_envio`, y dimensiones de productos, centros, clientes y ciudades).
- **KPIs y páginas previstas:**
  1. *Ventas y estacionalidad:* evolución mensual de ingresos, ticket medio, peso del canal `online` y picos por categoría de producto.
  2. *Canal físico vs. online:* comparativa entre productos y servicios (citas) y evolución anual.
  3. *Rentabilidad real:* margen bruto vs. margen neto tras descontar costes históricos de producto y `coste_envio` asumido por la tienda (incluyendo pérdidas de pedidos fallidos).
  4. *Operativa logística:* estado de envíos, rutas origen-destino y tasa de entregas fallidas por ciudad.
- **Validación cruzada:** cada KPI principal en DAX se contrasta con los resultados obtenidos en `v2/03_queries.sql` del repositorio de SQL.

## Estructura del repositorio

```text
power-bi-proyectos/
├── .gitignore
├── README.md
└── centro-mascotas/           ← (próximamente)
    ├── README.md              ← decisiones de modelado, DAX 
    ├── centro_mascotas.pbix   ← archivo de Power BI Desktop
    └── capturas/              ← imágenes de las páginas del dashboard
```

## Stack tecnológico

- **Visualización y BI:** Power BI Desktop, Power BI Service
- **Fuentes de datos:** PostgreSQL 18 (SQL)
- **ETL y Modelado:** Power Query (lenguaje M), Modelo en Estrella
- **Lenguajes y Analítica:** DAX, SQL, Python (integración puntual de ML)
- **Control de versiones:** Git, GitHub

## Contexto

- **Proyectos propios:** dashboards *end-to-end* conectados a bases de datos diseñadas en mi portfolio de SQL y PostgreSQL.
- **Formación:** prácticas desarrolladas a partir del curso *Domina Power BI desde cero: Power Query, DAX, Análisis de datos, Dashboard, Gráficos, Business Intelligence, IA aplicada* (Udemy), documentadas como portfolio técnico.

*Se ha utilizado IA como apoyo de revisión (estructura, documentación Markdown y validación de medidas y diseño del modelo).*
