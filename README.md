<h1 align="center">Curso de Data Engineering · dbt + Snowflake</h1>

<p align="center">
  <b>Un proyecto dbt completo sobre un e-commerce, construido día a día en la formación de Data Engineering de Cívica.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white" alt="dbt">
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white" alt="Snowflake">
  <img src="https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Arquitectura-Medallion-c4b5fd" alt="Medallion">
  <img src="https://img.shields.io/badge/Modelos-30-0ea5e9" alt="30 modelos">
</p>

---

## Qué es

Un e-commerce ficticio (usuarios, pedidos, productos, promociones, eventos web y un presupuesto en Google Sheets) llega en bruto a Snowflake. Este repositorio lo transforma con **dbt** en un modelo dimensional listo para analítica, siguiendo la **arquitectura Medallion** de Cívica: Bronze → Silver → Gold.

Cada rama `dia-XX` corresponde a un día del curso, y su pull request a `main` recoge lo aprendido ese día.

## Arquitectura

```mermaid
flowchart LR
    subgraph B[BRONZE · solo source]
      S1[(sql_server_dbo<br/>7 tablas)]
      S2[(google_sheets<br/>budget)]
    end
    subgraph SV[SILVER]
      ST[stg_* · vistas 1:1<br/>renombrado y casteo]
      SL[slv_* · tablas<br/>sin borrados, deduplicadas]
      SN[snapshots · SCD2]
    end
    subgraph G[GOLD]
      I[int_* · lógica de apoyo]
      C[core · dim_* / fct_*]
      M[marketing · agg_user_purchases]
      P[product · agg_user_sessions]
    end
    S1 --> ST --> SL --> I --> C
    S2 --> ST
    SL --> SN
    C --> M
    C --> P
    M --> D[[Cuadro de mando<br/>de Marketing]]
```

| Capa | Prefijo | Materialización | Responsabilidad |
|---|---|---|---|
| **Bronze** | `source()` | (la carga Fivetran) | dbt solo la declara, nunca escribe en ella |
| **Staging** | `stg_` | vista | Renombrar y castear, 1:1 con el origen. Expone los borrados lógicos como `is_deleted` |
| **Silver** | `slv_` | tabla / incremental | Quitar borrados y deduplicar por clave de negocio. Primer punto con unicidad garantizada |
| **Gold** | `int_`, `dim_`, `fct_`, `agg_` | tabla | Modelo dimensional compartido y agregados por dominio |

El detalle de las capas y el linaje está en [`docs/architecture.md`](docs/architecture.md).

## Lo que se trabaja en el proyecto

| Área | Qué hay |
|---|---|
| **Modelado** | Esquema en estrella con dimensiones (`dim_users`, `dim_products`, `dim_addresses`, `dim_dates`) y hechos (`fct_orders`, `fct_order_items`, `fct_events`) |
| **Incrementales** | `slv_..._events` con estrategia `merge` |
| **Snapshots** | Histórico SCD tipo 2 del presupuesto (`check`) |
| **Contratos y versiones** | `dim_users` con contrato forzado (nombres, tipos y `not_null` aplicados en Snowflake) y dos versiones del modelo |
| **Calidad del dato** | Tests genéricos (`unique`, `not_null`, `relationships`, `accepted_values`), un test genérico propio (`positive_values`), tests singulares y **unit tests** con fixtures |
| **Macros y hooks** | Macros reutilizables, `generate_schema_name` por entorno, grants sobre Gold y un resumen del run en `on-run-end` |
| **Gobierno** | Grupos, `exposures` para el linaje hacia el dashboard, selectores con nombre y documentación con bloques `{% docs %}` |
| **Entornos** | Las databases llegan por variable de entorno (`DBT_SILVER_DB`, `DBT_GOLD_DB`): el mismo código sirve en DEV, PRE y PRO |

## Estructura

```
models/
├── bronze/        sources de SQL Server y Google Sheets
├── staging/       stg_*  · vistas 1:1
├── silver/        slv_*  · tablas limpias y deduplicadas
└── gold/
    ├── intermediate/   int_*
    ├── core/           dim_* y fct_*
    ├── marketing/      agg_user_purchases + exposure
    └── product/        agg_user_sessions
macros/            utilidades, hooks y operaciones (grants)
snapshots/         SCD2 del presupuesto
seeds/             country_codes
tests/             genéricos, singulares y fixtures de unit tests
analyses/          consultas exploratorias
docs/              arquitectura y bloques de documentación
```

## Cómo ejecutarlo

```bash
# Variables de entorno de las databases de destino
export DBT_SILVER_DB=SILVER_DB_DEV
export DBT_GOLD_DB=GOLD_DB_DEV

dbt deps                          # instala dbt_utils
dbt build                         # modelos + tests + snapshots + seeds
dbt build --selector gold_marketing   # solo el mart de Marketing y sus padres
dbt docs generate && dbt docs serve   # documentación y grafo de linaje
```

Necesita un `profiles.yml` con una conexión a Snowflake (o configurar el proyecto en dbt Platform).

## Relacionado

El proyecto final del curso, con datos reales de mercado y un dashboard en Power BI, está en **[goldentime_dbt](https://github.com/fpanero/goldentime_dbt)**.

---

<p align="center"><sub><b>Franco Panero</b> · Data Engineer Trainee en Cívica · <a href="https://fpanero.github.io">fpanero.github.io</a> · <a href="https://www.linkedin.com/in/franco-panero">LinkedIn</a></sub></p>
