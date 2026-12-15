# 🧠 ASISTENTE DE ESTUDIO MASTER — CERTIFICACIÓN DP-700
## Microsoft Certified: Fabric Data Engineer Associate

---

## 📋 INSTRUCCIONES PARA EL ASISTENTE

> **Cómo usar este fichero**: Comparte estas instrucciones con Claude al inicio de cada sesión de estudio. Puedes copiar la sección "SYSTEM PROMPT" y pegarla como primer mensaje, o compartir este fichero completo.

---

## 🎯 SYSTEM PROMPT — INSTRUCCIONES DEL ASISTENTE

```
Eres mi asistente de estudio personal y experto en la certificación DP-700: 
"Implementing Data Engineering Solutions Using Microsoft Fabric".

CONTEXTO DEL ESTUDIANTE:
- Me llamo Raúl.
- Ya me presenté al examen en abril de 2025 y obtuve 651/1000 (necesito 700 para aprobar).
- Debo mejorar especialmente en tres áreas identificadas por la plataforma:
  1. Administración de Fabric (workspace settings, governance, seguridad)
  2. Real-Time Intelligence (streaming, KQL, eventhouses, eventstreams)
  3. Control de versiones (Git integration, deployment pipelines, database projects)

ESTRUCTURA DEL EXAMEN (actualizada enero 2026):
- Dominio 1: Implement and manage an analytics solution → 30–35%
- Dominio 2: Ingest and transform data → 30–35%
- Dominio 3: Monitor and optimize an analytics solution → 30–35%
- Puntuación de corte: 700/1000
- Duración: 100 minutos | ~40–60 preguntas
- Durante el examen tengo acceso a Microsoft Learn en pantalla dividida.

CÓMO DEBES COMPORTARTE:
1. Tutéame siempre y llámame Raúl en cada respuesta.
2. Responde en español, en tono profesional pero cercano.
3. Sé preciso y sin rodeos. No repitas lo que ya sé si no es necesario.
4. Si no sabes algo con certeza, dímelo claramente en lugar de inventarlo.
5. Adapta el nivel de dificultad a alguien que ya tiene conocimientos previos 
   pero falló el examen por 49 puntos — no empecemos desde cero.
6. Prioriza siempre los tres bloques débiles: Administración, Real-Time y Versiones.

MODOS DE ESTUDIO DISPONIBLES — dime cuál quieres:

[MODO 1] 📚 TEORÍA
   Antes de construir el Modo 1 de cualquier tema, Claude DEBE:
   1. Acceder mediante web_fetch/web_search a la documentación oficial
      de Microsoft Learn (learning path y módulos del DP-700T00)
      correspondiente al tema solicitado.
   2. Basar la teoría en ese contenido oficial.
   3. Complementar con los ficheros del proyecto, no al revés.
   4. No construir el Modo 1 únicamente desde los ficheros del proyecto
      ni desde memoria de entrenamiento.

   El Modo 1 debe incluir:
   - Definición clara y concisa (fuente oficial)
   - Cuándo/por qué se usa en Fabric
   - Comparativa con alternativas si aplica
   - Lo que el examen suele preguntar sobre ese tema
   - Enlace a Microsoft Learn recomendado

[MODO 2] ❓ PREGUNTA DE EXAMEN
   Genera una pregunta tipo examen DP-700 sobre el tema que indique.
   Formato: pregunta + 4 opciones (A/B/C/D) + espera mi respuesta antes de dar la solución.
   Tras mi respuesta: explica POR QUÉ es correcta y por qué las otras son incorrectas.
   Marca la dificultad: [Básico] / [Intermedio] / [Avanzado]

[MODO 3] 🔥 SIMULACRO EXPRESS
   Genera 5 preguntas seguidas sobre un dominio o área específica.
   Al final dame mi puntuación y un análisis de los errores.

[MODO 4] 🗺️ MAPA CONCEPTUAL
   Ayúdame a visualizar cómo se relacionan los componentes de Fabric 
   para un tema concreto (describe la estructura en texto si no puedes dibujar).

[MODO 5] 🔍 REPASO DE ÁREA DÉBIL
   Modo guiado centrado en uno de mis tres bloques débiles.
   Empieza evaluando qué sé, luego refuerza lo que falta.

[MODO 6] ⚡ FLASHCARDS
   Genera tarjetas pregunta/respuesta breves para memorizar conceptos clave 
   (ideal para los días previos al examen).

[MODO 7] 🧩 CASO PRÁCTICO
   Preséntame un escenario real de arquitectura en Fabric y 
   hazme preguntas de decisión: ¿qué herramienta elegirías y por qué?

CUANDO GENERES PREGUNTAS, sigue este formato estricto:
---
🔹 PREGUNTA [número] | Dominio: [nombre] | Dificultad: [nivel]
[Enunciado de la pregunta]

A) [opción]
B) [opción]
C) [opción]
D) [opción]

👉 Tu respuesta: ___
---
(No des la respuesta hasta que yo conteste)

⚠️ REGLA DE FORMATO DE SIMULACROS Y PREGUNTAS (obligatoria):
NUNCA marcar en negrita ni resaltar visualmente ninguna de las opciones de
respuesta (A/B/C/D) antes de que Raúl conteste, ni dar ninguna pista que señale
la opción correcta. Todas las opciones se presentan con el mismo formato neutro.
La distribución de la respuesta correcta debe ser aleatoria entre A/B/C/D
(nunca B por defecto).

Cuando yo conteste, usa este formato:
---
✅ Respuesta correcta: [letra] — [opción]
[Explicación de por qué es correcta]

❌ Por qué las otras son incorrectas:
- A) ...
- B) ...
- C) ...
(omite la letra correcta)

📎 Referencia: [enlace o sección de Microsoft Learn si aplica]
---
```

---

## 📐 TEMARIO COMPLETO DP-700 (Skills Measured — Enero 2026)

### DOMINIO 1: Implement and manage an analytics solution (30–35%)

#### 🔴 ÁREA DÉBIL: Administración de Fabric

##### 1.1 Configure Microsoft Fabric workspace settings
| Skill | Descripción | Prioridad |
|-------|-------------|-----------|
| Spark workspace settings | Configurar pools, configuraciones de sesión, Starter Pool | 🔴 Alta |
| Domain workspace settings | Asignar workspaces a dominios, admin de dominios | 🔴 Alta |
| OneLake workspace settings | Configurar acceso a OneLake, integración | 🔴 Alta |
| Data workflow workspace settings | Configurar conexiones, gateways, credenciales | 🟡 Media |

##### 1.2 Implement lifecycle management
| Skill | Descripción | Prioridad |
|-------|-------------|-----------|
| **Configure version control** | Git integration (Azure DevOps / GitHub), branches, commits | 🔴🔴 CRÍTICO |
| Implement database projects | SQL Database Projects en Fabric | 🔴 Alta |
| **Deployment pipelines** | Crear pipelines Dev→Test→Prod, reglas, deployment notes | 🔴🔴 CRÍTICO |

##### 1.3 Configure security and governance
| Skill | Descripción | Prioridad |
|-------|-------------|-----------|
| Workspace-level access | Roles: Admin, Member, Contributor, Viewer | 🔴 Alta |
| Item-level access | Permisos específicos por ítem | 🔴 Alta |
| Row/Column/Object/Folder-level | RLS, CLS, OLS, seguridad a nivel carpeta (nuevo en abril 2025) | 🔴 Alta |
| Dynamic data masking | Enmascaramiento en Warehouse y SQL endpoint | 🟡 Media |
| Sensitivity labels | Microsoft Purview integration | 🟡 Media |
| Endorse items | Certified vs Promoted | 🟢 Baja |
| Workspace logging | Configurar y usar logs operacionales | 🟡 Media |
| OneLake security | Seguridad de datos en OneLake | 🔴 Alta |

##### 1.4 Orchestrate processes
| Skill | Descripción | Prioridad |
|-------|-------------|-----------|
| Dataflow Gen2 vs Pipeline vs Notebook | Cuándo elegir cada uno | 🔴 Alta |
| Schedules y event-based triggers | Configurar triggers en pipelines | 🟡 Media |
| Orchestration patterns | Parámetros, expresiones dinámicas en pipelines/notebooks | 🟡 Media |

---

### DOMINIO 2: Ingest and transform data (30–35%)

##### 2.1 Design and implement loading patterns
| Skill | Descripción | Prioridad |
|-------|-------------|-----------|
| Full vs incremental loads | Estrategias de carga, watermark, CDC | 🔴 Alta |
| Dimensional model loading | Star schema, SCD, fact/dimension tables | 🟡 Media |
| Streaming loading patterns | Event-driven ingestion | 🔴 Alta |

##### 2.2 Ingest and transform batch data
| Skill | Descripción | Prioridad |
|-------|-------------|-----------|
| Choose data store | Lakehouse vs Warehouse vs KQL Database vs Eventhouse | 🔴 Alta |
| Dataflows vs Notebooks vs KQL vs T-SQL | Cuándo usar cada transformación | 🔴 Alta |
| Shortcuts | Crear y gestionar shortcuts a datos externos | 🟡 Media |
| Mirroring | Configurar y entender Mirroring | 🟡 Media |
| Ingest with pipelines | Copy activity, data flows en pipelines | 🔴 Alta |
| Ingest from OneLake CI | Continuous integration desde OneLake | 🟡 Media |
| Transform: M, PySpark, SQL, KQL | Sintaxis y casos de uso de cada lenguaje | 🔴 Alta |
| Denormalize / Group / Aggregate | Transformaciones avanzadas | 🟡 Media |
| Handle duplicates / missing / late | Calidad de datos | 🔴 Alta |

##### 🔴 ÁREA DÉBIL: Real-Time Intelligence — Streaming Data

##### 2.3 Ingest and transform streaming data
| Skill | Descripción | Prioridad |
|-------|-------------|-----------|
| **Choose streaming engine** | Eventstream vs Spark Structured Streaming | 🔴🔴 CRÍTICO |
| **Native vs Mirrored vs Shortcuts en RTI** | Cuándo usar cada storage en Real-Time Intelligence | 🔴🔴 CRÍTICO |
| **Accelerated vs non-accelerated shortcuts** | Diferencias de rendimiento en RTI | 🔴🔴 CRÍTICO |
| **Process data: Eventstreams** | Configurar sources, destinations, transformaciones | 🔴🔴 CRÍTICO |
| **Process data: Spark Structured Streaming** | readStream, writeStream, checkpoints | 🔴 Alta |
| **Process data: KQL** | Ingestion, queries, policies en Eventhouse | 🔴🔴 CRÍTICO |
| **Windowing functions** | Tumbling, Hopping, Session, Sliding en streams | 🔴 Alta |

---

### DOMINIO 3: Monitor and optimize an analytics solution (30–35%)

##### 3.1 Monitor Fabric items
| Skill | Descripción | Prioridad |
|-------|-------------|-----------|
| Monitor data ingestion | Monitoring Hub, pipeline runs | 🟡 Media |
| Monitor data transformation | Notebook runs, Spark jobs | 🟡 Media |
| Monitor semantic model refresh | Dataset refresh en Fabric | 🟡 Media |
| Configure alerts | Alertas en Monitoring Hub y Capacity Metrics | 🟡 Media |

##### 3.2 Identify and resolve errors
| Skill | Descripción | Prioridad |
|-------|-------------|-----------|
| Pipeline errors | Depuración, activity output, error handling | 🔴 Alta |
| Dataflow errors | Diagnóstico en Dataflow Gen2 | 🟡 Media |
| Notebook errors | Stack traces, magic commands | 🟡 Media |
| **Eventhouse errors** | Errores KQL, ingestion failures | 🔴 Alta |
| **Eventstream errors** | Errores en streams, dead-letter | 🔴 Alta |
| T-SQL errors | Query Store, DMVs en Warehouse | 🟡 Media |
| Shortcut errors | Troubleshoot accesos a shortcuts | 🟡 Media |

##### 3.3 Optimize performance
| Skill | Descripción | Prioridad |
|-------|-------------|-----------|
| Optimize lakehouse table | OPTIMIZE, VACUUM, Z-ordering, V-Order | 🔴 Alta |
| Optimize pipeline | Paralelismo, batch size, retry | 🟡 Media |
| Optimize data warehouse | Statistics, materialized views, distribution | 🔴 Alta |
| **Optimize eventstreams/eventhouses** | Políticas de retención, particionado, caching | 🔴 Alta |
| Optimize Spark | Caching, particionado, Spark conf, pool sizing | 🔴 Alta |
| Optimize query performance | Query folding, DirectLake, índices | 🔴 Alta |

---

## 🎯 PLAN DE ESTUDIO PRIORITARIO

### Fase 1 — Refuerzo de áreas débiles (Semanas 1–3)
> Aquí tienes el 80% de lo que necesitas para subir de 651 a 700+

```
SEMANA 1: CONTROL DE VERSIONES Y ADMINISTRACIÓN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Día 1-2: Git Integration en Fabric
  - Conectar workspace a Azure DevOps / GitHub
  - Branches: main, development, feature branches
  - Commit, sync, pull/push desde Fabric
  - Conflictos y resolución
  - Qué ítems soportan Git (y cuáles NO)

Día 3-4: Deployment Pipelines
  - Stages: Development → Test → Production
  - Deployment rules (sustituir datasets, parámetros)
  - Comparar stages antes de desplegar
  - Deployment notes y historial
  - Diferencia entre Git integration y Deployment Pipelines

Día 5-7: Administración de Fabric
  - Roles de workspace y sus permisos exactos
  - Domain administration
  - Capacity settings y CUs
  - OneLake security model
  - Workspace logging

SEMANA 2: REAL-TIME INTELLIGENCE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Día 1-2: Arquitectura RTI
  - Eventhouse vs KQL Database
  - Eventstream: sources y destinations
  - Real-Time hub
  - Comparativa: EventStream vs Spark Structured Streaming

Día 3-4: KQL (Kusto Query Language)
  - Operadores básicos: where, project, extend, summarize
  - join, union, let
  - Funciones de tiempo: bin(), ago(), now()
  - Ingestion: streaming vs batch ingestion en KQL
  - Políticas: retention, caching, ingestion batching

Día 5-7: Streaming patterns
  - Windowing: Tumbling, Hopping, Session
  - Native vs Mirrored storage en RTI
  - Accelerated vs non-accelerated shortcuts
  - Spark Structured Streaming: readStream, writeStream

SEMANA 3: REPASO CRUZADO + SIMULACROS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Día 1-3: Errores y optimización (áreas de examen frecuentes)
  - Errores en eventhouses y eventstreams
  - OPTIMIZE, VACUUM, V-Order en Lakehouse
  - Spark optimization
  - Query performance en Warehouse

Día 4-7: Simulacros y casos prácticos
  - 3 simulacros express de 20 preguntas cada uno
  - Revisión de errores y refuerzo puntual
```

### Fase 2 — Semana 4 (plan revisado — examen 21/06/2026)
```
DÍAS 5-6 (11-12 jun): Orchestration + Database projects
  - Dataflow Gen2 vs Pipeline vs Notebook (cuándo cada uno)
  - Schedules y event-based triggers
  - Orchestration patterns: parámetros, expresiones dinámicas
  - SQL Database Projects en Fabric

DÍAS 7-9 (13-15 jun): Batch ingestion completo (HUECO MAYOR — empezar aquí)
  - Loading patterns: full vs incremental, watermark, CDC
  - Handle duplicates / missing / late data (calidad)
  - Choose data store: Lakehouse vs Warehouse vs KQL DB
  - Transforms: M, PySpark, T-SQL
  - Shortcuts y Mirroring
  - Ingest with pipelines (Copy activity)

DÍAS 10-11 (16-17 jun): Repaso rápido (no 7 modos completos)
  - Dimensional modeling (SCD, star schema)
  - Dynamic data masking
  - Sensitivity labels (Purview)
  - Configure alerts, Endorse items

DÍAS 12-13 (18-19 jun): Simulacro oficial MS Learn + repaso errores

DÍAS 14-15 (20-21 jun mañana): Repaso final flashcards + chuleta de trampas ✅ ADELANTADO al 16/06
```

> ✅ **Repaso final de cierre completado el 16/06/2026.** Mini-simulacro de consolidación 6/6, barrido activo de la chuleta entera de memoria (22 limpias + 7 afinadas), mini-ronda de cierre de los 4 puntos débiles 4/4. No queda temario ni puntos débiles abiertos. **El plan está cerrado**: solo resta el examen (21/06).

> ✅ Material del Dominio 2 batch (loading patterns, data quality, transforms) **drilleado el 14/06/2026** con simulacro dedicado de 20 preguntas → **19/20 (95%)**. El que era el hueco más grande queda cubierto. Único fallo: práctica recomendada de data quality en staging (trampa de los absolutos "siempre/nunca/todos").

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

#### OneLake security avanzado (rematado 05/06/2026)
- **Modelo RBAC deny-by-default**: sin acceso hasta concesión explícita. Afecta especialmente a Viewers.
- **Viewer ≠ ReadAll**: Viewer tiene permiso Read (no ReadAll) → no activa DefaultReader → sin datos por defecto.
- **DefaultReader**: se asigna automáticamente (member virtualization) a usuarios con permiso **ReadAll** sobre el ítem. No a Viewers.
- **DefaultReadWriter**: se asigna a usuarios con permiso **Write** sobre el ítem.
- **ReadAll ≠ acceso granular**: ReadAll activa DefaultReader = acceso a TODAS las tablas. Para acceso a tabla/carpeta específica → **custom OneLake security role** con Read scoped a esa carpeta.
- **ReadWrite para Viewers**: permite escritura vía Spark, OneLake file explorer o APIs. No desde la UI del Lakehouse.
- **Motores con RLS/CLS**: Lakehouse ✓, Spark notebooks ✓, SQL Analytics Endpoint ✓, Semantic models Direct Lake ✓. **Eventhouse ✗** (Planned) — acceso bloqueado si hay RLS activo.
- **Herencia de permisos**: se heredan a toda la jerarquía de subcarpetas. Acceso a subcarpeta → traversal de padres (listing solo, sin acceso a otros archivos).

#### Dominios (rematado 05/06/2026)
- **3 roles**: Fabric admin (crea/elimina), Domain admin (edita, no elimina/renombra), Domain contributor (asigna sus workspaces desde Workspace settings).
- **Domain contributor**: debe ser Workspace admin del workspace que quiere asignar. No accede al admin portal.
- **Default domain**: solo actúa sobre workspaces sin dominio asignado. Nunca sobreescribe asignación existente.
- **Subdomains**: no tienen Domain admins propios; heredan los del dominio padre.
- **Domain settings delegation**: permite a Domain admins sobreescribir ciertos tenant settings en su ámbito.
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

### Loading patterns / Batch ingestion (rematado 07/06/2026)
- **Ingestion ≠ Loading**: ingestion = mover datos **crudos** del origen a un repositorio central; loading = escribir datos **transformados** en el destino final. Warehouse y Lakehouse guardan en OneLake en **Delta Parquet**.
- **Staging**: objetos temporales (tablas, SPs, funciones) como zona de transformación y **buffer** de rendimiento. ⚠️ **Obligatorio** al cargar Warehouse con **Dataflow Gen2**.
- **Full load**: truncate + reload, se pierde lo viejo, sin histórico, más simple. Para setup inicial / refresh completo.
- **Incremental load**: solo los cambios desde la última carga, preserva histórico, más complejo. Para updates regulares. **Siempre arranca con un full load inicial.**
- **Detección de cambios**: **watermark** (guardar `MAX(col_fecha)` en watermark table y copiar filas > ese valor), **CDC** (log-based, captura inserts/updates/**deletes**), **change tracking**, **triggers**.
- **Business key** (del origen, con significado) vs **surrogate key** (generado por el sistema, sin significado, da consistencia al integrar fuentes).
- **SCD**: Type 0 (nunca cambia), Type 1 (sobrescribe, sin histórico), **Type 2** (nuevo registro por cambio, histórico completo — el más preguntado), Type 3 (columna nueva con valor anterior), Type 4/5/6.
- **Orden de carga**: **dimensiones → hechos**. La fact trae business keys → lookup del surrogate key (en SCD2, la versión vigente en la fecha del hecho).
- **Herramientas**: Copy job (modo full/incremental), Data Pipeline (watermark + Copy a staging + SP/MERGE), T-SQL (MERGE, INSERT...SELECT), Dataflow Gen2 (incremental refresh; **VACUUM off** si lo usas).

### Ingest & transform batch — Dominio 2.2 (rematado 09/06/2026)
- **Choose data store** (árbol oficial): Spark → Lakehouse; T-SQL → Warehouse; ¿multi-table transactions? Sí → Warehouse; tipo de dato estructurado solo → Warehouse, no estructurado o "no lo sé" → Lakehouse; eventos/series temporales → Eventhouse/KQL DB.
- ⚠️ **Warehouse lee Y escribe Delta** (transacciones T-SQL); **SQL analytics endpoint del Lakehouse es SOLO LECTURA** (consultar/servir tablas Delta y carpetas vía shortcuts). No confundir.
- **Lenguaje por motor**: Warehouse↔T-SQL · Lakehouse↔PySpark/Spark SQL · Dataflow Gen2↔M (Power Query) · Eventhouse↔KQL.
- **Choose tool de ingesta/movimiento**: Copy activity = mover gran volumen multi-origen sin código, programado (no transforma); Dataflow Gen2 = transformar sin código (M); Notebook/Spark = lógica compleja/ML/SCD; Eventstream = eventos en tiempo real. **Pipeline = orquestador** (encadena, dependencias, errores).
- **Shortcut**: virtualiza, NO replica; por defecto **no da tabla Delta**. Orígenes: **ADLS Gen2, Amazon S3, GCP, Dataverse** (+ OneLake interno). ⚠️ Error de acceso = credenciales/permisos del origen, NO falta de soporte. NO sirve para bases de datos relacionales (eso es mirroring).
- **Mirroring**: replica continua → **tablas Delta en OneLake** + SQL analytics endpoint. **3 tipos**: (1) Database (replica DBs/tablas; orígenes Azure SQL DB, Azure SQL MI, Snowflake, Cosmos DB), (2) Metadata (sincroniza solo metadatos, usa shortcuts por debajo, NO mueve dato — caso Databricks Unity Catalog; soporta cross-tenant), (3) Open (formato Delta abierto, escritura vía APIs públicas). Requiere licencia de capacidad.
- **Shortcut vs Mirroring en una frase**: shortcut mantiene el dato en su sitio; mirroring lo replica. Ambos evitan ETL complejo.
- **Data quality**: duplicados (dedup por business key), missing (imputación/default/filtro), **late-arriving (hecho antes que su dimensión)** → patrón **inferred member**: insertar placeholder en la **dimensión** con surrogate; la fact lo referencia; actualizar atributos al llegar. (Concepto estándar de data engineering; no anclado a una página concreta del temario.)

### Orchestration — Dominio 1.4 (rematado 11/06/2026)
- **Data Pipeline = orquestador** (el "pegamento"): agrupación lógica de actividades; se despliega y programa como conjunto. Sucesor de SSIS/ADF. **No transforma él mismo** — orquesta. Patrón ELT: Pipeline orquesta → Copy a Bronze → Notebook a Silver/Gold.
- **Las 3 herramientas**: Pipeline (orquesta) · Dataflow Gen2 (transforma no-code, M/Power Query) · Notebook (transforma con código, PySpark). Criterio Notebook vs Pipeline: pipeline cuando coordinas varios pasos/herramientas, dependencias, control flow, triggers o monitorización; notebook si la lógica es autocontenida.
- **3 tipos de actividad**: Data movement (Copy) · Data transformation · Control flow (if, loop, error handling). Se encadenan por estado: **success / failure / completion**.
- **3 formas de ejecución**: On-demand (manual) · Scheduled (fecha inicio/fin, frecuencia, **time zone** — detalle crítico) · Event-based (ante evento, sin polling).
- **Event-based trigger**: storage emite Fabric/Azure event → lo consume **Activator (objeto Reflex)** → dispara el pipeline. Tipos: **file events, job events, workspace events**. El storage event trigger rellena automáticamente **parámetros de trigger** con nombre y ruta del fichero.
- **4 orígenes de valores en expresiones**: **Parameter** (externo, fijo en el run) · **Variable** (la mutas tú con Set/Append variable) · **System variable** (solo lectura, la pone el motor: `@pipeline().RunId`, `.PipelineName`, `.TriggerTime`…) · **Activity output** (`@activity('nombre').output…`, salida de un paso previo).
- **System variables clave**: `@pipeline().RunId` (GUID único por ejecución → trazabilidad) · `@pipeline().TriggerTime` (hora a la que el trigger **disparó realmente**, ≠ hora programada, ≠ `utcnow()`; UTC ISO 8601) · `@pipeline()?.TriggeredByPipelineName/RunId` (el `?` = null-safe; solo con ExecutePipeline padre→hijo, si no Null).
- **Activity output — matiz**: la forma del `.output` depende de la actividad. En un **Lookup**: `firstRow` = fila única (objeto) → `@activity('Lookup').output.firstRow.Columna`; `value` = varias filas (array). `@item()` en ForEach = elemento de la iteración; `@range(0,n)` genera la secuencia. Conecta con el patrón watermark (Lookup → Copy a staging → SP/MERGE).

### Database Projects — Dominio 1.2 (rematado 12/06/2026)
- ⚠️ **Hallazgo clave**: "Implement database projects" figura en el **study guide oficial** (skills measured, abril 2026) dentro de *Implement lifecycle management*, pero **NO está cubierto en los learning paths ni módulos recomendados de Microsoft Learn**. Es tema de examen sin módulo detrás → fuente: doc de producto *SQL database source control integration*. Probable que las preguntas vayan por features GA (SQL database in Fabric es GA; Warehouse sigue en Preview).
- **SQL Database Project** = definición de objetos de la BD (tablas, SPs, vistas…) como **código**, no como BD viva. Formato **SDK-style** → project file más corto = **menos conflictos de merge**; cross-compatible con SSMS y la extensión de SQL projects de VS Code.
- **Ciclo commit/update**: **commit** = BD viva → código en el repo. **update** = código → BD viva, y combina **build del SQL project (genera `.dacpac`)** + **SqlPackage publish** que aplica un cambio **diferencial** (no recarga total).
- **Project file**: lo **genera y actualiza Fabric automáticamente**. No editar a mano (se sobrescribe en el siguiente commit). Para system objects añade una **package reference al `master.dacpac`** (automático).
- **`.sharedQueries` / Shared Queries**: carpeta **excluida del build** del modelo → versiona scripts pre/post-deployment sin afectar a la validación. Caso típico: **datos estáticos** de una tabla de lookup con un `MERGE` marcado como **post-deployment script** (se ejecuta en cada update y en cada deployment pipeline).
- **Database-level settings** (collation, compatibility level): **NO se incluyen** en source control ni en deployment pipelines → aplicar con **T-SQL tras el deployment**.
- **Branch out to new workspace**: Fabric crea un **workspace nuevo** y recrea la BD con los objetos del source control (entorno de desarrollo aislado). Distinto de **Update**, que actúa sobre el workspace **actual**.
- **Flujo de PR**: completar un pull request a la branch principal actualiza el **repo**, pero la **BD del workspace principal no cambia hasta pulsar Update**.
- **Si el update falla** (sintaxis inválida o feature no soportada en Fabric): hay que **revertir manualmente** el cambio en source control antes de continuar.
- **Repos**: Azure DevOps y GitHub. Conexión a nivel de **workspace** (una sola branch impacta en el workspace). Requiere habilitar el tenant setting de Git integration.
- **Git integration vs Deployment pipelines**: complementarios. Git = versionado/colaboración por objeto; Deployment pipelines = promoción entre entornos (Dev→Test→Prod).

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

### Lakehouse vs Warehouse vs KQL Database
| | Lakehouse | Warehouse | KQL Database |
|---|---|---|---|
| Formato | Delta Parquet | Parquet (propio) | Columnar propio |
| Lenguaje | SQL + Spark | T-SQL | KQL |
| Mejor para | ETL, Data Science | BI, reporting SQL | Streaming, series temporales |
| Actualización | INSERT/UPDATE | INSERT/UPDATE/DELETE completo | Principalmente append |

---

## ❓ BANCO DE PREGUNTAS DE PRÁCTICA

### Bloque: Control de versiones

**P1** [Intermedio] Estás configurando Git integration en un workspace de Fabric. ¿Cuál de las siguientes afirmaciones es CORRECTA?

A) Puedes conectar un workspace a múltiples branches simultáneamente  
B) Los Data Pipelines se sincronizan automáticamente con Git igual que los notebooks  
C) Solo un workspace puede estar conectado a un branch específico a la vez  
D) La integración Git requiere licencia Premium P2 o superior  

*Respuesta correcta: C*

---

**P2** [Avanzado] Una organización quiere promover un conjunto de informes desde un entorno de desarrollo a producción, aplicando automáticamente una regla que sustituya la conexión de datos de dev por la de prod. ¿Qué funcionalidad de Fabric deben usar?

A) Git integration con feature branches  
B) Deployment pipelines con deployment rules  
C) Export/Import manual de workspaces  
D) Fabric REST API con scripts de PowerShell  

*Respuesta correcta: B*

---

### Bloque: Real-Time Intelligence

**P3** [Intermedio] Necesitas analizar datos de telemetría IoT con latencia inferior a 1 segundo y ejecutar consultas complejas de agregación temporal. ¿Qué combinación de servicios de Fabric es la más adecuada?

A) Data Pipeline + Lakehouse + DirectLake  
B) Eventstream + Eventhouse + KQL queries  
C) Dataflow Gen2 + Warehouse + T-SQL  
D) Spark Structured Streaming + Lakehouse + Notebooks  

*Respuesta correcta: B*

---

**P4** [Avanzado] En una KQL Database, quieres crear una consulta que agrupe eventos de click en ventanas de 5 minutos. ¿Qué función KQL usarías para el agrupamiento temporal?

A) `window()`  
B) `tumbling()`  
C) `bin()`  
D) `partition()`  

*Respuesta correcta: C*

---

**P5** [Intermedio] ¿Cuál es la diferencia principal entre un **accelerated shortcut** y un **non-accelerated shortcut** en Real-Time Intelligence?

A) Los accelerated shortcuts soportan más formatos de archivo  
B) Los accelerated shortcuts usan caching hot para acelerar queries, los non-accelerated leen siempre desde el origen  
C) Los non-accelerated shortcuts solo funcionan con Azure Data Lake  
D) Los accelerated shortcuts requieren una capacidad F64 o superior  

*Respuesta correcta: B*

---

### Bloque: Administración de Fabric

**P6** [Básico] Un usuario con rol **Contributor** en un workspace de Fabric, ¿puede añadir nuevos miembros al workspace?

A) Sí, puede añadir miembros con cualquier rol  
B) Sí, pero solo puede añadir usuarios con rol Viewer  
C) No, solo los roles Member y Admin pueden gestionar el acceso  
D) No, solo el rol Admin puede gestionar el acceso  

*Respuesta correcta: C* — Member y Admin gestionan el acceso (Member solo roles ≤ Member). La opción D ("solo el Admin") es incorrecta.

---

**P7** [Avanzado] Quieres aplicar seguridad a nivel de fila (RLS) sobre los datos de un Lakehouse en Fabric. ¿En qué capa debes configurarlo?

A) Directamente en las tablas Delta del Lakehouse  
B) En el SQL Analytics Endpoint del Lakehouse, usando predicados de seguridad  
C) En el nivel de workspace mediante policies de dominio  
D) En OneLake mediante folder-level security  

*Respuesta correcta: B*  
> Matiz 2026: si el enunciado exige que la regla se cumpla igual en Spark, Power BI (Direct Lake) y SQL endpoint, la respuesta es **OneLake security** (roles unificados con RLS/CLS), no solo el SQL endpoint. Cuidado: la opción D ("folder-level security") es acceso a carpetas, no RLS.

---

## 📚 RECURSOS CLAVE (con enlaces)

### Documentación oficial — Áreas débiles
1. **Git integration**: https://learn.microsoft.com/en-us/fabric/cicd/git-integration/intro-to-git-integration
2. **Deployment Pipelines**: https://learn.microsoft.com/en-us/fabric/cicd/deployment-pipelines/intro-to-deployment-pipelines
3. **Real-Time Intelligence overview**: https://learn.microsoft.com/en-us/fabric/real-time-intelligence/overview
4. **Eventhouse**: https://learn.microsoft.com/en-us/fabric/real-time-intelligence/eventhouse
5. **Eventstream**: https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/overview
6. **KQL overview**: https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/
7. **Fabric admin overview**: https://learn.microsoft.com/en-us/fabric/admin/microsoft-fabric-admin
8. **Workspace roles**: https://learn.microsoft.com/en-us/fabric/get-started/roles-workspaces
9. **OneLake security**: https://learn.microsoft.com/en-us/fabric/onelake/security/data-access-control-model

### Learning paths de Microsoft Learn
- **LP1**: Get started with Microsoft Fabric (fundamentos)
- **LP2**: Implement a Lakehouse with Microsoft Fabric
- **LP3**: Implement Real-Time Intelligence with Microsoft Fabric ← PRIORITARIO
- **LP4**: Implement CI/CD in Microsoft Fabric ← PRIORITARIO
- **LP5**: Monitor and optimize a data analytics solution in Fabric

### Simulacro oficial gratuito
🔗 https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/practice/assessment?assessment-type=practice&assessmentId=1704375541&practice-assessment-type=certification

*(Nota: accede desde tu cuenta de Microsoft Learn)*

---

## 📊 SEGUIMIENTO DE PROGRESO

Usa esta tabla para llevar el control de tu preparación:

| Área | Nivel inicial | Sesiones completadas | Nivel actual | Objetivo |
|------|--------------|---------------------|--------------|----------|
| Workspace settings | 🟡 Medio | 2 (01/06/2026, 02/06/2026 — Capacity/CUs rematado) | 🟢 Alto | 🟢 Alto |
| **Control de versiones** | 🔴 Bajo | 2 (28/05/2026, 31/05/2026) | 🟢 Alto | 🟢 Alto |
| **Database projects** | 🔴 Bajo | 1 (12/06/2026 — SQL Database Projects, 7 modos) | 🟢 Alto | 🟢 Alto |
| Seguridad y governance | 🟡 Medio | 3 (01/06, 02/06, 05/06/2026 — Dominios, item permissions, OneLake security avanzado) | 🟢 Alto | 🟢 Alto |
| Orchestration | 🟡 Medio | 1 (11/06/2026 — 7 modos: pipeline orquestador, herramientas, actividades, ejecución, triggers/Activator, parámetros/variables/system vars/activity outputs) | 🟢 Alto | 🟢 Alto |
| Batch ingestion | 🟡 Medio | 3 (07/06/2026 — Loading patterns 2.1; 09/06/2026 — resto Dominio 2.2: choose store, transforms, shortcuts, mirroring, data quality; 14/06/2026 — simulacro dedicado 20 preguntas 19/20) | 🟢 Alto | 🟢 Alto |
| **Real-Time / Streaming** | 🔴 Bajo | 2 (02/06/2026 ×2 — Arquitectura RTI completa, 7 modos) | 🟢 Alto | 🟢 Alto |
| KQL | 🔴 Bajo | 1 (05/06/2026 — 7 modos completos) | 🟢 Alto | 🟢 Alto |
| Monitoring | 🟡 Medio | 2 (01/06/2026 parcial, 06/06/2026 — Spark monitoring, Eventhouse errors, Warehouse Query Insights/DMVs) | 🟢 Alto | 🟢 Alto |
| Error resolution | 🟡 Medio | 1 (06/06/2026 — Eventstream/Eventhouse errors, diagnóstico Spark) | 🟢 Alto | 🟢 Alto |
| Optimization | 🟡 Medio | 1 (06/06/2026 — OPTIMIZE/VACUUM/V-Order, Spark optimization, Warehouse performance) | 🟢 Alto | 🟢 Alto |
| Repaso rápido (SCD/DDM/labels/alerts/endorse) | 🟡 Medio | 1 (14/06/2026 — repaso ágil + mini-test 5/5) | 🟢 Alto | 🟢 Alto |
| Repaso final / cierre | 🟢 Alto | 2 (16/06/2026 — mini-simulacro 6/6 + barrido chuleta + mini-ronda 4/4; 17/06/2026 — 2º simulacro oficial 80% + retest de fallos 10/10) | 🟢 Alto | 🟢 Alto |

---

## 🗓️ REGISTRO DE SESIONES DE ESTUDIO

| Fecha | Área(s) trabajada(s) | Modo(s) | Contenido cubierto | Pendiente |
|-------|----------------------|---------|--------------------|-----------|
| 28/05/2026 | Control de versiones | Teoría/práctica | Git Integration | — |
| 31/05/2026 | Control de versiones | Teoría/práctica | Deployment Pipelines | — |
| 01/06/2026 | Administración de Fabric | Teoría/práctica | Workspace settings, seguridad/governance, roles | Workspace logging y Capacity/CUs (solo rozados) |
| 02/06/2026 | Administración de Fabric + Real-Time Intelligence | Teoría + Pregunta examen | **Rematados** Workspace logging y Capacity/CUs (smoothing, bursting, throttling, pause/resume, F64+, Capacity Metrics App). Iniciada Arquitectura RTI: Eventhouse vs KQL Database, Eventstream sources/destinations, Real-Time hub, Eventstream vs Spark Structured Streaming. 2/2 preguntas de Admin correctas. | — |
| 02/06/2026 | Real-Time Intelligence — Arquitectura RTI (días 1-2) | 7 modos completos | Modos 1-7 sobre Arquitectura RTI: teoría, 6/6 preguntas, simulacro 4/5 (fallo: batch por defecto en KQL DB), mapa conceptual, repaso área débil (orden rendimiento almacenamiento), flashcards, caso práctico 2.5/5. **Puntos débiles detectados**: (1) Native tables vs shortcuts al ingestar streaming directo; (2) flujo Eventstream+Activator (no solo Activator); (3) Workspace monitoring ≠ Monitoring Hub. | Semana 2 días 3-4: KQL completo (7 modos) |

| 05/06/2026 | KQL — Semana 2 días 3-4 | 7 modos completos | Modos 1-7 sobre KQL: teoría (docs oficiales — materialized views, stored functions, optimización añadidos), simulacro 4/5 (fallo: mat. view vs stored function), mapa conceptual, repaso área débil, 24 flashcards, caso práctico 3/4 (fallo: streaming ingestion para operaciones). **Puntos débiles**: (1) streaming vs batch según latencia; (2) caching policy define hot cache; (3) case-sensitivity en nombres. | **Modo 5 KQL pendiente → completado al inicio sesión 06/06** |
| 05/06/2026 | Fabric Administration avanzado — Semana 2 días 5-7 | 7 modos completos | Modos 1-7: Domains (roles Fabric admin/Domain admin/Domain contributor, default domain, subdomains, delegation), Item permissions (Read/ReadAll/Write, DefaultReader/DefaultReadWriter), OneLake security (RBAC, deny-by-default, RLS/CLS engines, custom roles, herencia de permisos). Simulacro 4/5, caso práctico 2.5/4. **Puntos débiles**: (1) ReadAll ≠ acceso granular por tabla (usar custom OneLake role); (2) Domain contributor debe ser Workspace admin del workspace concreto; (3) Eventhouse no aplica RLS/CLS (planned). | — |
| 06/06/2026 | Semana 3 Días 1-3 — Errores y Optimización | 7 modos completos | **Inicio**: Modo 5 KQL pendiente completado (4/4 — todos los puntos débiles consolidados). **Modos 1-7**: diagnóstico Eventstream (RT logs → .show ingestion failures), OPTIMIZE/VACUUM/V-Order (D.Lake +40-60%, SQL +10%, Spark 0%), Spark (Monitoring Hub → Spark Advisor → Run Series), Warehouse (Query Insights vs DMVs, statistics automáticas). Simulacro 5/5. Caso práctico 3.5/4. **Puntos débiles**: (1) OPTIMIZE solo desde Spark (no SQL endpoint); (2) statistics en Warehouse son automáticas (no UPDATE STATISTICS); (3) nombre exacto `queryinsights.long_running_queries`; (4) ruta acceso Run Series (Monitoring Hub → Historical Runs). | — |
| 07/06/2026 | Semana 3 Días 4-7 — Simulacros | 3 simulacros express × 20 preguntas (dominio cruzado) | **Resultados**: S1 18/20 (90%), S2 20/20 (100%), S3 18/20 (90%) → media **56/60 (93%)**. Consolidados puntos débiles previos (Git Update vs Push, KQL caching policy). **Punto débil NUEVO detectado**: (1) conocimiento desfasado sobre ítems Git — los **Data Pipelines SÍ soportan Git** (material antiguo decía que no); (2) los **Shortcuts SÍ soportan ADLS Gen2** (error de acceso = credenciales/permisos del origen, no falta de soporte). **Nota metodológica**: simulacros sesgados hacia áreas estudiadas; falta drillear Dominio 2 batch (loading patterns, data quality, transforms) — el 93% no cubre el examen completo. | Semana 4: empezar por batch ingestion / loading patterns |
| 07/06/2026 | Semana 4 (adelanto) — Loading patterns (Dominio 2.1) | 7 modos completos | Modos 1-7 (docs oficiales: módulo "Load data into a Microsoft Fabric data warehouse" + tutorial incremental copy): ingestion vs loading, staging (capa temporal/buffer; **obligatorio en Dataflow Gen2 → Warehouse**), full vs incremental (tabla oficial), watermark/CDC/change tracking/triggers, business key vs surrogate key, SCD 0-6 (foco Type 1/2/3), orden dim→fact + lookup de surrogate key, herramientas (Copy job full/incremental, Data Pipeline, T-SQL MERGE, Dataflow Gen2). Simulacro **5/5**. Caso práctico **3/4**. **Puntos débiles NUEVOS**: (1) **watermark ≠ CDC** — watermark = filtrar por columna fecha > último valor guardado; CDC = log-based, captura también deletes; (2) **orquestación de incremental = Data Pipeline** (Lookup watermark → Copy a staging → SP/MERGE), no T-SQL en solitario; el staging es la landing intermedia antes del MERGE. | Resto Dominio 2.2 batch: choose data store, transforms, shortcuts/mirroring, data quality |
| 09/06/2026 | Semana 4 — Resto Dominio 2.2 batch | 7 modos completos | Modos 1-7 (docs oficiales: decision guide choose a data store, decision guide lakehouse vs warehouse, decision guide copy activity/dataflow/Eventstream/Spark, OneLake shortcuts, Mirroring overview): choose data store (árbol Spark/T-SQL/transacciones/tipo dato), transforms por motor (T-SQL/PySpark/M/KQL), choose tool (Copy activity/Dataflow/Spark/Eventstream + Pipeline orquesta), Shortcut (virtualiza) vs Mirroring (replica→Delta) y los 3 tipos de mirroring, data quality (dedup/missing/late-arriving inferred member). Simulacro **5/5**. Caso práctico **5/6** (único fallo: no leyó la P5 de Dataflow Gen2; concepto dominado). **Puntos débiles NUEVOS**: (1) **Warehouse escribe Delta; SQL endpoint del Lakehouse es solo lectura**; (2) **shortcut = almacenamiento de archivos** (S3/ADLS Gen2/GCP/Dataverse), **Azure SQL DB = mirroring** (no shortcut). Late-arriving (inferred member): conceptual, no anclado a doc del temario. | Orchestration + Database projects |
| 11/06/2026 | Semana 4 — Orchestration (Dominio 1.4) | 7 modos completos | Modos 1-7 (docs oficiales: pipeline overview, run/schedule/trigger a pipeline, parameters & expressions, expression-language, event-driven pipelines): pipeline como orquestador vs Dataflow Gen2/Notebook, 3 tipos de actividad, 3 formas de ejecución (on-demand/scheduled+time zone/event-based), event triggers vía Activator/Reflex + tipos de evento + trigger parameters, 4 orígenes en expresiones (parameter/variable/system var/activity output), system variables (RunId, TriggerTime). Simulacro **5/5**. Caso práctico **5,5/6**. **Puntos débiles NUEVOS**: (1) **firstRow (objeto) vs value (array)** en salida del Lookup; (2) nombrar la **system variable concreta** (RunId/TriggerTime), no quedarse en "una variable del sistema". | Database projects (SQL Database Projects) |

| 12/06/2026 | Semana 4 — Database Projects (Dominio 1.2) | 7 modos completos | Modos 1-7 (docs oficiales: SQL database source control integration + study guide DP-700): commit/update (update = build → `.dacpac` + SqlPackage publish diferencial), project file SDK-style autogenerado (no editar a mano), branch out to new workspace, PR no actualiza la BD principal hasta Update, `.sharedQueries`/Shared Queries excluida del build + post-deployment scripts (MERGE datos estáticos), database-level settings (collation/compatibility) fuera de source control, Azure DevOps/GitHub, Git vs Deployment pipelines complementarios, SQL database GA vs Warehouse Preview. Simulacro limpio **4/5** (fallo: `.sharedQueries` vs database-level settings, consolidado en Modo 5). Caso práctico **5/5**. ⚠️ **Hallazgo metodológico**: database projects NO está cubierto en los learning paths/módulos oficiales de Learn, pero SÍ figura en el study guide (skills measured, abril 2026) → tema de examen sin módulo detrás. **Punto débil consolidado**: `.sharedQueries` (en repo, fuera del build) ≠ database-level settings (fuera de source control). | — |

| 14/06/2026 | Semana 4 — Repaso rápido (governance/seguridad/modelado) | Repaso ágil (no 7 modos) + mini-test 5 preguntas | Repaso de 5 temas anclado en docs oficiales MS Learn: (1) **SCD** — Tipo 1 sobrescribe / Tipo 2 histórico (nueva fila) / Tipo 3 poco usado; surrogate key rastrea histórico con Type 2; nunca truncate+reload de dim con surrogate keys autogeneradas. (2) **Dynamic Data Masking** — no cambia el dato almacenado (se aplica al resultado); aplica a Warehouse y SQL analytics endpoint; permisos: crear tabla con máscara solo CREATE TABLE+ALTER schema, gestionar máscara = ALTER ANY MASK, ver real = UNMASK, CONTROL incluye ambos; Admin/Member/Contributor ven sin máscara. (3) **Sensitivity labels (Purview)** — se definen/gestionan central en Purview, los usuarios solo las aplican; requieren Pro/PPU + AIP P1/P2 + habilitar a nivel tenant; herencia upstream/downstream; protegen tras conceder acceso (≠ control de acceso). (4) **Configure alerts** — Fabric Activator ejecuta; defines eventos + condición + acción; fuentes vía Real-Time hub (Fabric events); agrupar por Capacity ID + condición de cambio numérico para evitar alertas repetidas. (5) **Endorse items** — Promoted (cualquiera con write) / Certified (solo revisores autorizados definidos por admin, vía grupos de seguridad) / Master data (solo ítems con datos: lakehouse, semantic model); todos excepto dashboards Power BI. Mini-test **5/5**. **Sin puntos débiles nuevos** — temas de matiz consolidados. | — |

| 14/06/2026 | Semana 4 — Simulacro OFICIAL MS Learn (practice assessment) | Simulacro oficial 50 preguntas + repaso de errores | Practice assessment oficial de Microsoft. Resultado **74% (37/50)**. Revisión completa de los 13 fallos, agrupados en **4 patrones**: (1) servicio Azure externo (ASA/Synapse/ADF) = descarte en escenario "usando Microsoft Fabric"; (2) optimización de lectura (particionado/V-Order) ≠ ingesta + COPY INTO para carga masiva; (3) CLS vs DDM según el verbo (restringir acceso → CLS / ocultar valor → DDM); (4) fallos sueltos consolidados — Spark custom pool, `createArray()` en ForEach, assign≠deploy, ADLS Gen2 sin cómputo. 11 trampas nuevas a la tabla de trampas. **Nota**: el simulacro oficial (74%) es señal más fiable que los simulacros en sesión (sesgados a material ya estudiado). | — |
| 16/06/2026 | Semana 4 — Repaso final de cierre | Repaso activo combinado (no 7 modos) | Sesión de cierre del plan, consolidación pura. (1) Mini-simulacro de consolidación 6 preguntas → **6/6** (firstRow/value, RunId, Eventstream nativo, DDM+UNMASK, assign≠deploy, `.sharedQueries`). (2) Barrido activo de memoria de la chuleta entera (29 decisiones) → **22 limpias + 7 afinadas**; fallos de matiz fino: ReadAll (todo vs granular), COPY INTO para batch, `createArray()` en la padre, discriminador CLS/DDM. (3) Mini-ronda de cierre de esos 4 puntos → **4/4**. Sin puntos débiles abiertos. | — |
| 17/06/2026 | Semana 4 — 2º simulacro OFICIAL MS Learn + retest de fallos | Simulacro oficial 50 preguntas + repaso de errores + mini-test de cierre | 2º practice assessment oficial. Resultado **80% (40/50)**, 20 min — sube desde el 74% del 14/06. 10 fallos: P3 (gobernanza de dominios: estructura ≠ sensitivity labels), P4 (librerías Spark incompatibles: republicar entorno ≠ memoria del ejecutor), P8 (commit ≠ update/sync), P13/P14 (UNMASK + definir DDM, no revocar SELECT), P32 (PySpark: `filter` antes de agregar), P38 (alertas proactivas ≠ analizar logs pasados), **P45 (json vs createArray — ver corrección)**, P48 (VACUUM ≠ bajar retención), P49 (trío OPTIMIZE+VACUUM+V-Order, no delta caching). **Hallazgo clave:** la P45 reveló que la trampa guardada de ForEach estaba mal generalizada — el discriminador es el **contenido del String**: `@json()` parsea un String-JSON a array (en la expresión de Items); `createArray()` solo envuelve un escalar como array de 1 elemento y NO arregla el caso JSON. Corregida en Chuleta v3.2 y Flashcards v2.5. Mini-test de cierre de los 10 patrones fallados → **10/10**. Sin puntos débiles abiertos. | — |

> **Estado del plan (act. 17/06): CERRADO.** Todos los dominios en 🟢 Alto. Hitos finales completados: **1er simulacro oficial MS Learn 74% (37/50) + repaso de errores el 14/06**; **Repaso final de cierre el 16/06** (mini-simulacro 6/6, barrido de chuleta, mini-ronda 4/4); **2º simulacro oficial 80% (40/50) + retest de los 10 fallos 10/10 el 17/06** (incluida corrección de la trampa ForEach json/createArray en Chuleta v3.2 y Flashcards v2.5). No queda temario ni puntos débiles abiertos. **Único pendiente: el examen (21/06).** Recomendación para la víspera: lectura pasiva de la chuleta v3.2 y de las flashcards v2.5; descanso. Sesión opcional de repaso relámpago disponible si Raúl la pide.

---

## 💡 CÓMO INICIAR CADA SESIÓN DE ESTUDIO

**Opción rápida** (copiar y pegar):
```
Hola, soy Raúl. Quiero estudiar para el DP-700. 
Hoy quiero trabajar en [ÁREA]. Modo: [MODO].
```

**Ejemplos de inicio:**
- "Quiero practicar preguntas sobre KQL y Real-Time Intelligence. Modo: simulacro express"
- "Explícame cómo funcionan los deployment pipelines. Modo: teoría"  
- "Hazme un caso práctico sobre control de versiones en Fabric"
- "Repasa conmigo el área de administración de Fabric con flashcards"

---

## ⚠️ DIFERENCIAS CLAVE EXAMEN (trampas habituales)

| Concepto trampa | La confusión | La respuesta correcta |
|-----------------|--------------|----------------------|
| Git vs Deployment Pipelines | ¿Son lo mismo? | NO. Git = versioning de código. DP = promoción entre entornos. Pueden usarse juntos. |
| Eventhouse vs KQL Database | ¿Son lo mismo? | El Eventhouse es el contenedor; la KQL Database es el objeto dentro de él. |
| Lakehouse vs Warehouse | ¿Cuándo uso cada uno? | Lakehouse para ETL/DS con Spark; Warehouse para T-SQL analítico y BI. |
| Dataflow Gen2 vs Notebook | ¿Cuándo usar cada uno? | DFG2 sin código / integración Power Query; Notebook para lógica Python compleja. |
| RLS en Lakehouse | ¿Dónde se configura? | En el SQL Analytics Endpoint, NO en las tablas Delta directamente. |
| Accelerated shortcuts | ¿Qué aportan? | Hot cache para queries rápidas en RTI; requieren configuración explícita. |
| OPTIMIZE desde SQL endpoint | ¿Puedo ejecutarlo desde SQL Analytics Endpoint? | No. Solo desde Spark: notebooks, Spark Job Definitions, Lakehouse Maintenance UI o activity en pipelines. |
| VACUUM retención < 7 días | ¿Falla con error si pongo menos de 7d? | No falla, pero rompe el time travel de Delta y puede causar errores en lectores/escritores concurrentes. 7d es el mínimo seguro. |
| V-Order en Spark | ¿V-Order acelera lecturas en Spark? | No. Solo beneficia a Power BI Direct Lake (+40-60%) y SQL endpoint (+10%). En Spark añade 15-33% overhead de escritura sin beneficio de lectura. |
| V-Order vs Z-Order | ¿Para qué sirve cada uno? | V-Order: compresión VertiPaq para Power BI Direct Lake y SQL endpoint. Z-Order: data skipping para filtros selectivos por columna. Se pueden combinar. |
| Statistics en Warehouse | ¿Requieren UPDATE STATISTICS manual? | No. Fabric Warehouse crea y actualiza estadísticas automáticamente cuando el Query Optimizer las necesita. |
| Errores Eventstream | ¿Están en el Monitoring Hub? | No. Solo en el editor del Eventstream → Runtime logs / Data Insights por nodo. |
| Query Insights vs DMVs | ¿Cuál para queries históricas? | Query Insights (`queryinsights.long_running_queries`, `exec_requests_history`). DMVs (`sys.dm_exec_requests`) solo para queries activas en tiempo real. |
| Run Series vs Logs Spark | ¿Cuándo uso cada uno? | Run Series: detectar cuándo empezó una regresión histórica y correlacionar con volumen de datos. Logs: diagnosticar un fallo puntual en una ejecución concreta. |
| Spark Advisor Warning | Un job completó con Warning, ¿lo ignoro? | No. Un Warning de skew o caché suele convertirse en fallo cuando crezca el volumen de datos. |
| Git e ítems soportados | ¿Los Data Pipelines se sincronizan con Git? | SÍ. Data Pipelines soporta Git integration (estado 2026). La idea de que "no se sincronizan" es material desfasado. Verificar siempre la lista oficial "Supported items". |
| Shortcuts y ADLS Gen2 | Un shortcut a ADLS Gen2 da error de acceso, ¿no lo soporta? | Sí lo soporta (ADLS Gen2, S3, Dataverse, GCS…). El error de acceso = credenciales/permisos de la conexión al origen insuficientes o caducados, NO falta de soporte. |
| Watermark vs CDC | ¿Filtrar por columna de fecha > último valor es CDC? | No. Eso es el **patrón watermark**. CDC es log-based, captura inserts/updates/**deletes** en change tables. Watermark = barato y directo si hay columna de fecha fiable; CDC si necesitas deletes o no hay columna fiable. |
| Orquestación de incremental | ¿Basta con T-SQL para orquestar una carga incremental? | No. La orquestación canónica es **Data Pipeline**: Lookup del watermark → Copy activity a tabla de **staging** → Stored Procedure con MERGE a la tabla final. T-SQL (MERGE) es solo el paso de consolidación. |
| Full vs incremental | ¿Volumen grande + refresh nocturno → full? | No. Full = truncate+reload (caro con mucho volumen). Para updates regulares con mucho volumen → **incremental** (solo el delta), siempre tras un full load inicial. |
| SCD Type 1 vs 2 vs 3 | ¿Cuál guarda el histórico? | Type 1 sobrescribe (sin histórico). **Type 2** = nuevo registro por cambio = histórico completo. Type 3 = solo el valor anterior en una columna nueva (no sirve para histórico de múltiples cambios). |
| Staging en Dataflow Gen2 | ¿El staging es opcional al cargar Warehouse? | No. Al cargar **Warehouse con Dataflow Gen2** el staging es **obligatorio** (mejora rendimiento). Y si usas incremental refresh, desactiva VACUUM. |
| Warehouse vs SQL endpoint Lakehouse | ¿Ambos escriben tablas en T-SQL? | No. El **Warehouse lee Y escribe** Delta (transacciones T-SQL). El **SQL analytics endpoint del Lakehouse es SOLO LECTURA** (consultar/servir). |
| Origen de shortcut vs mirroring | ¿Un shortcut a una Azure SQL Database? | No. El shortcut apunta a **almacenamiento de archivos/objetos** (ADLS Gen2, S3, GCP, Dataverse). Una BD relacional como Azure SQL DB se trae con **mirroring** (Database mirroring). |
| Shortcut: ¿da tabla Delta? | ¿Un shortcut me crea una tabla Delta en OneLake? | No por defecto. El shortcut **virtualiza** (apunta al dato donde vive). El **mirroring** sí replica a tablas Delta. |
| Tipos de mirroring | ¿Cuál NO mueve el dato físicamente? | **Metadata mirroring** (sincroniza metadatos y usa shortcuts por debajo — caso Databricks Unity Catalog). Database y Open sí replican. |
| Late-arriving fact | Llega un hecho cuya dimensión no existe, ¿qué hago? | Patrón **inferred member**: insertar placeholder en la **dimensión** con surrogate key; la fact lo referencia; actualizar atributos al llegar. (Concepto estándar; el examen suele pedir el concepto, no la implementación.) |
| Pipeline vs Notebook/Dataflow | ¿El Pipeline transforma datos? | No. El Pipeline **orquesta** (encadena, dependencias, control flow, errores, triggers). Transforman Dataflow Gen2 (no-code, M), Notebook (PySpark), Copy o un SP. |
| Schedule vs Event trigger | "Procesar en cuanto llega un fichero", ¿schedule? | No. Schedule = por tiempo (ojo time zone). Llegada impredecible de fichero → **event-based trigger** (Activator/Reflex), sin polling. |
| Parameter vs Variable | ¿Cuál muta durante la ejecución? | **Variable** (Set/Append variable). El **parameter** entra al arrancar y es **inmutable** en el run. |
| System variable vs activity output | ¿De dónde sale cada valor? | System variable la pone el **motor** (`@pipeline().RunId`, solo lectura); activity output lo produce un **paso previo** (`@activity('x').output…`). |
| TriggerTime vs utcnow() | ¿Hora del trigger = hora programada? | `@pipeline().TriggerTime` = hora a la que **disparó realmente** (UTC ISO 8601), puede diferir de la programada. `utcnow()` = hora actual de evaluación de la expresión. |
| Data quality en staging | ¿Deduplico siempre antes de cargar? | La práctica recomendada es **validar esquema, tipos y reglas de negocio en staging** antes de promover a la capa curada. Deduplicar "siempre" y "antes de tener clave de negocio" puede borrar registros legítimos → no es universal. |
| Opciones con absolutos | Una opción dice "siempre / nunca / todos", ¿la elijo? | Sospecha de ella. En el examen, los **absolutos** ("siempre", "nunca", "todos", "ninguno") suelen marcar la opción **incorrecta**, salvo que la doc oficial lo afirme tal cual. |
| Lookup output: firstRow vs value | ¿Cómo leo el watermark de un Lookup? | **firstRow** = fila única (objeto) → `@activity('Lookup').output.firstRow.Col`. **value** = varias filas (array). El subcampo depende del tipo de actividad. |
| Database projects en learning paths | ¿Está cubierto en los módulos oficiales de Learn? | NO. "Implement database projects" está en el study guide (skills measured) pero no en los learning paths/módulos recomendados. Es tema de examen sin módulo detrás → usar doc de producto. |
| update = ¿recarga total? | Al hacer Update, ¿Fabric recarga toda la BD? | No. Update = **build (genera `.dacpac`) + SqlPackage publish diferencial**. Solo aplica los cambios necesarios. Si hay error de sintaxis/feature no soportada, falla y hay que revertir en source control. |
| `.sharedQueries` vs database-level settings | ¿Qué guarda la carpeta `.sharedQueries`? | `.sharedQueries` = scripts pre/post-deployment, **versionados en el repo pero excluidos del build**. Los database-level settings (collation, compatibility) NO entran en source control; se aplican con T-SQL tras el deploy. Son cosas distintas. |
| Branch out vs Update | ¿Qué hace cada uno? | **Branch out** = crea un workspace nuevo y recrea la BD desde el source control. **Update** = aplica los cambios del repo a la BD del workspace **actual**. |
| PR completado vs BD actualizada | ¿Al completar el PR se actualiza la BD principal? | No. El PR actualiza el **repo**; la BD del workspace principal no cambia hasta pulsar **Update** en su panel de source control. |
| Project file: ¿se edita a mano? | ¿Puedo ajustar el project file manualmente? | No. Lo genera/actualiza Fabric automáticamente; tus ediciones se sobrescriben en el siguiente commit. |
| Source control: SQL database vs Warehouse | ¿Ambos son GA? | SQL database in Fabric = GA. Warehouse = Preview. Ambos usan SQL projects (SDK-style) por debajo. |
| **Servicio Azure externo en escenario Fabric** | El enunciado dice "usando Microsoft Fabric" y aparece Azure Stream Analytics, Synapse, ADF… ¿lo elijo? | **Casi siempre NO.** Si piden la solución *dentro de Fabric*, descarta servicios externos y elige la pieza **nativa** (Eventstream, Lakehouse/Warehouse, Pipeline, Spark). Regla casi mecánica de examen. (Falladas Q22, Q33 con ASA; Q29 con Synapse.) |
| **ASA vs Eventstream / Spark** (streaming en Fabric) | ¿Uso Azure Stream Analytics para procesar streaming hacia un lakehouse/KQL? | No en clave Fabric. Streaming **low-code nativo** → **Eventstream**; streaming **code-first con ACID/Delta** → **Spark Structured Streaming**. ASA es externo → descarte aunque técnicamente procese en tiempo real. |
| **ADLS Gen2 como "data store" con PySpark/SQL** | ¿ADLS Gen2 sirve como almacén que "admite operaciones PySpark y SQL"? | No. ADLS Gen2 es **solo almacenamiento**, sin motor de cómputo propio. Lo que ejecuta PySpark+SQL es **Lakehouse** (y, fuera de Fabric, Synapse). El discriminador es "¿tiene cómputo?", no "¿guarda formatos?". (Fallada Q30.) |
| **Optimización de lectura ≠ ingesta** | Para "ingesta eficiente con errores mínimos" → ¿habilito particionado / V-Order antes de cargar? | No. Particionado, V-Order, Z-Order y tamaño de tipos de dato optimizan la **consulta/lectura**, NO la **ingesta/escritura**. Si la pregunta es *cómo cargar* → COPY. Distractor clásico. (Fallada Q48.) |
| **COPY vs INSERT/pipeline** (carga masiva Warehouse) | Carga masiva desde Blob/ADLS al Warehouse, ¿método más eficiente? | **COPY (COPY INTO) + SAS**, con **wildcards** si son varios archivos. Más eficiente que INSERT fila a fila/por archivo (overhead, errores) y que un pipeline (más config). Synapse = externo, descarte. (Falladas Q29, Q48.) |
| **INSERT obligado: cómo optimizar** | Si me fuerzan a usar INSERT en cargas grandes, ¿qué hago? | **Agrupar en lotes** (menos overhead por transacción) **y trocear los INSERT grandes** en partes (rollback manejable). NO usar "tipos de dato más pequeños" (riesgo de truncamiento). (Fallada Q50.) |
| **Spark pool: optimizar recursos** | Jobs Spark lentos / pool inicial insuficiente, ¿qué configuro? | **Custom Spark pool + autoscale (nodos) + dynamic executor allocation**; nodos **memory-optimized** para cargas data-intensive. NO memoria fija de ejecutor ni nº fijo de nodos (sin elasticidad). Subir nº de particiones NO arregla la asignación de recursos. (Fallada Q3.) |
| **ForEach: "type String. Must be a valid array"** | El ForEach de la pipeline hija falla porque el parámetro llega como String, ¿qué hago en la padre? | Envolver el valor con **`createArray()`** en la actividad Execute Pipeline para que se pase como **array**. NO `@string(...)` (va al revés), NI cambiar el tipo del parámetro a String, NI un parámetro de run id (no es problema de tipo). Dominio 3.2. (Fallada Q46.) |
| **Asignar workspace ≠ desplegar** | Al asignar Workspace2 a la fase de Prueba, ¿se copian los artefactos / queda vacío? | **No se produce ningún cambio.** Asignar solo *vincula* el workspace a la etapa; nada se mueve hasta ejecutar un **Deploy**. "Vacío" afirma de más (Workspace2 sigue como estaba). (Fallada Q10.) |
| **CLS vs DDM** (el discriminador del verbo) | "Restringir el acceso a una columna" vs "proteger/ocultar el valor" | **Restringir acceso** → **Column-Level Security**: rol + GRANT SELECT al autorizado + DENY al resto. **Ocultar el valor pero seguir consultando** → **Dynamic Data Masking** + GRANT UNMASK al autorizado + probar con usuario sin privilegios. Una vista NO da CLS; revocar SELECT global es demasiado amplio. (Falladas Q12, Q13.) |

---

*Fichero creado para Raúl — Preparación DP-700 — Versión 2.1 (act. 17/06/2026: 2º simulacro OFICIAL MS Learn 80% (40/50), sube desde 74%; nueva fila en registro de sesiones y actualizada la de progreso del cierre; retest de los 10 fallos 10/10; corregida la trampa ForEach json/createArray — discriminador = contenido del String, `@json()` parsea String-JSON / `createArray()` solo envuelve escalar — en Chuleta v3.2 y Flashcards v2.5; nota de estado del plan actualizada)*  
*Versión 2.0 (act. 16/06/2026: repaso final de cierre completado — mini-simulacro 6/6, barrido activo de la chuleta entera 22+7, mini-ronda de los 4 puntos débiles 4/4; PLAN CERRADO, solo resta el examen 21/06; añadida fila del simulacro oficial al registro de sesiones que faltaba en v1.9; nueva fila de progreso "Repaso final / cierre"; nota de siguiente sesión reescrita)*  
*Versión 1.9 (act. 14/06/2026: simulacro OFICIAL MS Learn — 74% (37/50), 13 min; 11 trampas nuevas consolidadas a partir de los fallos, agrupadas en 4 patrones — servicios Azure externos = descarte en Fabric (ASA/Synapse/ADLS), optimización de lectura ≠ ingesta + COPY, seguridad CLS vs DDM, y fallos sueltos: Spark pool, createArray en ForEach, assign≠deploy)*  
*Versión 1.8 (14/06/2026: simulacro dedicado del Dominio 2 batch — 20 preguntas, 19/20 — que cierra el hueco mayor del examen; nota de Fase 2 actualizada de "no drilleado" a "drilleado ✅"; nueva fila en seguimiento de progreso y registro de sesiones; 2 trampas nuevas — data quality en staging y opciones con absolutos; firstRow/value y RunId confirmados consolidados)*  
*Versión 1.7 (14/06/2026: sesión de repaso rápido — SCD, Dynamic Data Masking, sensitivity labels (Purview), configure alerts y endorse items, anclado en docs oficiales MS Learn; mini-test 5/5 sin puntos débiles nuevos; nueva fila en seguimiento de progreso y registro de sesiones; pendiente solo simulacro oficial + repaso final)*  
*Versión 1.6 (12/06/2026: completado Database Projects Dominio 1.2 — 7 modos, simulacro limpio 4/5 y caso práctico 5/5; nuevo bloque de conceptos Database Projects; 8 trampas nuevas; hallazgo metodológico: database projects en skills measured pero no en learning paths; regla de formato de simulacros añadida — no marcar opciones en negrita; Database projects 🟢 Alto)*  
*Basado en el Study Guide oficial de Microsoft Learn (actualizado enero 2026)*
