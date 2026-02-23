| # | Requirement           | Cron Expression | Explanation                               |
| - | --------------------- | --------------- | ----------------------------------------- |
| 1 | Daily at 2 AM         | `0 2 * * *`     | Ejecuta a las 2:00 AM todos los días      |
| 2 | Hourly at :15         | `15 * * * *`    | Ejecuta a minuto 15 de cada hora          |
| 3 | Monday 6 AM           | `0 6 * * 1`     | Ejecuta lunes a las 6:00 AM               |
| 4 | 1st of month midnight | `0 0 1 * *`     | Ejecuta el día 1 de cada mes a medianoche |
| 5 | Every 15 min          | `*/15 * * * *`  | Ejecuta cada 15 minutos                   |
| 6 | Weekdays 8 AM         | `0 8 * * 1-5`   | Ejecuta 8:00 AM de lunes a viernes        |

[Pipeline 1: Warehouse Refresh]
        |
        ├──→ [Pipeline 5: ML Features]
        |           |
        |           └──→ [ML Scoring Job (external)]
        |
        └──→ [Pipeline 6: Data Quality Checks]

[Pipeline 2: Clickstream Aggregation]
        |
        └──→ [Pipeline 6: Data Quality Checks]

[Pipeline 3: Financial Close]
    Step1→Step2→Step3→Step4→Step5
        |
        └──→ [Pipeline 6: Data Quality Checks]

[Pipeline 4: Partner Ingestion]
        |
        └──→ [Pipeline 6: Data Quality Checks]