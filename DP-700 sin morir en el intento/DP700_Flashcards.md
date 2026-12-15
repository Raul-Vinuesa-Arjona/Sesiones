# ⚡ FLASHCARDS DP-700 — Repositorio acumulativo
## Microsoft Certified: Fabric Data Engineer Associate

> **Cómo usar este fichero (para Raúl)**
> - Repositorio **acumulativo** de flashcards, organizado por área. Ideal para repaso rápido en los días previos al examen.
> - Formato tabla: **pregunta a la izquierda, respuesta a la derecha**. Tapa la columna derecha y autoevalúate.
> - Todas las tarjetas están ancladas a **documentación oficial de Microsoft Learn** verificada en el Modo 1 de cada sesión.
>
> **📌 Incorporación progresiva**
> - Este fichero arranca el **12/06/2026** con las flashcards de **Database Projects**.
> - Las flashcards de **sesiones anteriores** (KQL, RTI/Arquitectura, Fabric Administration, Batch ingestion, Orchestration, Optimización…) **no se guardaron en su momento**, por lo que se van incorporando a medida que Raúl repasa cada área y pide regenerarlas y volcarlas a este fichero. El plan es ir completándolo sesión a sesión hasta cubrir todo el temario.

---

## 📇 ÍNDICE DE ÁREAS

| Área | Estado en este fichero |
|------|------------------------|
| Control de versiones — **Database Projects** | ✅ Incluida (12/06/2026) |
| Control de versiones — **Deployment Pipelines** | ✅ Incluida (13/06/2026) |
| Control de versiones — **Git integration** | ✅ Incluida (14/06/2026) |
| **Administración de Fabric** (roles, dominios, capacity, OneLake security) | ✅ Incluida (01/06/2026; ampliada 02/06/2026 — Capacity/CUs y Workspace monitoring; ampliada 05/06/2026 — Domains, Item permissions, OneLake security avanzado) |
| Real-Time Intelligence — **Arquitectura RTI** | ✅ Incluida (02/06/2026) |
| KQL | ✅ Incluida (05/06/2026) |
| Batch ingestion / Loading patterns | ✅ Incluida (07/06/2026 — Loading patterns 2.1: ingestion vs loading, full/incremental, watermark/CDC, SCD, staging, orden dim→fact; ampliada 09/06/2026 — Dominio 2.2: choose store, choose tool, shortcuts vs mirroring + 3 tipos, data quality) |
| Orchestration | ✅ Incluida (11/06/2026 — pipeline orquestador vs Dataflow/Notebook, actividades, ejecución, triggers/Activator, 4 orígenes en expresiones, system variables, firstRow vs value) |
| Monitoring / Errores / Optimización | ✅ Incluida (06/06/2026 — Eventstream/Eventhouse errors, OPTIMIZE/VACUUM/V-Order, Spark optimization, Warehouse Query Insights/DMVs) |
| **Simulacros — Trampas cross-domain** (Semana 3, Días 4-7) | ✅ Incluida (07/06/2026 — 2 puntos débiles nuevos + distinciones cross-domain) |
| **Repaso final de cierre — Matices finos** | ✅ Incluida (16/06/2026 — Items del ForEach, CLS GRANT/DENY, momento del pairing, DDM complementaria, 2 piezas RLS) |

---

## 🗂️ CONTROL DE VERSIONES — Database Projects (SQL Database Projects en Fabric)
*Sesión 12/06/2026 · Dominio 1.2 — Implement lifecycle management*

| Pregunta | Respuesta |
|---|---|
| ¿Qué hace **commit** en una SQL database in Fabric bajo source control? | Convierte la BD viva en código en el repositorio (Azure DevOps / GitHub). |
| ¿Qué hace **update** y qué dos operaciones combina por debajo? | Lleva el código del repo a la BD viva. Combina un **build del SQL project** (genera `.dacpac`) + un **SqlPackage publish** que aplica un cambio **diferencial**. |
| ¿Quién genera y mantiene el **project file**? ¿Se edita a mano? | Lo genera y actualiza **Fabric automáticamente**. No se edita a mano: tus cambios se sobrescriben en el siguiente commit. |
| ¿Qué formato de project file usa y qué ventaja aporta? | **SDK-style SQL project**: fichero más corto → **menos conflictos de merge**; cross-compatible con SSMS y la extensión de SQL projects de VS Code. |
| ¿Qué pasa si el código tiene sintaxis inválida o una feature no soportada al hacer update? | El **update falla**; debes **revertir manualmente** el cambio en source control antes de continuar. |
| ¿Qué es **branch out to new workspace**? | Fabric crea un **workspace nuevo** y recrea la BD con los objetos que estaban en source control (entorno de desarrollo aislado). |
| Tras completar un **pull request** a la branch principal, ¿se actualiza la BD del workspace principal? | No. La BD principal **no cambia** hasta que pulses **Update** desde el panel de source control. |
| ¿Para qué sirve la carpeta **`.sharedQueries` / Shared Queries**? | Versionar scripts (pre/post-deployment, p. ej. MERGE de datos estáticos). **Se excluye del build** del modelo, así no afecta a la validación. |
| ¿Cómo gestionas **datos estáticos** versionados (tabla de lookup)? | Query con `MERGE` → moverla a Shared Queries → marcarla como **post-deployment script**. Se ejecuta en cada update y en cada deployment pipeline. |
| ¿Se incluyen **collation** y **compatibility level** en source control? | No. Los **database-level settings** quedan fuera; se aplican con **T-SQL tras el deployment**. |
| ¿Repos compatibles y a qué nivel se conecta? | **Azure DevOps y GitHub**. Conexión a nivel de **workspace**: una sola **branch** impacta en el workspace. |
| ¿Diferencia entre **Git integration** y **Deployment pipelines**? | Git = versionado/colaboración por objeto (commit/update/branch). Deployment pipelines = promoción entre entornos (Dev→Test→Prod). **Complementarios.** |
| Estado de madurez del source control: ¿SQL database vs Warehouse? | SQL database in Fabric = **GA**. Warehouse = **Preview**. Ambos usan SQL projects por debajo. |
| ¿Qué referencia se añade para los **system objects** en el project file? | Una **package reference al `master.dacpac`** (configurada automáticamente, sin acción manual). |

📎 *Fuente: SQL database source control integration in Microsoft Fabric — https://learn.microsoft.com/en-us/fabric/database/sql/source-control*

---

## 🗂️ CONTROL DE VERSIONES — Deployment Pipelines
*Sesión 13/06/2026 · Dominio 1.2 — Implement lifecycle management (Semana 1, Días 3–4)*

### Estructura y conceptos base

| Pregunta | Respuesta |
|---|---|
| ¿Para qué sirve una deployment pipeline? | Promover contenido entre entornos (Dev→Test→Prod). ALM. |
| ¿Cuántos stages puede tener? | Entre **2 y 10**. Por defecto **3**. |
| ¿Puedo renombrar, añadir o eliminar stages? | Sí. Los tres por defecto son solo el punto de partida. |
| ¿Qué hace la operación *Deploy*? | Clona el contenido del stage origen al stage destino. |
| Git vs Deployment Pipelines en una frase | Git = versionado de código. DP = promoción entre entornos. Complementarios. |

### Item pairing

| Pregunta | Respuesta |
|---|---|
| ¿Qué es el pairing? | Asociación de un ítem con su equivalente en el stage adyacente. |
| ¿Cuándo se empareja un ítem? | Al asignar workspace a un stage, o en un clean deploy. |
| Ítems emparejados al desplegar → | Se **sobrescriben**. |
| Ítems NO emparejados al desplegar → | Se **duplican** (aunque coincidan nombre, tipo y carpeta). |
| ¿El pairing depende del nombre? | **No.** Ítems emparejados pueden tener nombres distintos. |
| Ítem añadido tras asignar el workspace a la pipeline → | **No** se empareja automáticamente. |

### Deployment rules

| Pregunta | Respuesta |
|---|---|
| ¿Dónde se define una deployment rule? | Siempre en el **stage destino**. |
| ¿Cuántos tipos de deployment rule hay? | Tres: data source, parameter, default lakehouse. |
| Data source rule → ¿qué cambia? | La **ubicación** del origen (NO el tipo de origen). |
| Data source rule → ¿a qué ítems aplica? | Semantic models, dataflows gen1, paginated reports, mirrored DB. |
| Parameter rule → ¿qué cambia? | El valor de un parámetro (semantic models, dataflows gen1). |
| Default lakehouse rule → ¿a qué aplica? | **Solo a notebooks.** |
| ¿Puede una data source rule cambiar de SQL a Oracle? | **No.** Solo cambia ubicación, no tipo de origen. |

### Trampa fina (la del simulacro)

| Pregunta | Respuesta |
|---|---|
| ¿Soportan los Data Pipelines deployment rules para conexiones? | **No.** |
| ¿Cómo parametrizo la conexión de un Data Pipeline entre stages? | Con una **Variable Library**. |
| Deployment rule vs Variable Library | Rule = override en el **deploy**. Variable Library = config de **runtime**. |

### Automatización y fechas

| Pregunta | Respuesta |
|---|---|
| ¿Qué API automatiza la promoción entre stages? | **Deployment Pipelines REST APIs.** |
| ¿Qué API automatiza commit/update contra Git? | **Fabric Git REST APIs** (distintas de las anteriores). |
| Dato de fecha: semantic models y deployment pipelines | Desde el **12 feb 2026** se retira el soporte para semantic models sin Enhanced Metadata. |

📎 *Fuente: Introduction to deployment pipelines — https://learn.microsoft.com/en-us/fabric/cicd/deployment-pipelines/intro-to-deployment-pipelines · Create deployment rules — https://learn.microsoft.com/en-us/fabric/cicd/deployment-pipelines/create-rules*

> ⚠️ **Tarjetas-trampa prioritarias** (las que más separan aprobar de quedarse cerca): data source rule (ubicación≠tipo), default lakehouse rule = solo notebooks, Data Pipelines no soportan deployment rules → Variable Library, y Deployment Pipelines REST API ≠ Git REST API para promocionar.

---

## 🗂️ CONTROL DE VERSIONES — Git integration
*Sesión 14/06/2026 · Dominio 1.2 — Implement lifecycle management (Semana 1, Días 1–2)*

### Conexión, requisitos y ramas

| Pregunta | Respuesta |
|---|---|
| ¿A qué nivel funciona Git integration? | A nivel de **workspace** (la unidad de versionado). |
| Regla de oro de la conexión | **1 workspace ↔ 1 branch** a la vez (y a una sola carpeta). |
| Proveedores de Git soportados | **Azure DevOps, GitHub y GitHub Enterprise**, todos **solo cloud**. (Ni GitLab, ni Bitbucket, ni on-premises.) |
| Requisitos para habilitar Git integration | **Fabric capacity** + **tenant switches** habilitados + rol **Workspace Admin** para conectar. |
| Workspace y repo en regiones distintas → ¿requisito? | El **tenant admin** debe habilitar **cross-geo exports**. |
| ¿Qué resuelve **Branch out**? | Crea un **nuevo workspace + feature branch** para trabajo aislado en paralelo (sortea el límite 1↔1). |
| ¿Cómo se integra el trabajo de un feature branch en `main`? | Con **pull request / merge en Git** (Azure DevOps). Después, cada uno hace **Update** para sincronizar su workspace. **Update NO fusiona ramas.** |

### Sincronización: commit, update y conflictos

| Pregunta | Respuesta |
|---|---|
| Commit vs Update en Fabric | **Commit = push** (workspace → repo) · **Update = pull** (repo → workspace). |
| Estados del panel de control de código fuente | **Synced · Uncommitted changes · Incoming/Update available · Conflict.** |
| Límite de tamaño por commit | **50 MB** combinados por commit. |
| Cambios en workspace **y** en branch sobre el **mismo ítem** → ¿qué pasa al hacer Update? | **Conflicto** → el **Update queda bloqueado** hasta resolverlo. |
| ¿Cómo resuelves un conflicto? | **Update all** y por ítem: *Accept incoming* (pierdes tu versión) o *Keep current* (queda uncommitted). Alternativa: **checkout de nueva rama** + PR. |

### Ítems: qué se soporta y qué se versiona

| Pregunta | Respuesta |
|---|---|
| ¿Qué pasa con un ítem **no soportado** al conectar? | Se **ignora**: no se sincroniza **ni se borra**; aparece en el panel pero no puedes commitearlo. La conexión **no falla**. |
| ¿Los ítems de **Real-Time Intelligence** soportan Git? *(corrección a apuntes antiguos)* | **Sí**: Eventhouse, KQL Database, KQL Queryset, Eventstream, Real-Time Dashboard. |
| ¿Los **Data Pipelines** soportan Git? *(corrección)* | **Sí**, actualmente sí. (El "NO pipelines" de apuntes viejos está obsoleto.) |
| ¿Git versiona los **datos** de las tablas? | **No.** Versiona la **definición** del ítem (código/estructura/esquema). Los datos viven en **OneLake**. |

### Automatización y distinción

| Pregunta | Respuesta |
|---|---|
| Automatizar connect/commit/update sin la interfaz | **Fabric Git REST APIs** (para CI/CD: Azure DevOps Pipelines, GitHub Actions). Interfaz = manual; REST API = automatización. |
| Git Integration vs Deployment Pipelines | Git = **versionar** (historial/ramas/backup) · DP = **promocionar** (Dev→Test→Prod). **Complementarios**, se usan juntos. |

📎 *Fuente: Introduction to Git integration — https://learn.microsoft.com/en-us/fabric/cicd/git-integration/intro-to-git-integration · Resolve conflicts — https://learn.microsoft.com/en-us/fabric/cicd/git-integration/conflict-resolution · Git integration process — https://learn.microsoft.com/en-us/fabric/cicd/git-integration/git-integration-process*

> ⚠️ **Tarjetas-trampa prioritarias**: 1 workspace ↔ 1 branch (no varias ramas a la vez); **Pipelines y RTI SÍ soportan Git** (apuntes viejos decían que no); Git versiona **definición, no datos**; conflicto = **Update bloqueado**; integrar feature → main = **PR/merge en Git** (no "Update"); Git ≠ Deployment Pipelines.

---

## 🗂️ ADMINISTRACIÓN DE FABRIC (roles, dominios, capacity, OneLake security)
*Sesión 01/06/2026 · Dominio 1.1 / 1.3 — Workspace settings, seguridad y governance*

### Jerarquía y roles

| Pregunta | Respuesta |
|---|---|
| ¿Quién configura las **tenant settings** (ej. habilitar Git para toda la organización)? | El **Fabric (tenant) Admin**, desde el **Admin Portal**. Ámbito: toda la organización. |
| Jerarquía de administración y sus ámbitos | **Tenant** (Admin Portal / Fabric admin) ⊃ **Capacity** (CUs / Capacity admin) ⊃ **Workspace** (roles e ítems / Workspace admin). Tres administradores distintos. |
| Orden de los 4 roles de workspace y capacidad incremental | **Viewer** (ver) < **Contributor** (ver + editar) < **Member** (ver + editar + compartir) < **Admin** (ver + editar + compartir + gestionar permisos/settings). |
| ¿Rol mínimo para **compartir / reshare** contenido? | **Member** (Contributor crea/edita pero **no** comparte). |
| ¿Puede un **Member** añadir usuarios al workspace? | **Sí**, con roles **≤ Member** (Member/Contributor/Viewer); **no** puede añadir Admins. El Admin sí puede añadir cualquier rol. |
| ¿Puede un **Contributor** añadir miembros? | **No.** Gestionar accesos = solo **Admin y Member**. |

### Workspace settings y dominios

| Pregunta | Respuesta |
|---|---|
| ¿Cuántos dominios por workspace? | **Uno solo.** Un dominio agrupa workspaces lógicamente (lo gestiona un Domain admin). |
| **Starter Pool** vs **custom Spark pool** | Starter = clúster **pre-calentado**, sesión arranca en segundos → interactivo/dev. Custom = **sizing a medida** (nodos, min-máx, autoescalado) → producción/cargas específicas, pero arranca "en frío". |

### Seguridad de datos y governance

| Pregunta | Respuesta |
|---|---|
| ¿Dónde se definen **RLS/CLS/OLS** de forma unificada y multi-motor? | En **OneLake security** ("Manage OneLake security"): roles **RBAC por ítem** (ámbito All data / Selected data), con enforcement consistente en **Spark, SQL endpoint y Power BI Direct Lake**. |
| **RLS vs CLS vs OLS** | **RLS** filtra **filas**; **CLS** oculta **columnas**; **OLS** oculta **objetos enteros** (tablas/vistas). |
| ¿Dónde se configura RLS "clásica" en un Lakehouse? | En los **predicados T-SQL del SQL Analytics Endpoint** (vía válida, sobre todo en Warehouse). Para enforcement multi-motor → OneLake security. |
| ¿**Dynamic Data Masking** sustituye a RLS? | **No.** DDM enmascara **valores de columnas** a nivel de motor (Warehouse/SQL endpoint) para quien no tiene `UNMASK`; es **ofuscación, no barrera fuerte**. Complementario a RLS (filas). |
| ¿Quién puede marcar un ítem como **"Certified"** (endorsement)? | Solo usuarios **autorizados por el Fabric admin** (definido en tenant settings). **"Promoted"** lo puede hacer cualquiera con permiso de escritura. |

### Monitorización de capacidad

| Pregunta | Respuesta |
|---|---|
| **Capacity Metrics App** vs **Monitoring Hub** | Capacity Metrics App = **consumo de CUs**, throttling/overload (Capacity admin). Monitoring Hub = **ejecuciones/jobs** (pipelines/notebooks) y fallos puntuales. |

📎 *Fuente: Roles in workspaces — https://learn.microsoft.com/en-us/fabric/get-started/roles-workspaces · OneLake security — https://learn.microsoft.com/en-us/fabric/onelake/security/data-access-control-model · Fabric admin overview — https://learn.microsoft.com/en-us/fabric/admin/microsoft-fabric-admin*

> ⚠️ **Tarjetas-trampa prioritarias**: Member SÍ gestiona membresías (≤ Member); compartir = Member (no Contributor); RLS/CLS/OLS unificados en OneLake security con enforcement multi-motor; CLS (columna) ≠ OLS (objeto); "Certified" solo lo autoriza el Fabric admin; CUs → Capacity Metrics App, jobs fallidos → Monitoring Hub.

---

## 🗂️ ADMINISTRACIÓN DE FABRIC — Capacity/CUs y Workspace monitoring (ampliación)
*Sesión 02/06/2026 · Dominio 1.1 / 1.3 — Capacity y workspace logging (flecos rematados de la Semana 1)*

### Capacity y CUs

| Pregunta | Respuesta |
|---|---|
| ¿Qué es un **CU (Capacity Unit)**? | La unidad de medida del cómputo en Fabric. Todo (Spark, queries, pipelines, refresh) consume CUs de una capacidad compartida. |
| ¿Qué SKUs existen y cómo mapean las antiguas P de Power BI? | SKUs **F**: F2, F4, F8, F16, F32, **F64**, F128 … F2048. Las P mapean a F: **P1 ≈ F64**, P2 ≈ F128, P3 ≈ F256. |
| ¿Qué hace el **smoothing**? | Reparte el consumo a lo largo del tiempo en vez de penalizar el pico puntual. |
| ¿Qué es el **bursting**? | Permite usar temporalmente más cómputo del contratado para acelerar trabajos. |
| ¿En qué **orden** aplica Fabric el throttling al abusar de capacidad futura? | 1) Retardo en interactivas → 2) Rechazo de interactivas → 3) Rechazo de background. (La secuencia es lo que cae; los minutos exactos no.) |
| ¿Para qué sirve **Pause / Resume**? | Detener la facturación de cómputo de una F SKU para ahorrar coste; se reanuda al necesitarla. |
| ¿Qué desbloquea el umbral **F64+**? | Consumo de Power BI sin licencia Pro para consumidores, Copilot y otras funciones premium. |
| ¿Capacity Admin = Workspace Admin? | No. Roles distintos: el de capacidad gestiona la capacidad; el de workspace, su workspace. |
| ¿Dónde se monitoriza el **consumo de CUs**? | En la **Microsoft Fabric Capacity Metrics App**. |
| Ante un pico de consumo, ¿Fabric rechaza el trabajo de inmediato? | No. Primero **smoothing + bursting**; el rechazo (throttling) solo si se abusa de capacidad futura. |

### Workspace logging / monitoring

| Pregunta | Respuesta |
|---|---|
| ¿Qué recopila **Workspace monitoring**? | Logs y métricas operacionales de los ítems del workspace para diagnosticar rendimiento y errores. |
| ¿Quién lo activa y dónde? | El **admin del workspace**, en *Workspace settings → Monitoring*. |
| Al activarlo, ¿qué crea Fabric y cómo se consultan los logs? | Crea automáticamente una **base de datos de monitorización (KQL)** en el workspace; los logs se consultan con **KQL**. |
| Distingue **Monitoring Hub** vs **Capacity Metrics App** vs **Workspace monitoring** | Monitoring Hub = ejecuciones (pipelines/notebooks/dataflows). Capacity Metrics App = consumo de CUs. Workspace monitoring = logs operacionales detallados por workspace, en KQL. |
| ¿Estado de madurez de la función? | Ha estado en **preview**; su alcance (qué ítems generan logs) se amplía con el tiempo → consultar doc oficial. |

📎 *Fuentes: Fabric throttling — https://learn.microsoft.com/en-us/fabric/enterprise/throttling · Workspace monitoring overview — https://learn.microsoft.com/en-us/fabric/fundamentals/workspace-monitoring-overview*

> ⚠️ **Tarjetas-trampa prioritarias**: la SECUENCIA del throttling (retardo → rechazo interactivas → rechazo background); P1 ≈ F64; smoothing/bursting absorben picos (no rechazan); no confundir Workspace monitoring (logs KQL) con Monitoring Hub (ejecuciones) ni con Capacity Metrics App (CUs).

---

## 🗂️ ADMINISTRACIÓN DE FABRIC — Domains, Item permissions y OneLake security avanzado (ampliación)
*Sesión 05/06/2026 · Semana 2 días 5-7 — Fabric Administration avanzado*

### Dominios

| Pregunta | Respuesta |
|---|---|
| ¿Qué es un dominio en Fabric? | Agrupación lógica de workspaces por área de negocio. Facilita gobernanza federada y descubrimiento en el OneLake catalog. |
| ¿Cuántos dominios puede tener un workspace? | Solo uno a la vez. |
| ¿Puede un workspace pertenecer a un subdominio y al dominio padre simultáneamente? | No. Se asigna a uno solo. |
| ¿Quién puede crear dominios? | Solo el Fabric admin. |
| ¿Qué puede hacer el Domain admin que el Domain contributor NO puede? | Acceder al admin portal (pestaña Domains) y gestionar settings del dominio. |
| ⚠️ ¿Puede el Domain admin eliminar o renombrar un dominio? | No. Solo el Fabric admin puede eliminar o renombrar. |
| ¿Desde dónde asigna workspaces el Domain contributor? | Desde Workspace settings (no desde el admin portal). |
| ⚠️ ¿Qué condición debe cumplir el Domain contributor para asignar un workspace? | Debe ser Workspace admin (rol Admin) de ese workspace concreto. |
| ¿Qué es el default domain? | Dominio que se asigna automáticamente a workspaces sin asignación de los usuarios/grupos configurados. |
| ⚠️ ¿El default domain sobreescribe una asignación de dominio existente? | No. Solo actúa sobre workspaces sin dominio asignado. |
| ¿Qué son los subdomains? | Nivel adicional de agrupación bajo un dominio. No tienen domain admins propios; heredan los del dominio padre. |
| ¿Qué es domain settings delegation? | Capacidad de delegar ciertos tenant settings al nivel de dominio para que cada unidad de negocio los configure. |

### Item permissions

| Pregunta | Respuesta |
|---|---|
| ⚠️ ¿El rol Viewer en un workspace tiene acceso a datos del Lakehouse por defecto? | No. Tiene permiso Read (no ReadAll) → no entra en DefaultReader → deny-by-default. |
| ¿Qué permiso de ítem activa el DefaultReader role automáticamente? | ReadAll (no el rol Viewer del workspace). |
| ¿Qué permiso de ítem activa el DefaultReadWriter role? | Write. |
| ⚠️ ¿Qué pasa si asignas ReadWrite de OneLake security a un Contributor? | No tiene efecto. Admin/Member/Contributor ya tienen Write implícito que sobreescribe OneLake security. |

### OneLake Security (RBAC)

| Pregunta | Respuesta |
|---|---|
| ¿Qué modelo de acceso usa OneLake security? | Deny-by-default: sin acceso hasta que se conceda explícitamente mediante un rol. |
| ¿Qué tipos de permiso existen en OneLake security? | Read (ver datos y metadatos) y ReadWrite (leer y escribir). |
| ¿Qué ítems de Fabric soporta actualmente OneLake security? | Lakehouse (Read + ReadWrite), Mirrored Databases (Read), Azure Databricks Mirrored Catalog (Read). |
| ¿Qué motores de Fabric aplican RLS/CLS con OneLake security? | Lakehouse, Spark notebooks, SQL Analytics Endpoint, Semantic models Direct Lake. |
| ⚠️ ¿Eventhouse aplica RLS/CLS de OneLake security? | No. Estado: Planned. Si hay RLS activo, el acceso desde Eventhouse se bloquea. |
| ¿Cómo heredan los permisos de OneLake security en carpetas? | Se heredan a toda la jerarquía hija. Si das acceso a una subcarpeta, el usuario puede hacer traversal de los padres (solo listing, no acceso a otros archivos). |
| Para RLS que aplique igual en Spark, SQL endpoint y Direct Lake, ¿qué solución usas? | OneLake security con RLS a nivel de ítem (no solo SQL endpoint). |
| ⚠️ ReadAll vs custom OneLake role: ¿cuándo uso cada uno? | ReadAll activa DefaultReader = acceso a TODAS las tablas. Para acceso granular a tabla/carpeta específica → custom OneLake security role con Read sobre esa carpeta. |
| ¿Qué ocurre con un Viewer que tiene ReadWrite de OneLake sobre una carpeta? | Puede leer y escribir en esa carpeta vía Spark, OneLake file explorer o APIs. No desde la UI del Lakehouse. |

📎 *Fuente: OneLake security — https://learn.microsoft.com/en-us/fabric/onelake/security/data-access-control-model · Fabric domains — https://learn.microsoft.com/en-us/fabric/governance/domains*

> ⚠️ **Tarjetas-trampa prioritarias**: Viewer ≠ ReadAll (DefaultReader va a ReadAll, no a Viewer); Domain admin no puede eliminar/renombrar dominios; default domain nunca sobreescribe; Eventhouse no soporta RLS/CLS (Planned); ReadAll = todo el ítem, custom role = acceso granular; Domain contributor debe ser Workspace admin del workspace que asigna.

---

## 🗂️ REAL-TIME INTELLIGENCE — Arquitectura RTI
*Sesión 02/06/2026 · Semana 2 días 1-2 — Real-Time Intelligence*

| Pregunta | Respuesta |
|---|---|
| ¿Qué es el Eventhouse? | Contenedor lógico que aloja una o varias KQL Databases en Fabric. |
| ¿Qué es una KQL Database? | El objeto de almacenamiento dentro del Eventhouse donde viven tablas, políticas y datos. |
| ¿Qué modo de ingestion usa una KQL Database por defecto? | **Batch ingestion** (latencia en minutos). El streaming ingestion se activa explícitamente. |
| ¿Cuál es el tipo de almacenamiento RTI con mayor rendimiento? | Native tables — datos almacenados directamente en el Eventhouse. |
| ¿Qué aporta un accelerated shortcut frente a un non-accelerated? | **Hot cache** — acelera las queries sin mover los datos del origen. |
| ¿Los shortcuts mueven los datos al Eventhouse? | No. Son punteros virtuales. Los datos permanecen en el origen. |
| ¿Cuándo usas Eventstream en vez de Spark Structured Streaming? | Sin código, transformaciones simples: filtros, routing condicional, agregaciones básicas. |
| ¿Cuándo usas Spark Structured Streaming en vez de Eventstream? | Lógica Python compleja, joins avanzados o modelos ML sobre el stream. |
| ¿Qué es el Real-Time hub? | Catálogo centralizado del tenant para descubrir y gestionar streams disponibles. |
| Ordena de mayor a menor rendimiento los 4 tipos de almacenamiento RTI | Native tables → Accelerated shortcut → Mirrored tables → Non-accelerated shortcut |
| ¿Diferencia entre Mirrored tables y Native tables? | Native = datos ingeridos directamente en el Eventhouse. Mirrored = réplica de otra fuente Fabric. |
| ¿Qué fuentes soporta Eventstream de forma nativa? | Event Hubs, IoT Hub, Apache Kafka, Custom endpoint, Real-Time hub, Sample data. |
| ¿Qué destinos soporta Eventstream de forma nativa? | KQL Database, Lakehouse, Fabric Activator, Power BI, otro Eventstream, Custom endpoint. |
| Para detectar alertas en tiempo real, ¿qué combinación usar? | **Eventstream** (captura y filtra) + **Fabric Activator** (dispara la acción/alerta). |
| ¿Cuándo usar accelerated shortcut vs non-accelerated? | Consultas frecuentes → accelerated (hot cache). Consultas esporádicas → non-accelerated. |
| ¿Dónde se consultan los logs operacionales de un workspace? | En la **KQL Database creada por Workspace monitoring** — no en el Monitoring Hub (que es para ejecuciones de pipelines/notebooks). |

📎 *Fuente: Real-Time Intelligence overview — https://learn.microsoft.com/en-us/fabric/real-time-intelligence/overview · Eventhouse — https://learn.microsoft.com/en-us/fabric/real-time-intelligence/eventhouse · Eventstream overview — https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/overview*

> ⚠️ **Tarjetas-trampa prioritarias**: batch por defecto en KQL Database (streaming = explícito); Native tables ≠ accelerated shortcuts (native = ingesta directa; shortcuts = datos externos sin mover); Eventstream + Activator juntos para captura + alerta (no solo Activator); Workspace monitoring (KQL) ≠ Monitoring Hub.

---

## 🗂️ KQL — Kusto Query Language en Fabric
*Sesión 05/06/2026 · Semana 2 días 3-4 — Real-Time Intelligence*

### Estructura y objetos del Eventhouse

| Pregunta | Respuesta |
|---|---|
| ¿Qué objetos puede contener una KQL Database? | Tablas (native, mirrored, shortcuts), materialized views, stored functions y queryset. |
| ¿Qué es un **database shortcut** en Eventhouse? | Puntero virtual a una KQL Database externa (otro Eventhouse o Azure Data Explorer). Permite consultar datos externos como si fueran locales sin moverlos. |
| ¿Qué es **OneLake availability** en una KQL table? | Opción que hace la tabla accesible desde Power BI, Lakehouse y Warehouse sin copiar datos. |

### Sintaxis y operadores clave

| Pregunta | Respuesta |
|---|---|
| ¿KQL es case-sensitive? | **Sí, completamente.** Tablas, columnas, funciones, keywords y valores string distinguen mayúsculas. `TaxiTrips` ≠ `taxitrips`. |
| ¿Cómo se inicia una query KQL? | Con el **nombre de la tabla** directamente — sin `FROM` ni `SELECT *`. Todo lo demás se encadena con `|`. |
| Diferencia entre `project` y `extend` | `project` **selecciona** columnas y **elimina el resto**. `extend` **añade** una columna calculada sin eliminar ninguna. |
| ¿Qué hace `summarize`? | Agrupa y agrega datos. Equivale a `GROUP BY` en SQL. |
| ¿Qué hace `top N by col`? | Devuelve los N primeros registros ordenados por `col`. |
| ¿Diferencia entre `take` y `top`? | `take` devuelve N filas **sin orden garantizado** (exploración rápida). `top` ordena y devuelve los N primeros. |
| ¿Qué hace `join` sin especificar `kind=`? | Usa `innerunique` por defecto — no `inner`. **Siempre especificar el tipo.** |
| En un join, ¿qué tabla va primero? | La tabla **más pequeña** — reduce drásticamente las filas a procesar. |

### Funciones de tiempo

| Pregunta | Respuesta |
|---|---|
| ¿Qué hace `ago(1h)`? | Devuelve el timestamp de hace 1 hora. Formato compacto obligatorio: `1s`, `1m`, `1h`, `1d`. `ago(1 hour)` es error de sintaxis. |
| ¿Dónde va `bin()` en una query? | **Siempre dentro del `by` de un `summarize`**. Nunca en `where`. |
| Sintaxis correcta de `bin()` | `bin(columna, intervalo)` — p.ej. `bin(Timestamp, 15m)`. `bin(6h, 15m)` es incorrecto. |
| ¿Qué función KQL equivale a una tumbling window? | `summarize count() by bin(Timestamp, 5m)` — `bin()` dentro de `summarize by`. No existe `tumbling()` ni `window()` en KQL. |

### Optimización de queries

| Pregunta | Respuesta |
|---|---|
| ¿Cuál es el orden óptimo en un pipeline KQL? | **Filtro temporal** (`where Timestamp > ago(...)`) primero → luego otros `where` → luego `project` → luego `summarize`. |
| ¿Por qué el filtro temporal debe ir primero? | Porque elimina la mayor cantidad de datos de una vez, reduciendo el trabajo de todos los operadores siguientes. |
| ¿Por qué poner `project` pronto en el pipeline? | Reduce el número de columnas que procesa el resto de la query — especialmente importante en tablas anchas. |

### Materialized views y stored functions

| Pregunta | Respuesta |
|---|---|
| ¿Qué es una **materialized view**? | Agregación **precomputada** que se actualiza automáticamente al llegar nuevos datos. Tiene parte materializada + delta que se consolidan al consultar. |
| ¿Cuándo usar una materialized view? | Dashboards y reports repetitivos sobre datos de streaming masivos — evita ejecutar la query pesada desde cero cada vez. |
| Comando para crear una materialized view | `.create materialized-view NombreView on table NombreTabla { ... }` — el cuerpo contiene un `summarize`. |
| ¿Qué es una **stored function**? | Query KQL reutilizable y parametrizable. **No almacena resultados** — ejecuta la query completa cada vez que se llama. |
| Diferencia clave: materialized view vs stored function | Mat. view: **almacena y precomputa**, auto-actualizada. Stored function: **no almacena nada**, ejecuta en el momento. |
| Comando para crear una stored function | `.create-or-alter function NombreFuncion(param:tipo) { ... }` |
| ¿Cómo se llama una stored function? | Como si fuera una tabla: `NombreFuncion(valor)` y se encadenan operadores con `|`. |

### Ingestion y políticas

| Pregunta | Respuesta |
|---|---|
| ¿Qué modo de ingestion usa KQL Database por defecto? | **Batch ingestion** — latencia de minutos. Streaming ingestion hay que activarlo explícitamente. |
| ¿Cuándo usar streaming ingestion? | Cuando la latencia requerida es de **segundos** (p.ej. operaciones que actúan sobre eventos recientes). |
| ¿Qué controla la **retention policy**? | Cuánto tiempo se conservan los datos (`SoftDeletePeriod`). Comando: `.alter table T policy retention`. |
| ¿Qué controla la **caching policy**? | Qué datos están en **hot cache (SSD)** para queries rápidas. Comando: `.alter table T policy caching hot = 7d`. |
| Diferencia entre retention y caching policy | **Retention** = cuánto tiempo se guardan los datos. **Caching** = qué período está en SSD (hot). Son independientes. |
| ¿Pueden coexistir datos en cold storage dentro del período de retention? | **Sí.** Fuera del hot cache pero dentro del retention period → disponibles para queries, pero más lentos. |
| ¿Qué controla la **ingestion batching policy**? | Cómo se agrupan los lotes: tamaño máximo, tiempo máximo, número de ítems. |

### Trampas de examen KQL

| Pregunta | Respuesta |
|---|---|
| `bin(Timestamp, 15m)` vs `bin(6h, 15m)` | Solo `bin(columna, intervalo)` es válido. `bin(6h, 15m)` no existe. |
| `groupBy` en KQL | **No existe.** El agrupamiento va en `by` dentro de `summarize`: `summarize count() by bin(Timestamp, 15m), DeviceId`. |
| Caching policy = 30d, ¿qué pasa con los datos de los últimos 31 días? | Los últimos 30 días en **hot cache (SSD)**. El día 31 (y más antiguos) en **cold storage** — disponibles pero más lentos. |

📎 *Fuente: Query data in a KQL database — https://learn.microsoft.com/en-us/training/modules/query-data-kql-database-microsoft-fabric/ · KQL overview — https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/*

> ⚠️ **Tarjetas-trampa prioritarias**: `bin()` siempre `(columna, intervalo)` y dentro de `summarize by`; mat. view precomputa (almacena), stored function no almacena; streaming ingestion = explícito (batch = defecto); caching policy define **hot cache**, no cold; KQL es **completamente case-sensitive**.

---

## 🗂️ MONITORING — Errores y Optimización en Fabric
*Sesión 06/06/2026 · Semana 3, Días 1-3 — Errores RTI, Lakehouse, Spark y Warehouse performance*

### Bloque 1: Errores en Eventstreams y Eventhouses

| Pregunta | Respuesta |
|---|---|
| ¿Dónde se diagnostican errores en un Eventstream? | En el editor del Eventstream → pestaña **Runtime logs** del nodo afectado |
| ¿Qué tres niveles de severidad tienen los Runtime logs de Eventstream? | Warning, Error, Information |
| ¿Qué comando KQL usas para ver fallos de ingestion en un Eventhouse? | `.show ingestion failures` |
| RT logs no muestran error pero los datos no llegan a la tabla KQL. ¿Qué haces? | Ejecutar `.show ingestion failures` en la KQL Database — el fallo está en la ingestion, no en el flujo |
| ¿Están los errores de Eventstream en el Monitoring Hub? | **No.** Solo en el editor del Eventstream (Runtime logs / Data Insights por nodo) |
| Tres causas típicas de ingestion failures en Eventhouse | Esquema incorrecto, formato de datos inválido, permisos insuficientes sobre la tabla de destino |

### Bloque 2: Optimización de Lakehouse (OPTIMIZE, VACUUM, V-Order)

| Pregunta | Respuesta |
|---|---|
| ¿Qué hace el comando OPTIMIZE? | Compacta ficheros Parquet pequeños en ficheros más grandes para mejorar el rendimiento de lectura |
| ¿Desde dónde NO puedes ejecutar OPTIMIZE? | Desde el SQL Analytics Endpoint ni el editor SQL del Warehouse — solo soportan T-SQL |
| ¿Desde dónde SÍ puedes ejecutar OPTIMIZE? | Notebooks Spark, Spark Job Definitions, Lakehouse Maintenance UI, Lakehouse Maintenance activity en pipelines |
| ¿Qué hace VACUUM? | Elimina ficheros huérfanos que el log de Delta ya no referencia |
| ¿Cuál es la retención por defecto de VACUUM? | **7 días** — se puede bajar pero rompe el time travel y puede causar errores en lectores/escritores concurrentes |
| ¿Qué pasa si ejecutas `VACUUM tabla RETAIN 48 HOURS`? | No falla con error, pero **rompe el time travel de Delta** y puede causar errores en lectores/escritores concurrentes |
| ¿Qué es V-Order? | Optimización en tiempo de **escritura** que aplica sorting, encoding y compresión compatible con VertiPaq a los ficheros Parquet |
| Impacto de V-Order en Power BI Direct Lake | **+40-60%** en queries cold-cache |
| Impacto de V-Order en SQL analytics endpoint / Warehouse | **~+10%** en rendimiento de lectura |
| Impacto de V-Order en Spark | **Sin beneficio** en lectura; **+15-33% overhead** en escritura |
| ¿Está V-Order activado por defecto en workspaces nuevos de Fabric? | **No.** Hay que activarlo explícitamente (`spark.conf.set('spark.sql.parquet.vorder.default', 'true')`) |
| Diferencia entre V-Order y Z-Order | V-Order: compresión VertiPaq para Power BI Direct Lake y SQL endpoint. Z-Order: data skipping para filtros selectivos por columna. Se pueden combinar. |
| ¿Cuándo NO deberías usar V-Order? | En tablas bronze con alta frecuencia de escritura cuyo consumidor sea solo Spark — penaliza la escritura sin beneficio en lectura |
| Sintaxis para OPTIMIZE con V-Order | `OPTIMIZE schema_name.table_name VORDER` |
| Sintaxis para OPTIMIZE con Z-Order | `OPTIMIZE schema_name.table_name ZORDER BY (col1, col2)` |

### Bloque 3: Spark Optimization y diagnóstico

| Pregunta | Respuesta |
|---|---|
| Primer paso para diagnosticar un Spark job fallido | **Monitoring Hub** → filtrar por Failed → abrir detalle de la ejecución |
| ¿Qué buscar en los Driver logs para diagnosticar un fallo Spark? | Palabras clave: ERROR, Exception, out-of-memory (OOM) |
| ¿Qué detecta automáticamente el Spark Advisor? | Data skew, mal uso de caché y patrones de código erróneos. Categorías: Info, Warning, Error |
| Un Spark job completó pero Spark Advisor muestra un Warning. ¿Qué haces? | **Investigarlo.** Un Warning de skew o caché suele convertirse en fallo cuando crezca el volumen de datos |
| ¿Para qué sirve Run Series? | Ver la tendencia de duración de un notebook a lo largo del tiempo y detectar en qué momento empezó una regresión |
| ¿Cómo accedes a Run Series? | Monitoring Hub → notebook → Historical Runs → seleccionar una ejecución → Monitor Run Series |
| Job tarda más de lo normal pero no falla. ¿Qué herramienta usas? | **Run Series** (tendencia histórica) — los logs son para fallos puntuales, no para regresiones |
| ¿Qué requisito de versión/estado tiene Run Series y el análisis de anomalías? | **Spark 3.4+** y **solo aplicaciones completadas** (no en curso) |
| ¿Qué muestra la pestaña **Jobs** del detalle de la app Spark? | Job ID, Status, Stages, Tasks, Duration, Processed/Data read/Data written y snippet de código. (≠ **Item snapshots**, que muestra el código y parámetros en el momento de ejecución, no las métricas) |
| Discriminador Jobs vs Item snapshots | "Métricas de ejecución (stages/tasks/data read)" → **Jobs**. "Código y parámetros tal como se ejecutaron" → **Item snapshots** |
| Aviso del Advisor sobre `randomSplit()` — ¿qué recomienda? | **Cachear el DataFrame** (o reparticionar por columna / aplicar `groupBy`) antes de usarlo, para evitar resultados inconsistentes |
| Advisor avisa de **fallback a JVM-based Spark** — ¿qué significa? | El Native Execution Engine no pudo ejecutar algún operador → revisa el plan por operadores/tipos no soportados y verifica `spark.native.enabled`. (No confundir con el patrón de caching de `randomSplit`) |
| ¿Qué ventaja aporta High Concurrency mode? | Comparte una sesión Spark única entre notebooks con mismo Lakehouse + entorno + configuración Spark, eliminando overhead de arranque |
| Jerarquía de configuración Spark (mayor a menor prioridad) | Session level (`%%configure`) → Environment level → Workspace defaults |
| Causa típica de Driver OOM en Spark | `collect()`, `toPandas()`, `countByKey()` — trayendo demasiados datos al driver |
| Causa típica de Data Skew en Spark | Gran diferencia entre tiempo mediano y máximo de tarea. Detectable con Spark Advisor y Jobs tab |

### Bloque 4: Query Performance en Warehouse

| Pregunta | Respuesta |
|---|---|
| ¿Cómo gestiona Fabric Warehouse las estadísticas de columna? | Las crea y actualiza **automáticamente** cuando el Query Optimizer las necesita — no requieren `UPDATE STATISTICS` manual |
| ¿Para qué sirve Query Insights? | Ver histórico de queries completadas, fallidas y canceladas en el Warehouse |
| Vista de Query Insights para queries lentas históricas | `queryinsights.long_running_queries` |
| Vista de Query Insights para todo el histórico de queries | `queryinsights.exec_requests_history` |
| ¿Para qué sirven los DMVs `sys.dm_exec_*`? | Monitorizar queries activas en **tiempo real** — no tienen histórico |
| Te piden las 10 queries más lentas de la última semana. ¿Qué usas? | **Query Insights** → `queryinsights.long_running_queries` |
| Una query lleva 30 minutos corriendo ahora mismo. ¿Qué usas? | **`sys.dm_exec_requests`** (DMV — en tiempo real) |
| Diferencia clave entre Query Insights y DMVs | Query Insights = **histórico** (completadas/fallidas). DMVs = **en vivo** (activas ahora mismo) |

📎 *Fuentes: Monitor Eventstream — https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/monitor · Table maintenance and optimization — https://learn.microsoft.com/en-us/fabric/fundamentals/table-maintenance-optimization · Spark monitoring best practices — https://learn.microsoft.com/en-us/fabric/data-engineering/spark-monitoring-best-practices · Fabric Warehouse performance guidelines — https://learn.microsoft.com/en-us/fabric/data-warehouse/guidelines-warehouse-performance*

> ⚠️ **Tarjetas-trampa prioritarias**: OPTIMIZE solo desde Spark (no SQL endpoint); VACUUM <7d no falla pero rompe time travel; V-Order sin beneficio para Spark; errores Eventstream en RT logs, NO en Monitoring Hub; statistics en Warehouse son automáticas; Query Insights = histórico / DMVs = activo; Run Series para regresiones, Logs para fallos.

---

## 🗂️ BATCH INGESTION / LOADING PATTERNS
*Sesión 07/06/2026 · Dominio 2.1 — Design and implement loading patterns (Semana 4, adelanto)*

### Conceptos base

| Pregunta | Respuesta |
|---|---|
| ¿Qué es data ingestion vs data loading? | Ingestion = mover datos **crudos** del origen a un repositorio central. Loading = escribir los datos **transformados** en el destino final. |
| ¿En qué formato guardan Warehouse y Lakehouse en OneLake? | **Delta Parquet** (automático). |
| ¿Qué es el staging y para qué sirve? | Objetos temporales (tablas, SPs, funciones) como zona de transformación y **buffer** para reducir el impacto en rendimiento. |
| ¿Cuándo es obligatorio el staging? | Al cargar en **Warehouse con Dataflow Gen2** (siempre, antes de escribir al destino). |

### Full vs incremental

| Pregunta | Respuesta |
|---|---|
| Full load: ¿qué hace y cuándo se usa? | **Truncate + reload** de todas las tablas; pierde lo viejo, sin histórico, más simple. Para setup inicial o refresh completo. |
| Incremental load: ¿qué hace y cuándo se usa? | Actualiza solo los **cambios** desde la última carga; preserva histórico, más complejo. Para updates regulares (diario/horario). |
| ¿Todo incremental necesita algo previo? | Sí: **un full load inicial** que pobla la tabla por primera vez. |
| Mucho volumen + refresh nocturno, ¿full o incremental? | **Incremental** (solo el delta), tras el full inicial. Full sería caro de recargar entero cada noche. |

### Detección de cambios

| Pregunta | Respuesta |
|---|---|
| ¿Qué es el patrón watermark? | Guardar el último valor cargado (ej. `MAX(LastModifyTime)`) en una watermark table y copiar solo las filas más nuevas que ese valor. |
| ¿"Filtrar por columna de fecha > último valor" es CDC? | **No.** Eso es el patrón **watermark**. CDC es log-based y captura también **deletes**. |
| ¿Qué 3 mecanismos del origen detectan cambios además del watermark? | **CDC**, **Change Tracking** y **triggers** (features de SQL Server). |
| ¿Cuándo elegir CDC en vez de watermark? | Cuando necesitas capturar **deletes** o no hay una columna de fecha fiable en el origen. |

### Claves y SCD

| Pregunta | Respuesta |
|---|---|
| Business key vs surrogate key | Business key = del origen, con significado (product code, customer ID). Surrogate key = generado por el sistema, sin significado, da consistencia al integrar fuentes. |
| ¿Qué son las SCD? | Dimensiones que cambian lento e impredeciblemente (ej. dirección de cliente). |
| SCD Type 1 | **Sobrescribe**, no guarda histórico. |
| SCD Type 2 | Inserta **nuevo registro** por cambio, marca el anterior como expirado → **histórico completo** por natural key. (El más preguntado.) |
| SCD Type 3 | Guarda solo el **valor anterior** en una columna nueva. |
| Necesito el histórico completo de cambios de una dimensión, ¿qué SCD? | **Type 2** (Type 1 sobrescribe; Type 3 solo guarda el valor previo). |

### Orden de carga y herramientas

| Pregunta | Respuesta |
|---|---|
| ¿En qué orden se cargan dimensiones y hechos? | **Dimensiones primero, hechos después** (las dimensiones referenciadas deben existir antes). |
| ¿Cómo enlaza la fact table con las dimensiones al cargar? | Trae **business keys** → hace **lookup del surrogate key** (en SCD2, la versión vigente en la fecha del hecho). |
| Herramientas de carga en Fabric | **Copy job** (modo full/incremental), **Data Pipeline** (watermark + staging + SP/MERGE), **T-SQL** (MERGE), **Dataflow Gen2** (incremental refresh). |
| ⚠️ Dataflow Gen2 + incremental refresh: ¿qué desactivar? | **VACUUM** (interfiere con el incremental refresh). |
| ¿Cuál es la forma canónica de **orquestar** una carga incremental? | **Data Pipeline**: Lookup del watermark → Copy activity a tabla de **staging** → Stored Procedure con MERGE a la tabla final. (T-SQL en solitario no orquesta la extracción.) |

📎 *Fuentes: Load data into a Microsoft Fabric data warehouse — https://learn.microsoft.com/en-us/training/modules/load-data-into-microsoft-fabric-data-warehouse/ · Incremental copy tutorial — https://learn.microsoft.com/en-us/fabric/data-factory/tutorial-incremental-copy-data-warehouse-lakehouse*

> ⚠️ **Tarjetas-trampa prioritarias**: watermark ≠ CDC (watermark = filtro por fecha; CDC = log-based con deletes); orquestación de incremental = **Data Pipeline** (no T-SQL solo); SCD Type 2 = histórico / Type 1 sobrescribe / Type 3 solo valor anterior; staging **obligatorio** en Dataflow Gen2 → Warehouse; cargar **dimensiones antes que hechos**; todo incremental empieza con un full load.

---

## 🗂️ INGEST & TRANSFORM BATCH — Dominio 2.2
*Sesión 09/06/2026 · Dominio 2.2 — Ingest and transform batch data*

### Choose data store

| Pregunta | Respuesta |
|---|---|
| Spark para desarrollar → ¿qué store? | **Lakehouse**. |
| T-SQL + transacciones multi-tabla → ¿qué store? | **Warehouse**. |
| Dato no estructurado o "no lo sé" → ¿qué store? | **Lakehouse**. |
| Eventos / series temporales → ¿qué store? | **Eventhouse / KQL Database**. |
| ⚠️ SQL analytics endpoint del Lakehouse: ¿lee, escribe o ambos? | **Solo lectura** (consultar/servir tablas Delta y carpetas vía shortcuts). |
| ⚠️ Warehouse: ¿lee, escribe o ambos en Delta? | **Lee y escribe** (read/write, transacciones T-SQL). |
| Lenguaje por motor (Warehouse / Lakehouse / Dataflow / Eventhouse) | T-SQL / PySpark · Spark SQL / M (Power Query) / KQL. |

### Choose tool (ingesta y movimiento)

| Pregunta | Respuesta |
|---|---|
| Mover gran volumen multi-origen, sin código, programado | **Copy activity** (en pipeline). No transforma. |
| Transformar sin código antes de silver | **Dataflow Gen2** (Power Query / M). |
| Lógica compleja en Python, ML, SCD | **Notebook** (Spark / PySpark). |
| Eventos en tiempo real, reenvío sin gestionar horarios | **Eventstream**. |
| ¿Qué hace el Pipeline en sí? | **Orquestar**: encadenar actividades, dependencias, manejo de errores. |
| Analista de Power Query limpia una lookup sin código | **Dataflow Gen2**; si va a Warehouse, **staging obligatorio**. |

### Shortcuts y Mirroring

| Pregunta | Respuesta |
|---|---|
| Shortcut: ¿virtualiza o replica? ¿da tabla Delta? | **Virtualiza** (no replica); por defecto **NO** da tabla Delta. |
| ⚠️ Orígenes de shortcut | **ADLS Gen2, Amazon S3, GCP, Dataverse** (+ OneLake interno). |
| ⚠️ Error de acceso en shortcut a ADLS Gen2 → causa | **Credenciales/permisos del origen**, no falta de soporte. |
| ⚠️ ¿Un shortcut a una Azure SQL Database? | No. BD relacional → **mirroring** (shortcut = almacenamiento de archivos). |
| Mirroring: ¿virtualiza o replica? ¿formato? | **Replica continua** → tablas **Delta** en OneLake (+ SQL analytics endpoint). |
| Los **tres tipos** de mirroring | **Database**, **Metadata**, **Open**. |
| ¿Qué tipo de mirroring NO mueve el dato? | **Metadata** (sincroniza metadatos, usa shortcuts por debajo). |
| Caso Databricks Unity Catalog → ¿qué mirroring? | **Metadata mirroring** (soporta cross-tenant). |
| Orígenes de Database mirroring | **Azure SQL DB, Azure SQL MI, Snowflake, Cosmos DB**. |
| Shortcut vs Mirroring en una frase | Shortcut mantiene el dato en su sitio; mirroring lo replica. Ambos evitan ETL complejo. |

### Data quality

| Pregunta | Respuesta |
|---|---|
| Duplicados → estrategia | Deduplicar por **business key** (dropDuplicates / ROW_NUMBER + filtro / Remove duplicates). |
| Late-arriving fact (dimensión aún no existe) | **Inferred member**: placeholder en la **dimensión** con surrogate; la fact lo referencia; actualizar al llegar atributos. |

📎 *Fuentes: Decision guide — choose a data store / lakehouse vs warehouse / copy activity-dataflow-Eventstream-Spark — https://learn.microsoft.com/en-us/fabric/fundamentals/ · OneLake shortcuts — https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts · Mirroring overview — https://learn.microsoft.com/en-us/fabric/mirroring/overview*

> ⚠️ **Tarjetas-trampa prioritarias de esta sesión**: Warehouse escribe Delta vs SQL endpoint del Lakehouse solo lee; shortcut = almacenamiento de archivos (S3/ADLS Gen2/GCP/Dataverse) y Azure SQL DB = mirroring; shortcut virtualiza (no da Delta) vs mirroring replica a Delta; metadata mirroring no mueve el dato (Databricks Unity Catalog); Copy activity mueve pero no transforma. *(Nota: el patrón inferred member es concepto estándar de data engineering, no anclado a una página concreta del temario.)*

---

## 🗂️ ORCHESTRATION (Dominio 1.4 — Orchestrate processes)
*Sesión 11/06/2026 · Modos 1-7 · Simulacro 5/5 · Caso práctico 5,5/6*

### Las tres herramientas

| Pregunta | Respuesta |
|---|---|
| ¿Cuál es el rol del Data Pipeline? | **Orquestar** (el "pegamento"): encadenar pasos, dependencias, control flow, scheduling y manejo de errores. **No transforma él mismo.** |
| ¿Cuándo Dataflow Gen2 vs Notebook? | Dataflow Gen2 = transformar **sin código** (M/Power Query), usuarios de negocio. Notebook = transformar **con código** (PySpark), lógica compleja/ML. |
| Mismo objetivo en un notebook o en un pipeline con varios notebooks: ¿cuándo el pipeline? | Cuando coordinas **varios pasos/herramientas**, dependencias, control flow, triggers o monitorización. Notebook si la lógica es **autocontenida**. |

### Actividades

| Pregunta | Respuesta |
|---|---|
| ¿Los tres tipos de actividad de un pipeline? | **Data movement** (Copy), **Data transformation**, **Control flow** (condiciones, bucles, manejo de errores). |
| ¿Cómo se encadenan las actividades? | Por estado de la anterior: **success / failure / completion**. |

### Ejecución

| Pregunta | Respuesta |
|---|---|
| ¿Las tres formas de ejecutar un pipeline? | **On-demand** (manual), **Scheduled** (por tiempo/frecuencia), **Event-based** (ante un evento). |
| ¿Qué defines al crear un schedule? | Fecha de inicio/fin, frecuencia y **time zone**. |
| Detalle crítico de un schedule que el examen cuela | La **time zone** — si está mal, el pipeline corre a la hora equivocada. |

### Triggers de evento

| Pregunta | Respuesta |
|---|---|
| ¿Qué es un event-based trigger? | Arranca el pipeline ante un evento (ej. llegada/borrado de fichero en storage), **sin polling** ni esperar a un horario. |
| ¿Qué pieza de Fabric hace funcionar el trigger por debajo? | Eventos de Fabric/Azure consumidos por **Activator (objeto Reflex)**; usa eventstreams y alertas de Data Activator. |
| ¿Tipos de evento que pueden disparar un pipeline? | **File events, job events y workspace events.** |
| ¿Qué te da automáticamente un storage event trigger? | **Parámetros de trigger** integrados con el **nombre de fichero** y la **ruta de carpeta**. |

### Los 4 orígenes de valores en expresiones

| Pregunta | Respuesta |
|---|---|
| ¿Qué es un **parameter** de pipeline? | Valor **externo** que pasas al arrancar; **inmutable** durante el run. |
| ¿Qué es una **variable** de pipeline? | Valor temporal que **mutas tú** durante el run (Set/Append variable). |
| ¿Qué es una **system variable**? | Valor de **solo lectura** que pone el motor (RunId, PipelineName, TriggerTime). Se lee con `@pipeline().XXX`. |
| ¿Qué es un **activity output**? | La **salida de una actividad previa**, leída con `@activity('nombre').output`, para usarla en pasos posteriores. |
| Regla mental de los 4 orígenes | Parameter entra en diseño · Variable la mutas tú · System variable la pone el motor · Activity output lo produce un paso previo. |

### System variables clave

| Pregunta | Respuesta |
|---|---|
| ¿`@pipeline().RunId`? | **GUID único** de esa ejecución concreta. Útil para trazabilidad e idempotencia. |
| ¿`@pipeline().TriggerTime` vs `utcnow()`? | TriggerTime = hora a la que el trigger **disparó realmente** (UTC ISO 8601, ≠ programada). utcnow() = hora actual de **evaluación** de la expresión. |
| ¿Por qué `@pipeline()?.TriggeredByPipelineName` lleva `?`? | **Null-safe**: solo tiene valor cuando lo invoca una actividad **ExecutePipeline** (padre→hijo); si no, **Null**. |

### Activity outputs — el matiz a fijar

| Pregunta | Respuesta |
|---|---|
| En la salida de un Lookup, ¿**firstRow** vs **value**? | **firstRow** = fila única (**objeto**) → `@activity('Lookup').output.firstRow.Col`. **value** = varias filas (**array**). El subcampo depende del tipo de actividad. |
| ¿`@item()` en un ForEach? | El elemento de la **iteración actual**. Con items [1,2,3] devuelve 1, luego 2, luego 3. |

📎 *Fuentes: Pipeline overview — https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview · Run, schedule, or trigger a pipeline — https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-runs · Parameters & expressions / expression-language — https://learn.microsoft.com/en-us/fabric/data-factory/expression-language · Event-driven pipelines — https://learn.microsoft.com/en-us/fabric/real-time-hub/tutorial-build-event-driven-data-pipelines*

> ⚠️ **Tarjetas-trampa prioritarias de esta sesión**: Pipeline orquesta, NO transforma; "procesar al llegar un fichero" = event-based trigger (Activator/Reflex), no schedule; parameter (inmutable) vs variable (muta); system variable la pone el motor vs activity output lo produce un paso; TriggerTime (hora real del disparo) ≠ utcnow(); **firstRow (objeto) vs value (array)** en la salida del Lookup.

---

## 🗂️ SIMULACROS — Trampas y conceptos consolidados (Semana 3, Días 4-7)
*Sesión 07/06/2026 · 3 simulacros × 20 preguntas (dominio cruzado) — media 56/60 (93%)*

### ⚠️ Puntos débiles NUEVOS de esta sesión (máxima prioridad)

| Pregunta | Respuesta |
|---|---|
| ¿Los Data Pipelines se sincronizan con Git en Fabric? | **SÍ** (estado 2026). La idea de que "no se sincronizan" es material desfasado. Verifica siempre la lista oficial "Supported items". |
| Un shortcut a ADLS Gen2 da error de acceso. ¿No lo soporta? | Sí lo soporta. El error = **credenciales/permisos de la conexión al origen** insuficientes o caducados, NO falta de soporte. |

### Bloque 1: Git integration — operaciones

| Pregunta | Respuesta |
|---|---|
| ¿Qué hace **Commit** en Fabric Git? | Envía cambios del workspace al repo (workspace → Git). |
| ¿Qué hace **Update** en Fabric Git? | Trae cambios del repo al workspace (Git → workspace). |
| ¿Existe una operación "Push" en la UI de Fabric Git? | No como operación independiente. Para llevar cambios al repo se usa **Commit**. |
| ¿Quién puede conectar por primera vez un workspace a Git? | El **Workspace Admin**. |

### Bloque 2: Deployment Pipelines y APIs

| Pregunta | Respuesta |
|---|---|
| ¿Qué API automatiza la promoción entre stages (Dev→Test→Prod)? | **Deployment Pipelines REST API** (no la Git REST API). |
| ¿Cómo ves qué ítems cambiaron entre dos stages antes de desplegar? | Con la **comparación de stages (compare)** integrada en la deployment pipeline. |

### Bloque 3: Administración y capacity

| Pregunta | Respuesta |
|---|---|
| ¿SKU mínimo para que usuarios consuman Power BI sin licencia Pro individual? | **F64**. |
| ¿Qué es el **smoothing** de capacidad? | Suaviza el consumo de CUs a lo largo del tiempo en vez de penalizar el pico puntual. |
| Un Domain contributor quiere asignar un workspace a su dominio. ¿Qué requisito adicional? | Ser **Workspace admin** de ese workspace. |
| ¿A qué afecta un **default domain**? | Solo a workspaces **sin dominio asignado**; no reasigna los que ya están en otro dominio. |

### Bloque 4: OneLake security

| Pregunta | Respuesta |
|---|---|
| Acceso de lectura solo a una carpeta concreta (`/Tables/Ventas`). ¿Qué configuras? | Un **custom OneLake security role** con permiso Read scoped a esa carpeta. |
| Permiso **Write** sobre un Lakehouse → ¿qué rol virtual de OneLake asigna? | **DefaultReadWriter**. |
| Custom role con acceso a una subcarpeta. ¿Qué tiene sobre las carpetas padre? | Solo **traversal** (listing), sin acceso a otros archivos. |
| ¿Soporta el Eventhouse el filtrado RLS/CLS de OneLake security? | **No** (estado: Planned). El acceso vía Eventhouse a datos con RLS se bloquea. |

### Bloque 5: RTI y Eventstream

| Pregunta | Respuesta |
|---|---|
| Streaming directo a Eventhouse con máximo rendimiento de consulta. ¿Qué tipo de tabla? | **Native table** (KQL table), almacenamiento interno gestionado por Fabric. |
| ¿Es el Eventhouse una source o un destino de Eventstream? | **Destino**. (Event Hubs, IoT Hub, Sample data son sources.) |
| ¿Qué aporta un **accelerated shortcut** frente al non-accelerated? | Usa **hot cache** para acelerar queries; el non-accelerated lee siempre del origen. |
| Propósito del **Real-Time Hub** | Punto centralizado para descubrir, gestionar y conectar a streams de datos de toda la organización. |

### Bloque 6: KQL — sintaxis fina

| Pregunta | Respuesta |
|---|---|
| `join` sin especificar `kind=`. ¿Qué tipo aplica por defecto? | **`innerunique`** (no `inner`). |
| Sintaxis para definir una variable reutilizable | `let Umbral = 35;` |
| Filtrar las últimas 24 horas | `where Timestamp > ago(24h)` |
| ¿Por qué falla `sensordata | count` si la tabla se llama `SensorData`? | KQL es **case-sensitive**: el nombre debe coincidir exactamente. |

### Bloque 7: Optimization y windowing

| Pregunta | Respuesta |
|---|---|
| Acelerar data skipping en filtros por `CustomerID`. ¿Qué técnica? | **Z-Order** por esa columna. |
| Diferencia tumbling vs hopping window | Tumbling = intervalos fijos consecutivos **sin solape**. Hopping = avanza por pasos menores que su tamaño, **puede solaparse**. |
| Objeto KQL que precomputa y mantiene una agregación actualizada | **Materialized view** (la stored function no almacena, recalcula). |
| Muchos archivos pequeños de salida en Spark. ¿Qué estrategia además de OPTIMIZE? | Reducir particiones de salida con `repartition` / `coalesce` para archivos más grandes. |
| Semantic Model que lee del Lakehouse sin importar, con rendimiento cercano a import | **Direct Lake**. |

📎 *Fuentes: Git integration (supported items) — https://learn.microsoft.com/en-us/fabric/cicd/git-integration/intro-to-git-integration · OneLake shortcuts — https://learn.microsoft.com/en-us/fabric/onelake/onelake-shortcuts · resto de tarjetas ancladas a las áreas ya verificadas en sesiones previas.*

> ⚠️ **Tarjetas-trampa prioritarias de esta sesión**: Data Pipelines SÍ soportan Git; Shortcuts SÍ soportan ADLS Gen2 (error = credenciales); "Push" no existe en Fabric Git (es Commit); Deployment Pipelines REST API ≠ Git REST API; F64 = umbral Power BI sin Pro; default domain solo afecta workspaces sin dominio; Eventhouse no soporta RLS/CLS; join KQL por defecto = `innerunique`.

---

## 🗂️ SIMULACRO OFICIAL MS LEARN — Consolidación de fallos (14/06/2026)
*Resultado: 74% (37/50) en 13 min. Fallos agrupados en 4 patrones. Estas tarjetas atacan la raíz de cada uno.*

### Patrón 1 — Servicios Azure externos = descarte en escenario Fabric (Q22, Q29, Q30, Q33)

| Pregunta | Respuesta |
|---|---|
| Regla de oro nativo-vs-externo | Si el enunciado dice *"usando Microsoft Fabric"* y aparece **ASA, Synapse o ADF** → **descártalos**. Elige la pieza nativa de Fabric. |
| IoT/Event Hubs → lakehouse o KQL, sin código. ¿ASA? | **No.** → **Eventstream** (source Event Hubs → event processor → destino). |
| Transformar streaming en tiempo real con ACID. ¿ASA? | **No.** → **Spark Structured Streaming + tablas Delta** (cuando Eventstream no está entre las opciones). |
| ¿Por qué ASA es "incorrecta" si procesa streaming de verdad? | Es **externa a Fabric**. En el mundo real es válida; en clave examen Fabric, descarte. |
| Almacén que admite formatos diversos + PySpark + SQL → ¿ADLS Gen2? | **No.** ADLS Gen2 = **solo storage**, sin cómputo. → **Lakehouse** (y, fuera de Fabric, Synapse cumple por tener Spark+SQL). |
| Discriminador para "data store que admite PySpark/SQL" | "¿Tiene **motor de cómputo**?" — no "¿guarda formatos?". ADLS Gen2 guarda pero no ejecuta. |

### Patrón 2 — Ingesta batch: COPY y lectura ≠ ingesta (Q29, Q48, Q50)

| Pregunta | Respuesta |
|---|---|
| Carga masiva batch desde Blob/ADLS al Warehouse, lo más eficiente | **COPY (COPY INTO) + SAS**. Transferencia directa, paralelizada, segura. |
| Varios archivos a la vez con COPY | Usar **wildcards** (`*`) en la ruta → carga múltiples ficheros en una operación. |
| "Ingesta eficiente con errores mínimos" → ¿particionar antes de cargar? | **No.** Particionado/V-Order/Z-Order optimizan la **consulta (lectura)**, no la **ingesta (escritura)**. → COPY. |
| ¿Tipos de dato más pequeños mejoran la ingesta? | **No.** Riesgo de **truncamiento/pérdida**. Es tema de esquema/almacenamiento, no de eficiencia de carga. |
| Si me **obligan** a usar INSERT en cargas grandes | **Agrupar en lotes** (menos overhead por transacción) **+ trocear los INSERT grandes** (rollback manejable). Ni uno gigante ni fila a fila. |
| Regla mental ingesta vs consulta | *¿Cómo cargo?* → COPY / batches de INSERT. *¿Cómo consulto más rápido?* → particionado, V-Order, Z-Order, statistics. |

### Patrón 3 — Seguridad: CLS vs DDM vs RLS (Q12, Q13)

| Pregunta | Respuesta |
|---|---|
| "Restringir el **acceso** a las columnas Salary y SSN solo a RR.HH." | **Column-Level Security**: (1) crear rol RR.HH., (2) **GRANT SELECT** en esas columnas al rol, (3) **DENY SELECT** al resto. |
| ¿Sirve una **vista** para CLS? | **No.** No da control de acceso a nivel de columna gobernado por permisos; es frágil como mecanismo de seguridad. |
| "Proteger datos pero que sigan consultando, viendo el valor **enmascarado**" | **Dynamic Data Masking**: (1) definir DDM en las columnas, (2) **GRANT UNMASK** a los autorizados (ven el valor real), (3) **probar con un usuario sin privilegios**. |
| ¿DDM restringe el acceso? | **No.** DDM **no bloquea** el SELECT: el usuario consulta igual, solo ve el valor ofuscado (XXX). Es ofuscación, no barrera. |
| ¿Por qué NO "revocar SELECT a usuarios sin privilegios" en el escenario DDM? | Demasiado amplio: restringiría **todos** los datos, no solo los confidenciales. No práctico. |
| Función de máscara para CreditCardNumber (mostrar últimos 4) | `partial(0,"XXXX-XXXX-XXXX-",4)`. `default()` oculta todo; `email()`/`random()` no aplican aquí. |
| "Cada departamento solo ve **sus filas**" → ¿qué y cómo? | **Row-Level Security**: (1) **función de predicado de filtro** que evalúa `USER_NAME()` y devuelve las filas permitidas, (2) **security policy** que aplica esa función a la tabla. |
| Discriminador del verbo | **Restringir acceso a columna** → CLS · **ocultar/ofuscar valor** → DDM · **filtrar filas por usuario** → RLS. |

### Patrón 4 — Fallos sueltos (Q3, Q10, Q34, Q46)

| Pregunta | Respuesta |
|---|---|
| Jobs Spark lentos por asignación de recursos pobre. ¿Qué configuro? | **Dynamic executor allocation** + **autoscale** de nodos + **custom Spark pool**; **nodos memory-optimized** si es data-intensive. |
| ¿Qué NO arregla un job Spark lento por recursos? | Memoria fija de ejecutor, nº fijo de nodos (sin elasticidad) ni "aumentar el nº de particiones". |
| Pool inicial insuficiente para jobs grandes, minimizando tiempos de arranque | **Custom Spark pool con autoscale** + **dynamic executor allocation**. |
| Bibliotecas incompatibles tras actualizar el runtime de Spark | **Actualizar las versiones de las librerías** al nuevo runtime **+ republicar el entorno** tras quitar las incompatibles. |
| Asignar Workspace2 a la fase de Prueba de un deployment pipeline, ¿qué pasa? | **No se produce ningún cambio.** Asignar solo vincula; nada se mueve hasta ejecutar **Deploy**. "Vacío" afirma de más. |
| Filtrar inválidos + añadir campos calculados antes de aterrizar streaming en el lake (3 pasos) | (1) **Spark Structured Streaming** para leer el flujo, (2) **filtrar filas con NULL** en columnas críticas, (3) **añadir columnas calculadas con Spark SQL**. (Nada de batch/CSV.) |
| Ingerir streaming a tabla para near-real-time query (3 pasos) | (1) **Spark Job Definition con script Python (Structured Streaming)**, (2) **checkpoint location**, (3) **tabla Delta como sink**. |
| ForEach falla: *"is of type String. The result must be a valid array"*. El parámetro es un **String que contiene JSON** (`'["a","b"]'`). ¿Cómo lo arreglo? | En la **expresión de Items del ForEach**: **`@json(pipeline().parameters.TableList)`** → *parsea* el String-JSON a un array real iterable. |
| ¿Por qué NO sirve `createArray()` para ese caso? | Porque `createArray()` **no parsea**: crea un array que contiene el String entero como **un único elemento** (`['["a","b"]']`), así que el ForEach sigue sin poder iterar. Solo usa `createArray()` cuando el valor es un **escalar suelto** que quieres pasar como array de 1 elemento. |
| ¿Qué NO arregla el error de ForEach "type String"? | `@string(...)` (va al revés), cambiar el tipo del parámetro hijo a String, o un parámetro de run id (no es problema de tipo). |

📎 *Fuentes: Security for Fabric data warehouse — https://learn.microsoft.com/en-us/fabric/data-warehouse/security · Dynamic data masking — https://learn.microsoft.com/en-us/fabric/data-warehouse/howto-dynamic-data-masking · Row-level security — https://learn.microsoft.com/en-us/fabric/data-warehouse/row-level-security · COPY INTO (T-SQL) — https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql · Apache Spark compute / pools — https://learn.microsoft.com/en-us/fabric/data-engineering/spark-compute · Use Delta tables with streaming data — https://learn.microsoft.com/en-us/training/modules/work-delta-lake-tables-fabric · Troubleshoot pipelines — https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-troubleshoot-guide*

> ⚠️ **Tarjetas-trampa prioritarias (las 4 raíces):** (1) servicio Azure externo en escenario Fabric → **descarte** (ASA/Synapse/ADF); ADLS Gen2 = solo storage; (2) carga masiva → **COPY+SAS+wildcards**, y particionado/V-Order/tipos = **lectura, no ingesta**; (3) **CLS** (restringir acceso, GRANT/DENY) ≠ **DDM** (ocultar valor, UNMASK+test) ≠ **RLS** (filas, security policy + USER_NAME()); (4) Spark = dynamic allocation + autoscale + memory-optimized; **ForEach "type String": `@json()`** si el String contiene JSON (`createArray()` solo envuelve un escalar, NO parsea); **asignar ≠ desplegar**.
>
> 📝 *Nota honesta: que ASA/Synapse sean "incorrectas" es discutible fuera del examen (son herramientas potentes). La regla "externo → descarte" aplica solo cuando el enunciado pide la solución dentro de Fabric.*

---

## 🗂️ REPASO FINAL DE CIERRE — Matices finos (16/06/2026)
*Sesión de consolidación pre-examen. Estas tarjetas atacan solo los **matices de precisión** detectados al repasar los puntos débiles (no duplican las tarjetas ya existentes de cada área).*

| Pregunta | Respuesta |
|---|---|
| En el campo **Items** de un ForEach que itera el resultado de un Lookup, ¿qué activity referencio? | El **Lookup**, no el ForEach: `@activity('LookupX').output.value`. Error típico: apuntar al propio ForEach. |
| ¿Con qué sentencia se implementa **CLS**? ¿Vale `ALTER TABLE … ALTER COLUMN`? | Con permisos a nivel de columna: `DENY SELECT ON Tabla(Columna) TO Rol` o `GRANT SELECT ON Tabla(ColsPermitidas)`. **`ALTER TABLE ALTER COLUMN` no es CLS.** |
| ¿Cuándo se crea exactamente el **pairing**? ¿Lo crea comparar stages? | Al **asignar** un workspace a una stage o en el **primer deploy** de contenido nuevo no emparejado. **La comparación usa el pairing, no lo crea.** |
| Recordatorio DDM: ¿es sustitutiva de CLS/RLS? | **No.** DDM es **complementaria**; sola no protege (valor inferible con `WHERE`). Combinar con CLS/RLS para datos sensibles. |
| ¿Qué dos piezas T-SQL concretas montan RLS? | (1) **inline table-valued function** = el predicado (evalúa `USER_NAME()`), (2) **`CREATE SECURITY POLICY`** que aplica esa función como *filter predicate* sobre la tabla. |

📎 *Fuentes verificadas en Modo 1 (16/06/2026): Lookup activity — https://learn.microsoft.com/en-us/fabric/data-factory/lookup-activity · Column-level security — https://learn.microsoft.com/en-us/fabric/data-warehouse/column-level-security · Deploy content (deployment pipelines) — https://learn.microsoft.com/en-us/fabric/cicd/deployment-pipelines/deploy-content · Dynamic data masking — https://learn.microsoft.com/en-us/fabric/data-warehouse/dynamic-data-masking · Implement RLS — https://learn.microsoft.com/en-us/fabric/data-warehouse/tutorial-row-level-security*

---

*Fichero 5/5 — Preparación DP-700 para Raúl — Flashcards v2.5 (act. 17/06/2026: CORRECCIÓN trampa ForEach "type String" — `@json()` parsea un String-JSON a array en la expresión de Items; `createArray()` solo envuelve un escalar y NO arregla el caso JSON. Reescritas las 2 tarjetas + la tarjeta-trampa prioritaria. Detectado en simulacro oficial 80% P45.)*
*Flashcards v2.4 (act. 16/06/2026: nueva sección "Repaso final de cierre" con 5 tarjetas de matiz fino — Items del ForEach referencia el Lookup; CLS con GRANT/DENY no ALTER TABLE; momento exacto del pairing; DDM complementaria; dos piezas T-SQL de RLS)*

*Flashcards v2.3 (act. 14/06/2026: simulacro OFICIAL MS Learn 74%; nueva sección de consolidación con 4 patrones de fallo — servicios externos en Fabric, COPY/ingesta vs lectura, seguridad CLS/DDM/RLS, y fallos sueltos: Spark pool, streaming 3 pasos, createArray en ForEach, assign≠deploy)*

*Flashcards v2.2 (act. 11/06/2026: añadida sección Orchestration — Dominio 1.4, 22 tarjetas: pipeline orquestador vs Dataflow Gen2/Notebook, 3 tipos de actividad, 3 formas de ejecución + time zone, event triggers/Activator + tipos de evento + trigger parameters, 4 orígenes en expresiones, system variables RunId/TriggerTime, firstRow vs value, @item)*
