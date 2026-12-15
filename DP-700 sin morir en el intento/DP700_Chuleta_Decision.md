# ⚡ CHULETA DE DECISIÓN — DP-700
## Microsoft Certified: Fabric Data Engineer Associate

> **Para qué sirve este fichero:** referencia rápida de *última hora* — solo **árboles de decisión ("cuándo uso X")** y **trampas de examen**. 
> El temario completo, el plan de estudio, el banco de preguntas, el seguimiento y las instrucciones de sesión están en **`DP700_Asistente_Estudio_Master.md`** (no se duplican aquí). 
> Las flashcards detalladas están en **`DP700_Flashcards.md`**.

---

## 🔑 CONCEPTOS CLAVE QUE EL EXAMEN SUELE PREGUNTAR

### Control de versiones
- ¿Qué ítems de Fabric soportan Git? → La mayoría de ítems del workspace: Notebooks, Dataflows, Reports, Semantic Models, Lakehouse, **Data Pipelines**, Eventhouse/KQL Database, Mirrored databases, Paginated reports… Algunos siguen en **preview** (p. ej. Warehouse, Spark Job Definition, Spark Environment). ⚠️ La idea antigua de que "los pipelines no se sincronizan con Git" está **desfasada**: Data Pipelines ya soporta Git. Lista exacta y siempre actualizada → doc oficial "Supported items"
- Git integration ≠ Deployment Pipelines: Git es para versioning de código; Deployment Pipelines es para promoción entre entornos
- Solo un workspace puede estar conectado a un branch de Git a la vez
- Solo el **workspace admin** puede conectar el workspace al repositorio Git (una vez conectado, cualquiera con permiso puede trabajar en él)

### Real-Time Intelligence
- **Eventhouse** = contenedor lógico de KQL databases en Fabric
- **Eventstream** = captura, transforma y enruta datos en streaming
- **Native tables** en RTI: máximo rendimiento, almacenamiento interno
- **Mirrored tables**: reflejan datos de otras fuentes
- **Accelerated shortcuts**: queries aceleradas con caching hot en memory
- KQL policy de retención: controla cuánto tiempo se guardan los datos
- Para windowing en KQL: usar `bin()` para tumbling windows

### Administración de Fabric
- Roles workspace: **Admin > Member > Contributor > Viewer**
  - Admin: puede cambiar configuración, añadir/eliminar miembros
  - Member: puede publicar/compartir contenido y **añadir usuarios** (roles ≤ Member, no Admins)
  - Contributor: puede crear/editar contenido
  - Viewer: solo lectura
- **Capacity Admin ≠ Workspace Admin**: capacidades distintas
- **Domain**: agrupación lógica de workspaces. Un workspace solo puede pertenecer a un dominio
- OneLake security: **roles RBAC por ítem** (ámbito All data / Selected data) que pueden incluir **RLS y CLS**, con enforcement consistente en todos los motores de Fabric (Spark, SQL endpoint, Power BI Direct Lake)

#### Capacity y CUs (rematado 02/06/2026)
- **CU (Capacity Unit)**: unidad de medida del cómputo. Todo (Spark, queries, pipelines, refresh) consume CUs de una capacidad compartida.
- **SKUs F**: F2, F4, F8, F16, F32, F64, F128 … F2048. Las antiguas **P de Power BI Premium** mapean a F (**P1 ≈ F64**).
- **Smoothing**: Fabric suaviza el consumo a lo largo del tiempo en vez de penalizar el pico puntual.
- **Bursting**: permite usar temporalmente más cómputo del contratado para acelerar trabajos.
- **Throttling**: si abusas de capacidad futura, Fabric aplica limitaciones progresivas en este orden → **retardo en interactivas → rechazo de interactivas → rechazo de background**. (Los umbrales exactos en minutos no los memorices; lo que cae es la secuencia.)
- **Pause / Resume**: las F SKUs se pueden pausar para no facturar cómputo (ahorro de coste).
- **F64+**: umbral que desbloquea consumo de Power BI sin licencia Pro, Copilot, etc.
- **Capacity Admin ≠ Workspace Admin**: roles distintos. El consumo de CUs se monitoriza en la **Microsoft Fabric Capacity Metrics App**.

#### Workspace logging / Workspace monitoring (rematado 02/06/2026)
- Recopila **logs y métricas operacionales** de los ítems de un workspace para diagnosticar rendimiento y errores.
- Se activa a nivel de **workspace** (*Workspace settings → Monitoring*) y lo hace el **admin del workspace**.
- Al activarlo, Fabric crea automáticamente una **base de datos de monitorización (KQL)** en el workspace; los logs se consultan con **KQL**.
- No confundir: **Monitoring Hub** = ejecuciones (pipelines/notebooks/dataflows); **Capacity Metrics App** = consumo de CUs; **Workspace monitoring** = logs detallados por workspace en KQL.
- ⚠️ Función que ha estado en preview; su alcance exacto (qué ítems generan logs) se amplía con el tiempo → consultar doc oficial para detalle.

### Elección de herramientas (preguntas frecuentes tipo "cuándo usar X")
| Escenario | Herramienta recomendada |
|-----------|------------------------|
| Transformación sin código, usuarios de negocio | Dataflow Gen2 |
| Transformación compleja con lógica Python | Notebook (PySpark) |
| Orquestación de múltiples actividades | Pipeline |
| Análisis de streaming con baja latencia | KQL / Eventstream |
| Streaming con lógica compleja en Python | Spark Structured Streaming |
| Carga incremental en Lakehouse | Notebook + Delta / Dataflow Gen2 |
| Transformación SQL en Warehouse | T-SQL directo o Pipeline con SP |
| **Carga masiva batch desde Blob/ADLS → Warehouse** | **COPY (COPY INTO) + SAS**, con wildcards si son varios archivos (lo más eficiente; > INSERT y > pipeline) |
| **Almacén que admite PySpark Y SQL + formatos diversos** | **Lakehouse** (Spark + SQL endpoint). ADLS Gen2 = solo storage (sin cómputo) → descartar |
| **Streaming a lakehouse/KQL, sin código** | **Eventstream** (fuente → event processor → destino) |
| **Streaming con transformación + ACID/Delta, code-first** | **Spark Structured Streaming** (con checkpoint y sink Delta) |
| **Jobs Spark lentos / recursos** | **Custom pool + autoscale + dynamic executor allocation**; nodos memory-optimized si data-intensive |

> 🚫 **Regla nativo-vs-externo (la que más fallé en el oficial):** si el escenario dice *"usando Microsoft Fabric"* y aparece **Azure Stream Analytics, Azure Synapse o ADF**, **descártalos** y elige la pieza nativa. ASA procesa streaming, pero es externo → no es la respuesta en clave Fabric.
>
> 🚫 **Lectura ≠ ingesta:** particionado, V-Order, Z-Order y tipos de dato optimizan la **consulta**, no la **carga**. Si la pregunta es *cómo cargar* → COPY (o batches de INSERT si te obligan), nunca "particionar antes de cargar".

### Lakehouse vs Warehouse vs KQL Database
| | Lakehouse | Warehouse | KQL Database |
|---|---|---|---|
| Formato | Delta Parquet | Parquet (propio) | Columnar propio |
| Lenguaje | SQL + Spark | T-SQL | KQL |
| Mejor para | ETL, Data Science | BI, reporting SQL | Streaming, series temporales |
| Actualización | INSERT/UPDATE | INSERT/UPDATE/DELETE completo | Principalmente append |

## ⚠️ DIFERENCIAS CLAVE EXAMEN (trampas habituales)

| Concepto trampa | La confusión | La respuesta correcta |
|-----------------|--------------|----------------------|
| Git vs Deployment Pipelines | ¿Son lo mismo? | NO. Git = versioning de código. DP = promoción entre entornos. Pueden usarse juntos. |
| Eventhouse vs KQL Database | ¿Son lo mismo? | El Eventhouse es el contenedor; la KQL Database es el objeto dentro de él. |
| Lakehouse vs Warehouse | ¿Cuándo uso cada uno? | Lakehouse para ETL/DS con Spark; Warehouse para T-SQL analítico y BI. |
| Dataflow Gen2 vs Notebook | ¿Cuándo usar cada uno? | DFG2 sin código / integración Power Query; Notebook para lógica Python compleja. |
| RLS en Lakehouse | ¿Dónde se configura? | En el SQL Analytics Endpoint, NO en las tablas Delta directamente. |
| Accelerated shortcuts | ¿Qué aportan? | Hot cache para queries rápidas en RTI; requieren configuración explícita. |
| Domain contributor | ¿Quién puede serlo? | Un Workspace admin a quien un Fabric admin o Domain admin ha autorizado. Para asignar un workspace debe ser Workspace admin de ese workspace concreto. |
| Domain admin | ¿Puede eliminar o renombrar el dominio? | No. Solo el Fabric admin puede eliminar o renombrar dominios. El Domain admin solo edita descripción, contributors y settings delegados. |
| Default domain | ¿Sobreescribe asignación existente? | No. Solo actúa sobre workspaces sin dominio asignado. La asignación existente se preserva siempre. |
| ReadAll vs custom OneLake role | ¿Cuándo uso cada uno? | ReadAll activa DefaultReader = acceso a TODAS las tablas. Para acceso granular a una tabla/carpeta específica → custom OneLake security role con Read sobre esa carpeta. |
| Eventhouse + OneLake RLS | ¿Se aplica RLS en Eventhouse? | No. Eventhouse no soporta RLS/CLS filtering (estado: Planned). Si hay RLS activo, el acceso desde Eventhouse se bloquea. |
| RLS cross-engine | ¿Qué solución cubre Spark + SQL endpoint + Direct Lake? | OneLake security con RLS a nivel de ítem. RLS en SQL endpoint solo cubre ese motor. RLS en Semantic Model solo cubre Power BI. |
| KQL caching policy | ¿Qué define exactamente? | Define el período de **hot cache (SSD)**. Lo que queda fuera va a cold storage automáticamente. No al revés. |
| KQL ingestion según latencia | ¿Batch o streaming? | Si la latencia requerida es de segundos → streaming (activar explícitamente). Si es de minutos → batch (por defecto). |
| Materialized view vs stored function | ¿Qué almacena cada una? | Mat. view: almacena resultados precomputados, auto-actualizada. Stored function: no almacena nada, ejecuta la query cada vez. |
| OPTIMIZE desde SQL endpoint | ¿Puedo ejecutarlo desde SQL Analytics Endpoint? | No. Solo desde Spark: notebooks, Spark Job Definitions, Lakehouse Maintenance UI o activity en pipelines. |
| VACUUM retención < 7 días | ¿Falla con error? | No falla, pero rompe el time travel de Delta y puede causar errores en lectores/escritores concurrentes. 7d es el mínimo seguro. |
| V-Order en Spark | ¿V-Order acelera lecturas Spark? | No. Solo beneficia a Power BI Direct Lake (+40-60%) y SQL endpoint (+10%). En Spark añade 15-33% overhead de escritura sin beneficio de lectura. |
| V-Order vs Z-Order | ¿Para qué sirve cada uno? | V-Order: compresión VertiPaq para Power BI/SQL. Z-Order: data skipping para filtros selectivos por columna. Se pueden combinar. |
| Statistics en Warehouse | ¿Requieren UPDATE STATISTICS manual? | No. Fabric Warehouse crea y actualiza estadísticas automáticamente cuando el Query Optimizer las necesita. |
| Errores Eventstream | ¿Están en el Monitoring Hub? | No. Solo en el editor del Eventstream → Runtime logs / Data Insights por nodo. |
| Query Insights vs DMVs | ¿Cuál para queries históricas? | Query Insights (`queryinsights.long_running_queries`). DMVs (`sys.dm_exec_requests`) solo para queries activas en tiempo real. |
| Run Series vs Logs Spark | ¿Cuándo uso cada uno? | Run Series: regresión histórica + correlación con volumen. Logs: fallo puntual en una ejecución concreta. |
| Logs Spark: contextual vs externo | ¿Logs de una celda vs logs centralizados entre workspaces? | Contextual (a nivel de celda, tareas/executors): dentro del notebook. **Entre workspaces a destino externo** → **Fabric Apache Spark Diagnostic Emitter** (en el environment) → envía logs/métricas a **Log Analytics / Azure Storage / Event Hubs**. Aquí estos servicios Azure NO son distractores. |
| Spark Advisor Warning | ¿Ignoro si el job completó? | No. Un Warning de skew o caché suele convertirse en fallo cuando crezca el volumen. |
| Git e ítems soportados | ¿Los Data Pipelines se sincronizan con Git? | SÍ (estado 2026). El "no se sincronizan" es material desfasado. Verificar lista oficial "Supported items". |
| Shortcuts y ADLS Gen2 | Error de acceso en shortcut a ADLS Gen2, ¿no lo soporta? | Sí lo soporta. Error = credenciales/permisos del origen insuficientes o caducados, no falta de soporte. |
| Watermark vs CDC | ¿Filtrar por columna de fecha > último valor es CDC? | No. Es el patrón **watermark**. CDC es log-based y captura también deletes. Watermark si hay columna de fecha fiable; CDC si necesitas deletes o no la hay. |
| Orquestación de incremental | ¿T-SQL solo orquesta una carga incremental? | No. Orquestación canónica = **Data Pipeline**: Lookup watermark → Copy a staging → SP con MERGE. T-SQL (MERGE) es solo el paso de consolidación. |
| Full vs incremental | ¿Mucho volumen + refresh nocturno → full? | No. Full = truncate+reload (caro). Updates regulares con volumen → **incremental** (solo delta), tras un full load inicial. |
| SCD 1 vs 2 vs 3 | ¿Cuál preserva histórico completo? | **Type 2** (nuevo registro por cambio). Type 1 sobrescribe (sin histórico). Type 3 solo guarda el valor anterior en una columna. |
| Staging en Dataflow Gen2 | ¿Opcional al cargar Warehouse? | No. **Obligatorio** al cargar Warehouse con Dataflow Gen2. Si usas incremental refresh, desactiva VACUUM. |
| Orden de carga dimensional | ¿Cargo hechos o dimensiones primero? | **Dimensiones primero**, luego hechos. La fact trae business keys → lookup del surrogate key (en SCD2, la versión vigente en la fecha del hecho). |
| Warehouse vs SQL endpoint Lakehouse | ¿Ambos escriben tablas en T-SQL? | No. Warehouse **lee Y escribe** Delta (transacciones T-SQL). SQL analytics endpoint del Lakehouse = **solo lectura** (consultar/servir). |
| Choose store: árbol oficial | ¿Cómo decido Lakehouse vs Warehouse? | Spark → Lakehouse; T-SQL → Warehouse; ¿multi-table transactions? Sí → Warehouse; estructurado solo → Warehouse; no estructurado o "no lo sé" → Lakehouse. |
| Shortcut: orígenes y error | ¿Un shortcut a Azure SQL DB? ¿Por qué falla? | Shortcut apunta a **almacenamiento de archivos** (ADLS Gen2, S3, GCP, Dataverse), NO a BD relacional → para Azure SQL DB usa **mirroring**. Error de acceso = credenciales/permisos del origen, no falta de soporte. |
| Shortcut vs Mirroring | ¿Cuál replica a Delta? | **Mirroring** replica continua → tablas Delta en OneLake (+ SQL endpoint). **Shortcut** virtualiza (apunta al dato, no da tabla Delta por defecto). |
| Tipos de mirroring | ¿Cuáles hay y cuál no mueve dato? | **Database** (replica DBs/tablas: Azure SQL DB/MI, Snowflake, Cosmos DB), **Metadata** (solo metadatos, usa shortcuts, NO mueve dato — Databricks Unity Catalog), **Open** (Delta abierto vía APIs). |
| Choose tool de ingesta | ¿Copy activity, Dataflow, Spark o Eventstream? | Copy activity = mover volumen sin código (no transforma); Dataflow Gen2 = transformar sin código (M); Spark/Notebook = lógica compleja/ML; Eventstream = eventos. Pipeline = orquestar. |
| Late-arriving data | Llega un hecho sin su dimensión, ¿qué hago? | Patrón **inferred member**: placeholder en la **dimensión** con surrogate; la fact lo referencia; actualizar al llegar atributos reales. |
| Pipeline vs Notebook/Dataflow | ¿El Pipeline transforma datos? | No. **Orquesta** (encadena, dependencias, control flow, errores, triggers). Transforman Dataflow Gen2 (no-code, M), Notebook (PySpark), Copy o SP. |
| Schedule vs Event trigger | "Procesar en cuanto llega un fichero", ¿schedule? | No. Schedule = por tiempo (ojo time zone). Fichero impredecible → **event-based trigger** (Activator/Reflex), sin polling. |
| Tipos de event trigger | ¿Qué eventos pueden disparar un pipeline? | **File events, job events, workspace events.** Storage event → rellena trigger parameters (nombre y ruta del fichero). |
| Parameter vs Variable | ¿Cuál muta durante el run? | **Variable** (Set/Append variable). El **parameter** entra al arrancar y es **inmutable** en el run. |
| System variable vs activity output | ¿Origen de cada valor? | System variable la pone el **motor** (`@pipeline().RunId`, solo lectura); activity output lo produce un **paso previo** (`@activity('x').output…`). |
| TriggerTime vs utcnow() | ¿Hora del trigger = hora programada? | `@pipeline().TriggerTime` = hora a la que **disparó realmente** (UTC ISO 8601); `utcnow()` = hora de evaluación de la expresión. |
| Lookup output: firstRow vs value | ¿Cómo leo el watermark de un Lookup? | **firstRow** = fila única (objeto) → `@activity('Lookup').output.firstRow.Col`. **value** = varias filas (array). El subcampo depende de la actividad. |
| TriggeredBy con `?` | ¿Por qué `@pipeline()?.TriggeredByPipelineName`? | El `?` = null-safe. Solo tiene valor cuando lo invoca una actividad **ExecutePipeline** (padre→hijo); en otro caso evalúa a Null. |
| Database projects en learning paths | ¿Está cubierto en los módulos oficiales de Learn? | No. "Implement database projects" está en el study guide (skills measured, abril 2026) pero no en los learning paths/módulos recomendados. Tema de examen sin módulo detrás → usar la doc de producto de source control. |
| update de SQL database | ¿El Update recarga toda la BD? | No. Update = **build (genera `.dacpac`) + SqlPackage publish diferencial**. Solo los cambios necesarios. Si hay sintaxis inválida o feature no soportada, falla → revertir en source control. |
| `.sharedQueries` vs database-level settings | ¿Qué guarda cada uno? | `.sharedQueries` / Shared Queries = scripts pre/post-deployment **versionados pero excluidos del build**. Collation y compatibility level (database-level settings) **no entran** en source control; se aplican con T-SQL tras el deploy. |
| Branch out vs Update | ¿Qué hace cada operación? | **Branch out** = workspace nuevo con la BD recreada desde source control. **Update** = aplica los cambios del repo a la BD del workspace **actual**. |
| PR completado vs BD principal | ¿Al completar el PR cambia la BD principal? | No. El PR actualiza el repo; la BD del workspace principal no cambia hasta pulsar **Update** en su panel de source control. |
| Project file SQL | ¿Se edita a mano? | No. Lo genera/actualiza Fabric automáticamente (formato SDK-style); las ediciones manuales se sobrescriben en el siguiente commit. |
| Source control SQL database vs Warehouse | ¿Ambos GA? | SQL database in Fabric = GA. Warehouse = Preview. Ambos usan SQL projects por debajo. |
| Datos estáticos versionados | ¿Cómo versiono una tabla de lookup fija? | `MERGE` en una query → moverla a Shared Queries → marcarla como **post-deployment script**. Se ejecuta en cada update y en cada deployment pipeline. |
| CLS vs DDM (verbo del enunciado) | "Restringir acceso a la columna" vs "ocultar el valor" | **Restringir acceso** → **Column-Level Security**: rol + GRANT SELECT al autorizado + DENY al resto. **Ocultar valor** (sigue consultando) → **DDM** + GRANT UNMASK + probar con usuario sin privilegios. Vista ≠ CLS; revocar SELECT global = demasiado amplio. |
| RLS en Warehouse: cómo se monta | ¿Qué dos piezas implementan RLS? | **Función de predicado de filtro** (evalúa `USER_NAME()` y devuelve filas permitidas) + **security policy** que aplica esa función a la tabla. (CLS no filtra filas; una vista no es seguridad.) |
| Asignar workspace a fase ≠ desplegar | ¿Asignar copia artefactos o deja la fase vacía? | **No cambia nada.** Asignar solo vincula; los artefactos se mueven solo al ejecutar **Deploy**. |
| ForEach "type String, must be array" | El parámetro llega como String y el ForEach no puede iterar | **Depende del contenido del String** (discriminador clave): si es un **String que contiene JSON** (`'["a","b"]'`) → en la **expresión de Items del ForEach** usar **`@json(pipeline().parameters.X)`** para *parsear* a array. Si es un **escalar suelto** que quieres pasar como array de 1 elemento → **`@createArray(valor)`**. ⚠️ `createArray()` **no parsea**: envuelve el String entero como **un único elemento**, así que NO arregla el caso JSON. Nunca `@string()` (va al revés), ni cambiar el tipo a String, ni run id. |
| Spark pool / recursos | Jobs lentos o pool inicial corto | **Custom pool + autoscale + dynamic executor allocation**, nodos memory-optimized. Nunca memoria/nodos fijos ni "subir particiones". |
| Lookup → ForEach: ¿qué activity en *Items*? | "Itero el output del Lookup en un ForEach" | En **Items** referencias el **Lookup**, no el ForEach: `@activity('LookupX').output.value`. Error típico: apuntar al propio ForEach. |
| CLS: ¿con qué sentencia se implementa? | "Oculto la columna con `ALTER TABLE … ALTER COLUMN`" | **No.** CLS se implementa con permisos a nivel de columna: `DENY SELECT ON Tabla(Columna) TO Rol` o `GRANT SELECT ON Tabla(ColsPermitidas)`. `ALTER TABLE ALTER COLUMN` **no** es CLS. |
| Pairing: ¿lo crea la comparación previa al deploy? | "Comparo stages y eso empareja los ítems" | **No.** El pairing se crea al **asignar** un workspace a una stage o en el **primer deploy** de contenido nuevo no emparejado. La **comparación usa** el pairing existente, no lo crea. |


---

*Chuleta de Decisión DP-700 para Raúl — Versión 3.2 (act. 17/06/2026: CORRECCIÓN de la trampa ForEach "type String" — el discriminador es el contenido: `@json()` parsea un String-JSON a array; `createArray()` solo envuelve un escalar como array de 1 elemento y NO arregla el caso JSON. Detectado en simulacro oficial 80% P45.)*
*Versión 3.1 (16/06/2026: +3 trampas de matiz fino del repaso de cierre — Lookup→ForEach referencia el Lookup no el ForEach en *Items*; CLS con GRANT/DENY no con ALTER TABLE ALTER COLUMN; el pairing lo crea assign/primer deploy, la comparación solo lo usa)*

*Hist.: v3.0 (reestructuración 14/06/2026: convertida en chuleta ligera — eliminadas las secciones duplicadas con el Master (SYSTEM PROMPT, temario, plan de estudio, banco de preguntas, recursos, seguimiento, registro de sesiones, cómo iniciar sesión); conservados solo CONCEPTOS CLAVE con las tablas de decisión y la tabla de trampas. Contenido íntegro de áreas y progreso → DP700_Asistente_Estudio_Master.md)*

*Hist.: v2.0 (14/06/2026, simulacro oficial 74% — ampliada elección de herramientas + 2 reglas + 6 trampas) · v1.9 (12/06/2026, Database Projects) · basado en el Study Guide oficial de Microsoft Learn (enero 2026)*
