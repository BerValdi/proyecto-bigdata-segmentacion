# Registro de decisiones

| Fecha | Decisión | Alternativas consideradas | Justificación | Entrega |
|---|---|---|---|---|
| 16-11-2026 | Segmentación descriptiva mediante reglas | Modelo predictivo o clustering | Permite analizar usuarios sin incorporar complejidad innecesaria. | E1 |
| 16-11-2026 | Integrar wearable y Food.com | Analizar fuentes por separado | Permite construir indicadores de actividad y preparación de recetas por usuario. | E1 |
| 16-11-2026 | Actualización diaria de indicadores | Procesamiento en tiempo real | El dashboard no requiere respuestas inmediatas a cada evento. | E1 |
| 16-11-2026 | Proponer almacenamiento analítico columnar | Almacenamiento únicamente por filas | Facilita agrupaciones y consultas históricas. | E1 |
| 03-12-2026  | Utilizar DuckDB para el procesamiento | Spark o SQLite | El volumen actual permite realizar el procesamiento local sin infraestructura distribuida. | E2 |
| 03-12-2026 | Implementar capas Bronze, Silver y Gold | Procesamiento en una sola capa | Permite separar los datos originales, los datos limpios y las tablas analíticas. | E2 |
| 03-12-2026 | Normalizar las mediciones de ambos dispositivos | Procesar cada modelo por separado | Permite trabajar con una estructura común independiente del modelo de reloj. | E2 |
| 03-12-2026 | Eliminar mediciones duplicadas y comidas sin referencia a recetas | Mantener todos los registros | Se eliminaron 345.599 mediciones duplicadas y 48 comidas sin referencia válida. | E2 |
| 03-12-2026 | Convertir fechas UTC a fechas locales | Trabajar únicamente con UTC | Permite agrupar correctamente la actividad diaria de cada usuario. | E2 |
| 03-12-2026 | Agrupar mediciones y comidas antes del join | Relacionar directamente los registros originales | Evita la multiplicación de registros y errores en las agregaciones. | E2 |
| 03-12-2026 | Utilizar Parquet con compresión ZSTD y particionamiento mensual | CSV o almacenamiento sin particiones | Facilita las consultas por periodo y reduce el almacenamiento. | E2 |
| 03-12-2026 | Utilizar la mediana como umbral de segmentación | Umbrales fijos o clustering | Permite definir los segmentos según la distribución observada de los usuarios. | E2 |
| 03-12-2026 | Exigir al menos 15 días con mediciones | Clasificar a todos los usuarios | Evita clasificar como poco activos a usuarios con información insuficiente. | E2 |
| 03-12-2026 | Comparar CSV y Parquet experimentalmente | Comparación únicamente teórica | Se obtuvo una reducción del almacenamiento del 95,38 % y un menor tiempo de consulta con Parquet. | E2 |
| 03-12-2026 | Mantener DuckDB y considerar Spark para escenarios futuros | Implementar Spark desde esta entrega | Las proyecciones muestran que el procesamiento distribuido sería conveniente ante un crecimiento considerable de los datos. | E2 |

Las decisiones podrán revisarse en E3 según los resultados de implementación.
