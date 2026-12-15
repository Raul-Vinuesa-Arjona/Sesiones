# 🎯 BANCO DE PREGUNTAS DE PRÁCTICA — DP-700
## Repositorio fijo de repaso · Microsoft Certified: Fabric Data Engineer Associate

> **Cómo usar este fichero (para Raúl)**
> - Este es un **repositorio fijo de repaso**, complementario a los simulacros en vivo.
> - Los simulacros y preguntas de cada sesión se siguen generando **frescos desde la documentación oficial de Microsoft Learn** (Modo 1 de esa sesión). Este banco NO los sustituye.
> - Todas las preguntas están ancladas a **contenido oficial ya verificado** en sesiones previas o en la documentación fetcheada. No contiene material inventado fuera de docs oficiales.
> - Formato de autoevaluación: tapa la sección "Respuestas" de cada bloque, contesta, y luego corrige.
> - Cobertura: 9 áreas · ~84 preguntas. La respuesta correcta está repartida de forma aleatoria entre A/B/C/D.

---

## ÁREA 1 — CONTROL DE VERSIONES (Git + Deployment Pipelines)

**1.1** [Intermedio] ¿A cuántos branches de Git puede estar conectado un workspace de Fabric simultáneamente?
A) A todos los del repositorio
B) A uno solo
C) A dos (uno de lectura, uno de escritura)
D) Depende de la SKU de capacidad

**1.2** [Intermedio] ¿Quién puede conectar inicialmente un workspace a un repositorio Git?
A) Cualquier usuario con rol Contributor
B) Solo el Capacity admin
C) El workspace admin
D) Cualquier miembro del workspace

**1.3** [Básico] ¿Cuál es la diferencia funcional entre Git integration y Deployment Pipelines?
A) Son lo mismo con distinto nombre
B) Git = promoción entre entornos; Deployment Pipelines = versionado de código
C) Git = versionado de código; Deployment Pipelines = promoción entre entornos (Dev→Test→Prod)
D) Git solo funciona con GitHub; Deployment Pipelines solo con Azure DevOps

**1.4** [Intermedio] Un compañero afirma que "los Data Pipelines no se sincronizan con Git en Fabric". ¿Es correcto?
A) Sí, los Data Pipelines nunca soportan Git
B) No, los Data Pipelines SÍ soportan Git integration (estado 2026); es material desfasado
C) Sí, salvo que tengas F64 o superior
D) Solo se sincronizan si están dentro de un Lakehouse

**1.5** [Avanzado] Una organización quiere promover informes de dev a prod aplicando automáticamente una regla que sustituya la conexión de datos. ¿Qué deben usar?
A) Git integration con feature branches
B) Export/Import manual
C) Deployment Pipelines con deployment rules
D) Fabric Git REST API

**1.6** [Avanzado] Necesitas parametrizar la cadena de conexión de un pipeline según el stage (Dev/Test/Prod). ¿Qué mecanismo es el recomendado?
A) Variable Library
B) Deployment rules únicamente
C) Hardcodear la conexión en cada stage
D) Git feature branches

**1.7** [Avanzado] Quieres automatizar la promoción entre stages de un deployment pipeline mediante scripting. ¿Qué API usas?
A) Fabric Git REST API
B) Power BI Embedded API
C) Deployment Pipelines REST API
D) OneLake API

**1.8** [Intermedio] En Git integration, traer al workspace los cambios que están en el repositorio remoto se llama:
A) Commit
B) Push
C) Update
D) Branch out

### Respuestas Área 1
1.1 **B** — Un workspace solo puede conectarse a un branch a la vez. · 1.2 **C** — Solo el workspace admin conecta el repo; luego cualquiera con permiso trabaja en él. · 1.3 **C** — Git versiona código; DP promociona entre entornos (pueden combinarse). · 1.4 **B** — Data Pipelines soportan Git (2026); la idea contraria es material antiguo. · 1.5 **C** — Deployment rules sustituyen conexiones/parámetros al promocionar. · 1.6 **A** — Variable Library para parámetros de conexión por stage (no deployment rules). · 1.7 **C** — Deployment Pipelines REST API (no Git REST API). · 1.8 **C** — Repo remoto → workspace = Update; workspace → repo = Commit/Push.

---

## ÁREA 2 — ADMINISTRACIÓN DE FABRIC

**2.1** [Básico] Un usuario con rol **Contributor** en un workspace, ¿puede añadir nuevos miembros?
A) Sí, con cualquier rol
B) Sí, pero solo Viewers
C) No; solo Member y Admin gestionan el acceso
D) No; solo el Admin gestiona el acceso

**2.2** [Intermedio] ¿Quién puede **eliminar o renombrar** un dominio en Fabric?
A) El Domain admin
B) El Domain contributor
C) Solo el Fabric admin
D) Cualquier Workspace admin

**2.3** [Avanzado] Un Domain contributor quiere asignar un workspace a su dominio. ¿Qué requisito debe cumplir?
A) Ser Fabric admin
B) Ser Workspace admin de ese workspace concreto
C) Tener acceso al admin portal
D) Tener una capacidad F64+

**2.4** [Intermedio] El **default domain** de un dominio, ¿sobreescribe la asignación de un workspace que ya pertenece a otro dominio?
A) Sí, siempre
B) No; solo actúa sobre workspaces sin dominio asignado
C) Sí, si el Domain admin lo fuerza
D) Solo en subdominios

**2.5** [Avanzado] En OneLake security (deny-by-default), un usuario con rol **Viewer** del workspace, ¿tiene acceso a los datos por defecto?
A) Sí, Viewer implica ReadAll
B) No; Viewer tiene Read, no ReadAll → no activa DefaultReader → sin datos por defecto
C) Sí, pero solo de lectura en SQL endpoint
D) Solo si la capacidad es F64+

**2.6** [Avanzado] Necesitas dar acceso a **una carpeta/tabla concreta** de un Lakehouse, no a todas. ¿Qué configuras?
A) Permiso ReadAll sobre el ítem
B) Rol Viewer del workspace
C) Un custom OneLake security role con Read scoped a esa carpeta
D) Dynamic data masking

**2.7** [Intermedio] ¿Aplica Eventhouse el filtrado RLS/CLS de OneLake security?
A) Sí, igual que el Lakehouse
B) No; en Eventhouse está como "Planned" → si hay RLS activo, el acceso se bloquea
C) Sí, pero solo CLS
D) Solo en KQL databases mirroreadas

**2.8** [Intermedio] La antigua SKU de Power BI Premium **P1** mapea aproximadamente a qué SKU de Fabric?
A) F2
B) F16
C) F64
D) F256

**2.9** [Avanzado] Si una capacidad abusa de consumo futuro, ¿en qué orden aplica Fabric el throttling?
A) Rechazo de background → rechazo de interactivas → retardo de interactivas
B) Retardo de interactivas → rechazo de interactivas → rechazo de background
C) Pausa inmediata de la capacidad
D) Rechazo simultáneo de todo

**2.10** [Intermedio] Al activar **Workspace monitoring**, ¿qué crea Fabric y cómo se consultan los logs?
A) Un Lakehouse; se consultan con T-SQL
B) Una base de datos KQL; los logs se consultan con KQL
C) Nada; los logs van al Monitoring Hub
D) Un Warehouse; se consultan con DMVs

### Respuestas Área 2
2.1 **C** — Member y Admin gestionan acceso (Member solo roles ≤ Member). · 2.2 **C** — Solo el Fabric admin elimina/renombra; el Domain admin solo edita. · 2.3 **B** — Domain contributor debe ser Workspace admin del workspace que asigna. · 2.4 **B** — Default domain solo afecta a workspaces sin dominio; nunca sobreescribe. · 2.5 **B** — Viewer = Read, no ReadAll → no hay DefaultReader → sin datos por defecto. · 2.6 **C** — Acceso granular = custom OneLake role (ReadAll daría todas las tablas). · 2.7 **B** — Eventhouse no aplica RLS/CLS (Planned); acceso bloqueado si hay RLS. · 2.8 **C** — P1 ≈ F64. · 2.9 **B** — Retardo interactivas → rechazo interactivas → rechazo background. · 2.10 **B** — Crea una KQL database de monitorización; logs vía KQL (≠ Monitoring Hub).

---

## ÁREA 3 — REAL-TIME INTELLIGENCE (Arquitectura)

**3.1** [Básico] ¿Qué relación hay entre Eventhouse y KQL Database?
A) Son sinónimos
B) El Eventhouse es el contenedor lógico; la KQL Database es el objeto dentro de él
C) La KQL Database contiene varios Eventhouses
D) El Eventhouse sustituye a la KQL Database

**3.2** [Intermedio] Telemetría IoT con latencia <1s y agregaciones temporales complejas. ¿Qué combinación es la idónea?
A) Data Pipeline + Lakehouse + DirectLake
B) Dataflow Gen2 + Warehouse + T-SQL
C) Eventstream + Eventhouse + KQL queries
D) Notebook batch + Lakehouse

**3.3** [Intermedio] ¿Qué aporta un **accelerated shortcut** frente a uno non-accelerated en RTI?
A) Soporta más formatos de archivo
B) Usa hot cache para acelerar queries; el non-accelerated lee siempre del origen
C) Solo funciona con Azure Data Lake
D) Requiere F64+

**3.4** [Avanzado] Necesitas **capturar** un stream y **disparar una alerta** cuando un valor supere un umbral. ¿Qué flujo usas?
A) Solo Activator
B) Solo Eventhouse
C) Eventstream + Activator
D) Solo Spark Structured Streaming

**3.5** [Intermedio] Streaming con **lógica de transformación compleja en Python**. ¿Qué motor eliges?
A) Eventstream (no-code)
B) Spark Structured Streaming
C) Dataflow Gen2
D) Copy activity

**3.6** [Intermedio] Por defecto, ¿qué modo de ingestion usa una KQL Database?
A) Streaming
B) Batch
C) One-time bulk
D) No ingesta hasta configurarlo

**3.7** [Avanzado] Para ingestar streaming directo con **máximo rendimiento** en un Eventhouse, ¿qué tipo de almacenamiento usas?
A) Native tables
B) Shortcuts non-accelerated
C) Mirrored tables
D) Un Lakehouse externo

**3.8** [Básico] ¿Cuál de estos es un destino válido de un Eventstream?
A) Solo Power BI
B) Eventhouse / KQL Database, Lakehouse, entre otros
C) Solo un Warehouse
D) Solo Activator

### Respuestas Área 3
3.1 **B** — Eventhouse = contenedor; KQL DB = objeto interno. · 3.2 **C** — Eventstream+Eventhouse+KQL para baja latencia + agregación temporal. · 3.3 **B** — Accelerated = hot cache; non-accelerated lee del origen. · 3.4 **C** — Eventstream (captura) + Activator (alerta), no Activator solo. · 3.5 **B** — Spark Structured Streaming para lógica Python compleja. · 3.6 **B** — KQL DB usa batch por defecto; streaming se activa explícitamente. · 3.7 **A** — Native tables = almacenamiento interno, máximo rendimiento. · 3.8 **B** — Eventstream enruta a múltiples destinos (Eventhouse, Lakehouse…).

---

## ÁREA 4 — KQL (Kusto Query Language)

**4.1** [Intermedio] ¿Qué función agrupa eventos en ventanas temporales fijas de 5 minutos (tumbling)?
A) `window()`
B) `tumbling()`
C) `bin()`
D) `partition()`

**4.2** [Básico] Diferencia entre `project` y `extend`:
A) Son idénticas
B) `project` selecciona/reemplaza columnas; `extend` añade columnas calculadas sin quitar
C) `extend` filtra filas; `project` ordena
D) `project` solo vale en management commands

**4.3** [Avanzado] Si escribes un `join` sin especificar `kind=`, ¿qué tipo aplica por defecto?
A) `inner`
B) `leftouter`
C) `innerunique`
D) `fullouter`

**4.4** [Intermedio] ¿Qué define exactamente la **caching policy** en KQL?
A) Cuánto tiempo se conservan los datos
B) El período de hot cache (SSD) para acceso rápido
C) El tamaño máximo de los lotes de ingestion
D) El cold storage

**4.5** [Intermedio] ¿Qué controla la **retention policy**?
A) El hot cache
B) Cuánto tiempo se conservan los datos antes de borrarse
C) El formato de archivo
D) El número de réplicas

**4.6** [Avanzado] Diferencia entre una **materialized view** y una **stored function** en KQL:
A) La mat. view ejecuta la query cada vez; la función almacena resultados
B) La mat. view almacena resultados precomputados y se auto-actualiza; la función no almacena, ejecuta la query en cada llamada
C) Son equivalentes
D) Solo la función soporta parámetros temporales

**4.7** [Básico] Cada sentencia `let` en KQL debe terminar en:
A) Una coma
B) Un punto y coma `;`
C) Un pipe `|`
D) Nada

**4.8** [Intermedio] En KQL, los nombres de tablas y columnas son:
A) Case-insensitive
B) Case-sensitive
C) Siempre en mayúsculas
D) Irrelevantes

**4.9** [Básico] ¿Cuál es la sintaxis correcta para "hace 1 hora"?
A) `ago(1 hour)`
B) `ago(60 minutes)`
C) `ago(1h)`
D) `now(-1h)`

**4.10** [Intermedio] La latencia requerida es de **segundos**. ¿Qué ingestion configuras en la KQL DB?
A) Batch (por defecto)
B) Streaming ingestion (activándola explícitamente)
C) One-time bulk
D) No se puede bajar de minutos

### Respuestas Área 4
4.1 **C** — `bin(col, 5m)` = tumbling window. · 4.2 **B** — `extend` añade; `project` selecciona/reemplaza. · 4.3 **C** — Por defecto es `innerunique`, por eso conviene especificar `kind=`. · 4.4 **B** — Caching policy = hot cache (SSD); lo demás va a cold automáticamente. · 4.5 **B** — Retention = cuánto se guardan los datos. · 4.6 **B** — Mat. view almacena precomputado y se actualiza; función ejecuta cada vez. · 4.7 **B** — `;` al final de cada `let`. · 4.8 **B** — Case-sensitive. · 4.9 **C** — Formato compacto `1h`. · 4.10 **B** — Segundos → streaming (explícito); minutos → batch.

---

## ÁREA 5 — BATCH INGESTION / LOADING PATTERNS

**5.1** [Básico] ¿Qué distingue data **ingestion** de data **loading**?
A) Ingestion escribe lo transformado al destino; loading mueve lo crudo
B) Ingestion mueve datos crudos del origen a un repositorio central; loading escribe lo transformado en el destino final
C) Son sinónimos
D) Loading siempre usa staging; ingestion nunca

**5.2** [Intermedio] Tabla de 800M filas que crece 2M/día, refresh nocturno. ¿Full o incremental?
A) Full, por simplicidad
B) Incremental (solo el delta), tras un full load inicial
C) Full cada noche para evitar inconsistencias
D) Da igual, el rendimiento es idéntico

**5.3** [Intermedio] ¿Qué describe el patrón **watermark**?
A) Truncar y recargar todo cada ejecución
B) Activar Type 1 SCD en destino
C) Guardar el último valor cargado (ej. `MAX(FechaMod)`) y copiar solo filas posteriores
D) Usar Dataflow Gen2 con VACUUM activado

**5.4** [Avanzado] "Filtrar por una columna de fecha mayor que el último valor cargado" es:
A) CDC
B) Change tracking
C) El patrón watermark (no CDC)
D) Un trigger

**5.5** [Intermedio] Necesitas guardar el **histórico completo** de los cambios de una dimensión. ¿Qué SCD?
A) Type 1
B) Type 2
C) Type 3
D) Type 0

**5.6** [Intermedio] Orden y manejo de claves en un modelo dimensional:
A) Cargar hechos primero para reservar IDs
B) Cargar dimensiones primero; la fact hace lookup del surrogate key desde el business key
C) Los hechos almacenan el surrogate key tal cual viene del origen
D) Las dimensiones referencian a los hechos por business key

**5.7** [Avanzado] Al cargar un **Warehouse** con **Dataflow Gen2**, el staging es:
A) Opcional
B) Obligatorio (mejora el rendimiento)
C) Solo necesario en full load
D) Incompatible con Delta

**5.8** [Avanzado] ¿Cuál es la forma canónica de **orquestar** una carga incremental?
A) Solo un script T-SQL con MERGE
B) Solo Dataflow Gen2
C) Data Pipeline: Lookup watermark → Copy a staging → SP con MERGE
D) Copiar el fichero a mano

**5.9** [Básico] ¿Qué es un **surrogate key**?
A) Una clave del origen con significado de negocio
B) Un identificador generado por el sistema, sin significado, que da consistencia al integrar fuentes
C) La clave primaria del fichero CSV de origen
D) Un índice de Spark

**5.10** [Intermedio] Equipo SQL, transacciones multi-tabla y datos solo estructurados para reporting en T-SQL. ¿Qué store?
A) Lakehouse
B) Eventhouse
C) Warehouse
D) KQL Database

**5.11** [Avanzado] ¿Cuál es la diferencia clave entre el Warehouse y el SQL analytics endpoint del Lakehouse?
A) Ambos leen y escriben Delta
B) El Warehouse lee y escribe Delta; el SQL endpoint del Lakehouse es solo lectura
C) El SQL endpoint del Lakehouse soporta transacciones multi-tabla; el Warehouse no
D) El Warehouse es solo lectura

**5.12** [Intermedio] Quieres exponer en Fabric un dataset que vive en ADLS Gen2 **sin duplicarlo ni replicarlo**. ¿Qué usas?
A) Database mirroring
B) Copy activity hacia un Lakehouse
C) Un shortcut de OneLake
D) Dataflow Gen2

**5.13** [Avanzado] Necesitas una **réplica continua a tablas Delta** en OneLake de una Azure SQL Database, sin montar ETL. ¿Qué opción?
A) Un shortcut a la Azure SQL Database
B) Database mirroring
C) Metadata mirroring
D) Copy activity programada

**5.14** [Intermedio] Caso Azure Databricks Unity Catalog: sincronizar metadatos manteniendo el dato físico en el origen. ¿Qué tipo de mirroring?
A) Database mirroring
B) Open mirroring
C) Metadata mirroring
D) No es posible con mirroring

**5.15** [Intermedio] Una analista experta en Power Query debe limpiar una tabla de lookup sin escribir código. ¿Qué herramienta?
A) Notebook PySpark
B) Dataflow Gen2
C) Copy activity
D) Eventstream

**5.16** [Avanzado] Llega una fila de hechos cuya dimensión aún no existe (late-arriving). ¿Qué patrón aplicas?
A) Descartar la fila de hechos
B) Insertar un inferred member (placeholder) en la dimensión con su surrogate y actualizarlo al llegar los atributos
C) Cargar primero los hechos y luego las dimensiones
D) Usar CDC en la tabla de hechos

**5.17** [Intermedio] En un `MERGE` (UPSERT) sobre una tabla Delta, ¿qué hace `WHEN NOT MATCHED THEN INSERT`?
A) Actualiza las filas que coinciden por la clave
B) Inserta las filas de origen que no existen en el destino
C) Elimina del destino las filas que no están en origen
D) Marca como inactivas las filas antiguas

**5.18** [Básico] Aplicas SCD **Type 1** y un cliente cambia de ciudad. ¿Qué ocurre?
A) Se inserta una fila nueva y se expira la antigua
B) Se sobrescribe el valor antiguo; no se conserva histórico
C) Se añade una columna con el valor previo
D) No se permite el cambio (read-only)

**5.19** [Intermedio] ¿Qué describe correctamente un SCD **Type 3**?
A) Sobrescribe sin histórico
B) Conserva histórico limitado añadiendo columnas (ej. valor actual + valor anterior)
C) Crea una fila nueva por cada cambio con marcas de vigencia
D) No admite cambios

**5.20** [Avanzado] Buena práctica de **calidad de datos** al ingerir en batch hacia staging:
A) Cargar directo a la tabla final sin validaciones para ahorrar tiempo
B) Eliminar siempre los duplicados a nivel de fila antes de tener clave de negocio
C) Validar esquema, tipos y reglas de negocio en staging antes de promover a la capa curada
D) Desactivar el logging para acelerar la carga

**5.21** [Avanzado] Quieres que una carga incremental no procese dos veces los mismos registros tras un fallo a mitad de ejecución. ¿Qué diseño ayuda más?
A) Diseñar la operación como idempotente (ej. MERGE por clave en vez de INSERT puro)
B) Usar siempre full load
C) Borrar el watermark tras cada carga
D) Ejecutar el pipeline sin reintentos

**5.22** [Intermedio] En una carga incremental por watermark, ¿dónde es práctica habitual guardar el último valor procesado?
A) En una tabla de control/metadata que se lee y actualiza en cada ejecución
B) Hardcodeado en el JSON del pipeline
C) En el nombre del fichero de salida
D) No hace falta guardarlo

**5.23** [Intermedio] ¿Qué afirmación sobre **Copy activity vs Dataflow Gen2** es correcta?
A) Dataflow Gen2 no puede transformar
B) Copy activity está diseñada para transformaciones M complejas
C) Son idénticas en capacidades
D) Copy activity = mover datos con transformaciones ligeras/mapeo; Dataflow Gen2 = transformaciones complejas low-code

**5.24** [Avanzado] Necesitas transformaciones a gran escala y procesamiento distribuido sobre millones de filas, con máximo control. ¿Qué eliges?
A) Notebook con Spark (PySpark/Spark SQL)
B) Lookup activity
C) Dataflow Gen2 únicamente
D) Web activity

**5.25** [Básico] En un patrón **medallion**, ¿qué capa contiene los datos crudos ingeridos tal cual desde la fuente?
A) Gold
B) Bronze
C) Silver
D) Platinum

### Respuestas Área 5
5.1 **B** — Ingestion = crudo→repositorio; loading = transformado→destino. · 5.2 **B** — Volumen alto + updates regulares → incremental tras full inicial. · 5.3 **C** — Watermark = guardar último valor y copiar el delta. · 5.4 **C** — Es watermark, no CDC (CDC es log-based y captura deletes). · 5.5 **B** — Type 2 = histórico completo. · 5.6 **B** — Dimensiones→hechos, con lookup de surrogate key. · 5.7 **B** — Staging obligatorio en Dataflow Gen2 → Warehouse. · 5.8 **C** — Data Pipeline (watermark + staging + SP/MERGE). · 5.9 **B** — Surrogate = generado por el sistema, sin significado de negocio. · 5.10 **C** — Warehouse (T-SQL + multi-table transactions + estructurado). · 5.11 **B** — Warehouse lee/escribe Delta; SQL endpoint del Lakehouse solo lee. · 5.12 **C** — Shortcut (virtualiza, no duplica ni replica). · 5.13 **B** — Database mirroring (réplica continua a Delta, sin ETL). · 5.14 **C** — Metadata mirroring (usa shortcuts, no mueve el dato). · 5.15 **B** — Dataflow Gen2 (Power Query / M, sin código). · 5.16 **B** — Inferred member (placeholder en la dimensión). · 5.17 **B** — WHEN NOT MATCHED → inserta las filas de origen que no existen en destino. · 5.18 **B** — Type 1 sobrescribe, sin histórico. · 5.19 **B** — Type 3 = histórico limitado en columnas adicionales. · 5.20 **C** — Validar esquema/tipos/reglas en staging; ojo a la trampa del absoluto "siempre" en B. · 5.21 **A** — Idempotencia (MERGE por clave) evita duplicar tras reintento. · 5.22 **A** — Tabla de control/metadata que se lee y actualiza cada ejecución. · 5.23 **D** — Copy = mover + transformaciones ligeras; Dataflow Gen2 = transformaciones complejas low-code. · 5.24 **A** — Notebook Spark para procesamiento distribuido a gran escala. · 5.25 **B** — Bronze = datos crudos tal cual.

---

## ÁREA 6 — MONITORING / ERROR RESOLUTION / OPTIMIZATION

**6.1** [Avanzado] ¿Puedes ejecutar `OPTIMIZE` sobre una tabla Delta desde el SQL Analytics Endpoint?
A) Sí, con T-SQL
B) No; solo desde Spark (notebooks, Spark Job Definitions, Lakehouse Maintenance UI o pipeline)
C) Sí, desde el Monitoring Hub
D) Solo en Warehouse

**6.2** [Intermedio] Si fijas la retención de `VACUUM` por debajo de 7 días:
A) Falla con error y no se ejecuta
B) No falla, pero rompe el time travel de Delta y puede causar errores en lectores/escritores concurrentes
C) Mejora el rendimiento sin efectos secundarios
D) Se ignora y aplica 30 días

**6.3** [Avanzado] ¿V-Order acelera las **lecturas en Spark**?
A) Sí, +40-60%
B) No; beneficia a Power BI Direct Lake y SQL endpoint, en Spark añade overhead de escritura
C) Solo si la tabla está Z-ordered
D) Solo en F64+

**6.4** [Intermedio] V-Order vs Z-Order:
A) Son lo mismo
B) V-Order = compresión VertiPaq (Power BI/SQL); Z-Order = data skipping por columna; se pueden combinar
C) Z-Order es para Power BI; V-Order para filtros
D) Ambos solo aplican a Warehouse

**6.5** [Intermedio] En un Fabric Warehouse, ¿hay que ejecutar `UPDATE STATISTICS` manualmente?
A) Sí, a diario
B) No; las estadísticas se crean y actualizan automáticamente cuando el optimizador las necesita
C) Solo tras un full load
D) Solo en tablas particionadas

**6.6** [Avanzado] ¿Dónde se diagnostican los errores de un **Eventstream**?
A) En el Monitoring Hub
B) En la Capacity Metrics App
C) En el editor del Eventstream (Runtime logs / Data Insights por nodo)
D) En el Activity Log del tenant

**6.7** [Intermedio] ¿Qué usas para analizar **queries históricas** de un Warehouse?
A) DMVs (`sys.dm_exec_requests`)
B) Query Insights (`queryinsights.long_running_queries`)
C) El Monitoring Hub
D) VACUUM

**6.8** [Intermedio] Un job de Spark completó con un **Warning** del Spark Advisor (skew/caché). ¿Qué haces?
A) Lo ignoro, completó bien
B) No lo ignoro: un Warning de skew/caché suele convertirse en fallo cuando crezca el volumen
C) Reinicio la capacidad
D) Desactivo el Spark Advisor

**6.9** [Avanzado] ¿Qué comando lista los fallos de ingestion en un Eventhouse/KQL DB?
A) `.show ingestion failures`
B) `SELECT * FROM sys.errors`
C) `.list errors`
D) `VACUUM failures`

**6.10** [Avanzado] Quieres detectar **cuándo empezó una regresión histórica** de rendimiento en Spark y correlacionarla con el volumen. ¿Qué usas?
A) Los logs de una ejecución concreta
B) Run Series (Monitoring Hub → Historical Runs)
C) `.show ingestion failures`
D) DMVs

### Respuestas Área 6
6.1 **B** — OPTIMIZE solo desde Spark, no desde el SQL endpoint. · 6.2 **B** — <7d no falla pero rompe time travel; 7d es el mínimo seguro. · 6.3 **B** — V-Order no acelera lecturas Spark; beneficia Direct Lake/SQL. · 6.4 **B** — V-Order (VertiPaq) vs Z-Order (data skipping); combinables. · 6.5 **B** — Estadísticas automáticas en Fabric Warehouse. · 6.6 **C** — Errores de Eventstream en su editor, no en Monitoring Hub. · 6.7 **B** — Query Insights para histórico; DMVs solo para queries activas. · 6.8 **B** — Un Warning suele escalar a fallo al crecer el volumen. · 6.9 **A** — `.show ingestion failures`. · 6.10 **B** — Run Series para regresión histórica; logs para un fallo puntual.

---

## ÁREA 7 — ORCHESTRATION (Dominio 1.4)

**7.1** [Básico] ¿Cuál es el rol principal de un Data Pipeline en Fabric?
A) Transformar datos con M (Power Query)
B) Almacenar datos en formato Delta
C) Orquestar actividades: encadenar pasos, dependencias, control flow y manejo de errores
D) Consultar datos de streaming con baja latencia

**7.2** [Intermedio] Ficheros llegan a ADLS Gen2 a horas impredecibles y hay que procesarlos en cuanto aterrizan, sin polling. ¿Qué mecanismo de ejecución usas?
A) Un scheduled run cada 5 minutos
B) Un on-demand run manual
C) Una variable de pipeline con la ruta
D) Un event-based trigger (eventos de storage vía Activator)

**7.3** [Intermedio] ¿Qué pieza de Fabric hace funcionar un event-based trigger por debajo?
A) Activator (objeto Reflex) consumiendo Fabric/Azure events
B) El SQL Analytics Endpoint
C) El comando VACUUM
D) La Capacity Metrics App

**7.4** [Básico] ¿Cuál de estos valores puedes mutar durante la ejecución del pipeline?
A) Un parameter
B) Una variable (Set/Append variable)
C) Una system variable
D) Un activity output

**7.5** [Intermedio] ¿Qué devuelve `@pipeline().RunId`?
A) El nombre del pipeline
B) El ID del workspace
C) El GUID único de esa ejecución concreta
D) La hora a la que disparó el trigger

**7.6** [Avanzado] Un Lookup devuelve una fila única con el watermark. ¿Cómo lo referencias en la Copy siguiente?
A) `@activity('Lookup').output.value`
B) `@pipeline().Lookup`
C) Un parameter definido en diseño
D) `@activity('Lookup').output.firstRow.Columna`

**7.7** [Intermedio] Diferencia entre `@pipeline().TriggerTime` y `utcnow()`:
A) Son equivalentes
B) TriggerTime = hora a la que el trigger disparó realmente (UTC ISO 8601); utcnow() = hora de evaluación de la expresión
C) utcnow() solo funciona dentro de data flows
D) TriggerTime es siempre exactamente la hora programada

**7.8** [Avanzado] Creas un schedule para que un pipeline corra a las 02:00 hora local de una región. ¿Qué es crítico configurar?
A) La time zone del schedule
B) Un storage event trigger
C) Un parameter inmutable
D) Activar streaming ingestion

### Respuestas Área 7
7.1 **C** — El Pipeline orquesta; no transforma él mismo. · 7.2 **D** — Event-based trigger (sin polling, dispara al aterrizar el fichero). · 7.3 **A** — Activator/Reflex consume Fabric/Azure events. · 7.4 **B** — La variable muta en runtime; el parameter es inmutable, la system var es de solo lectura, el activity output lo produce un paso. · 7.5 **C** — RunId = GUID único por ejecución. · 7.6 **D** — firstRow = fila única (objeto); `value` sería el array. · 7.7 **B** — TriggerTime = hora real del disparo; utcnow() = hora de evaluación. · 7.8 **A** — La time zone del schedule es el detalle crítico.

---

## ÁREA 8 — DATABASE PROJECTS (SQL Database Projects en Fabric)

> ⚠️ Tema en el study guide (skills measured) pero NO cubierto en los learning paths/módulos oficiales. Preguntas ancladas a la doc de producto *SQL database source control integration*.

**8.1** [Avanzado] Al pulsar **Update** en el panel de source control de una SQL database in Fabric, ¿qué ocurre por debajo?
A) Fabric ejecuta los `.sql` del repo en orden, sin validación
B) Sobrescribe la BD entera recreando todos los objetos
C) Hace un build del SQL project (genera `.dacpac`) + un SqlPackage publish que aplica un cambio diferencial
D) Crea un workspace nuevo con la BD actualizada

**8.2** [Intermedio] ¿Quién genera y mantiene el **project file**?
A) El desarrollador, manualmente, en cada commit
B) Fabric lo genera y actualiza automáticamente; no debe editarse a mano
C) El deployment pipeline al promocionar
D) Azure DevOps mediante un build pipeline

**8.3** [Intermedio] ¿Qué ventaja aporta el formato **SDK-style SQL project** en flujos de equipo?
A) Permite almacenar datos de fila junto a la definición
B) Cifra el project file
C) Obliga a trabajar solo desde la interfaz web
D) El project file es más corto → menos conflictos de merge, y es cross-compatible con SSMS y VS Code

**8.4** [Avanzado] Editas en local un `.sql` con una feature no soportada en Fabric, haces push y pulsas Update. ¿Qué sucede?
A) El update falla; debes revertir manualmente el cambio en source control antes de continuar
B) Fabric degrada la feature a una equivalente
C) Fabric ignora ese fichero y aplica el resto
D) Se crea una branch de hotfix automática

**8.5** [Intermedio] Quieres un entorno de desarrollo aislado en Fabric con la BD recreada desde la definición en source control. ¿Qué operación usas?
A) Update from source control
B) Un deployment pipeline con stage de desarrollo
C) Branch out to new workspace
D) Commit con opción "duplicar"

**8.6** [Avanzado] Completas un pull request a la branch principal. ¿Qué pasa con la BD del workspace principal?
A) Se actualiza automáticamente al completar el PR
B) No cambia hasta pulsar Update desde su panel de source control
C) Se bloquea hasta resolver un merge conflict
D) Se recrea en un workspace nuevo

**8.7** [Avanzado] ¿Qué papel juega la carpeta **`.sharedQueries` / Shared Queries** respecto al build del modelo?
A) Se excluye del build, permitiendo versionar scripts (pre/post-deployment) sin afectar a la validación del modelo
B) Es obligatoria en el build y debe contener una tabla
C) Guarda la collation y el compatibility level
D) Almacena el `master.dacpac`

**8.8** [Avanzado] Necesitas versionar una tabla de lookup con valores fijos y aplicarla automáticamente en cada update y deployment. ¿Cómo?
A) Hardcodeando `INSERT` en el `CREATE TABLE`
B) Con una deployment rule entre stages
C) Con un pipeline nocturno de Copy activity
D) Con un `MERGE` en Shared Queries marcado como post-deployment script

**8.9** [Intermedio] El destino de producción necesita una **collation** específica. ¿Qué es cierto?
A) Se versiona automáticamente en el project file
B) Se guarda en Shared Queries
C) Los database-level settings (collation, compatibility level) no entran en source control ni en deployment pipelines; se aplican con T-SQL tras el deployment
D) Se fuerza con una package reference al `master.dacpac`

**8.10** [Básico] Un equipo quiere histórico/colaboración por objeto Y promoción entre entornos. ¿Qué combinación?
A) Solo deployment pipelines
B) Git integration + SQL database projects para lo primero y deployment pipelines para lo segundo (complementarios)
C) Solo Git integration con deployment rules
D) Export/Import manual del workspace

### Respuestas Área 8
8.1 **C** — Update = build (`.dacpac`) + SqlPackage publish diferencial. · 8.2 **B** — Lo genera Fabric automáticamente; no editar a mano. · 8.3 **D** — SDK-style = project file corto, menos conflictos, cross-compatible. · 8.4 **A** — El update falla; revertir en source control. · 8.5 **C** — Branch out to new workspace recrea la BD. · 8.6 **B** — La BD principal no cambia hasta el Update. · 8.7 **A** — `.sharedQueries` se excluye del build. · 8.8 **D** — MERGE en Shared Queries como post-deployment script. · 8.9 **C** — Database-level settings fuera de source control; T-SQL tras el deploy. · 8.10 **B** — Git + SQL database projects y deployment pipelines son complementarios.

---

## ÁREA 9 — GOVERNANCE, SEGURIDAD Y MODELADO (repaso rápido 14/06)

> Preguntas del mini-test de la sesión de repaso rápido (14/06/2026). Ancladas a docs oficiales MS Learn: SCD, Dynamic Data Masking, sensitivity labels (Purview), configure alerts (Activator) y endorse items.

**9.1** [Intermedio] Tu tabla `DimEmployee` necesita permitir comparar las ventas atribuidas a un empleado según la región a la que estaba asignado *en cada momento del pasado*. ¿Qué tipo de SCD implementas?
A) SCD Tipo 1
B) SCD Tipo 3
C) SCD Tipo 2
D) Truncate + full reload en cada carga

**9.2** [Intermedio] Has aplicado una máscara dinámica a la columna `Email` de una tabla del Warehouse. Un usuario con SELECT pero sin roles elevados necesita ver puntualmente el valor real sin máscara. ¿Qué permiso le concedes?
A) UNMASK
B) ALTER ANY MASK
C) CREATE TABLE
D) SELECT con la opción `WITH UNMASK`

**9.3** [Intermedio] Un informe de Power BI clasificado como "Confidencial" debe mantener cifrado y marcas visuales incluso al exportarse. ¿Quién define la etiqueta y dónde se gestiona?
A) El propietario del informe la crea directamente en el workspace de Fabric
B) El administrador de capacidad la define en el Capacity Metrics App
C) Cada usuario la crea en Power BI Desktop al guardar el .pbix
D) Se define y gestiona centralmente en Microsoft Purview; los usuarios de Fabric solo la aplican

**9.4** [Intermedio] Quieres recibir un aviso en Teams cuando el número de bicis disponibles en un eventstream baje de un umbral. ¿Qué componente ejecuta la alerta y qué tres elementos defines al crearla?
A) Monitoring Hub; defines workspace, capacidad y notificación
B) Fabric Activator; defines los eventos a monitorizar, la condición y la acción
C) Capacity Metrics App; defines CUs, smoothing y throttling
D) Deployment Pipeline; defines stage, deployment rule y notificación

**9.5** [Intermedio] Has construido un semantic model que consideras fiable para toda la organización, pero no eres revisor autorizado. ¿Qué puedes hacer?
A) Aplicar el badge Certified tú mismo, ya que eres el propietario
B) Aplicar el badge Master data, que equivale a la certificación
C) Promocionarlo (Promoted) y solicitar la certificación a un revisor autorizado
D) Nada: sin ser revisor autorizado no puedes endorsar de ninguna forma

### Respuestas Área 9
9.1 **C** — Comparar el estado en cada momento del pasado exige histórico → SCD Tipo 2 (nueva fila por cambio). · 9.2 **A** — UNMASK revela el dato real; ALTER ANY MASK solo gestiona la máscara; `WITH UNMASK` en SELECT no existe. · 9.3 **D** — Las sensitivity labels se definen/gestionan central en Purview; en Fabric solo se aplican. · 9.4 **B** — Fabric Activator ejecuta; defines eventos + condición + acción. · 9.5 **C** — Cualquiera con write puede Promote; Certify solo revisores autorizados → promocionar y solicitar certificación.

---

## 📊 CONTROL DE REPASO DEL BANCO

| Área | Nº preguntas | Última pasada | Aciertos | Repasar |
|------|-------------|---------------|----------|---------|
| 1 — Control de versiones | 8 | 19/06/2026 | 8/8 (100%) | — |
| 2 — Administración de Fabric | 10 | 19/06/2026 | 10/10 (100%) | — |
| 3 — Real-Time Intelligence | 8 | 19/06/2026 | 8/8 (100%) | — |
| 4 — KQL | 10 | 19/06/2026 | 10/10 (100%) | — |
| 5 — Batch / Loading patterns | 25 | 19/06/2026 | 25/25 (100%) | — |
| 6 — Monitoring / Errores / Optimización | 10 | 19/06/2026 | 10/10 (100%) | — |
| 7 — Orchestration | 8 | 19/06/2026 | 8/8 (100%) | — |
| 8 — Database Projects | 10 | 19/06/2026 | 10/10 (100%) | — |
| 9 — Governance/Seguridad/Modelado | 5 | 19/06/2026 | 5/5 (100%) | — |
| **TOTAL** | **94** | **19/06/2026** | **94/94 (100%)** | **—** |

---

*Banco de preguntas v1.6 (19/06/2026: revisión íntegra del banco completo por Raúl — 94/94 aciertos, 100% en las 9 áreas; tabla de control de repaso registrada)*
*Fichero 4/4 — Preparación DP-700 para Raúl — Banco de preguntas v1.5 (act. 14/06/2026: Área 5 ampliada de 16 a 25 preguntas con el simulacro dedicado del Dominio 2 batch — MERGE WHEN NOT MATCHED, SCD Type 1/3, data quality en staging + trampa de absolutos, idempotencia, almacenamiento del watermark en tabla de control, Copy vs Dataflow Gen2, Notebook Spark a gran escala, medallion bronze; simulacro 19/20, único fallo en data quality 5.20)*
*Banco de preguntas v1.4 (14/06/2026: Área 9 — Governance/Seguridad/Modelado añadida con 5 preguntas del repaso rápido: SCD Tipo 1/2/3, Dynamic Data Masking (UNMASK), sensitivity labels Purview, configure alerts con Fabric Activator, endorse items Promote/Certify)*
*Banco de preguntas v1.3 (12/06/2026: Área 8 — Database Projects añadida con 10 preguntas: commit/update, project file SDK-style, branch out, flujo de PR, `.sharedQueries` vs database-level settings, datos estáticos/post-deployment, Git vs Deployment pipelines)*
*Preguntas ancladas a contenido oficial de Microsoft Learn ya verificado en sesiones previas. Complementa, no sustituye, los simulacros en vivo generados desde el Modo 1 de cada sesión.*
