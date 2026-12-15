# DP-700 · Procesos Secuenciales (preguntas de ordenación / drag-and-drop)

> Recopilatorio de las 4 tandas de simulacro de **ordenación de pasos** en Microsoft Fabric.
> Todas las secuencias están ancladas a documentación oficial de Microsoft Learn.
> Versión: v1.2 · Última actualización: 20/06/2026

---

## 1. Marco mental (5 reglas para resolver cualquier secuencia)

```mermaid
mindmap
  root((Secuencias<br/>Fabric))
    R1 Prerrequisitos primero
      Habilitar HNS en ADLS Gen2
      Configurar SAS en Event Hub
      Configuracion tecnica previa
    R2 Crear contenedor antes de ingestar
      Eventhouse / KQL database
      Mirrored database
    R3 Destino antes que conexion
      Definir QUE (nombre item / tabla)
      Conexion + Save casi al final
    R4 No referenciar lo que no existe
      Crear primero
      Seleccionar despues
    R5 Final de toda secuencia
      Save antes de Publish
      Create / Confirmar = ultimo paso
```

**Resumen en una línea de cada regla:**

1. **Prerrequisitos primero** → si un paso es una condición técnica previa (HNS, SAS), abre la secuencia.
2. **Crear el contenedor antes de ingestar** → no puedes hacer *Get data* en un eventhouse o mirrored DB que aún no existe.
3. **Definir el destino antes de la conexión** → primero el *qué* (nombre del item / tabla destino); el cableado de la conexión (*Connection settings*, *Save*) va casi al final.
4. **No referenciar/seleccionar lo que aún no existe** → crear → luego seleccionar (ej. *custom action*).
5. **Cierre de secuencia** → *Save* antes de *Publish*; y *Create* / confirmar = último paso, casi sin pensar.

---

## 2. Aprendizajes sobre el formato

- En las preguntas de drag-and-drop **todos los pasos del banco suelen tener hueco** → cuenta siempre **opciones vs. posiciones** antes de cerrar la respuesta.
- Tres tipos de error típicos detectados en los simulacros:
  - **Omitir un paso** (contar 4 cuando hay 5).
  - **Invertir dos pasos contiguos** (sobre todo al final de la secuencia).
  - **Error conceptual de dependencia** (ingestar antes de crear el contenedor; seleccionar antes de crear).
- Progresión en los simulacros: 1/6 → 2/5 → 3/5 (los fallos restantes son inversiones finas de pasos contiguos, no errores de bulto).

---

## 3. TANDA 1 — Git, CI/CD y Real-Time básico

### 1.1 · Conectar un workspace de Fabric a un repositorio Git
**Secuencia:** `C → B → E → A → D`

```mermaid
flowchart LR
  C[Iniciar sesion y navegar al workspace] --> B[Ir a Workspace settings]
  B --> E[Seleccionar Git integration]
  E --> A[Seleccionar proveedor de Git]
  A --> D[Conectar y completar detalles del repo/rama]
```

### 1.2 · Actualizar el workspace desde Git (pull)
**Secuencia:** `B → D → C → A`

```mermaid
flowchart LR
  B[Ir al workspace] --> D[Icono Source control]
  D --> C[Updates en el panel Source control]
  C --> A[Update all]
```

### 1.3 · Configurar un deployment pipeline (CI/CD con stages)
**Secuencia:** `C → D → A → E → B`

```mermaid
flowchart LR
  C[Crear el deployment pipeline] --> D[Nombrar pipeline y asignar stages dev/test/prod]
  D --> A[Asignar workspace al pipeline]
  A --> E[Desplegar a un stage vacio]
  E --> B[Desplegar de un stage al siguiente]
```

### 1.4 · Crear eventhouse + ingestar desde un eventstream nuevo
**Secuencia:** `C → B → A → D → E`

```mermaid
flowchart LR
  C[Crear eventhouse +KQL db con + New item] --> B[En la KQL db: Get data, Eventstream, New eventstream y nombrarlo]
  B --> A[Tile Transform events or add destination, buscar Eventhouse]
  A --> D[Configurar panel Eventhouse: modo ingesta, nueva tabla, Save]
  D --> E[Publish y esperar destino activo]
```

### 1.5 · Conectar una KQL database a un eventstream existente (Get data)
**Secuencia:** `C → D → A → B`

```mermaid
flowchart LR
  C[Get data, Eventstream, Existing Eventstream] --> D[Seleccionar tabla destino o + New table]
  D --> A[Verificar Event processing before ingestion y detalles del destino]
  A --> B[Add para completar el nodo KQL Database]
```

### 1.6 · Configurar la ingesta y el destino Eventhouse (tutorial)
**Secuencia:** `B → C → D → A`

```mermaid
flowchart LR
  B[Rellenar panel Eventhouse: modo ingesta, destination name, workspace, eventhouse, KQL db, tabla Create new] --> C[Marcar Activate ingestion after adding the data]
  C --> D[Save]
  D --> A[Publish desde la ribbon]
```

---

## 4. TANDA 2 — Shortcuts, seguridad y alertas (Activator)

### 2.1 · Crear un shortcut de OneLake a ADLS Gen2 dentro de un lakehouse
**Secuencia:** `B → D → A → E → C → F`  *(B = prerrequisito)*

```mermaid
flowchart LR
  B[PRE: Habilitar Hierarchical Namespaces en ADLS Gen2] --> D[Abrir un lakehouse]
  D --> A[Clic derecho en un directorio de la Lake view]
  A --> E[New shortcut]
  E --> C[External sources, Azure Data Lake Storage Gen2]
  C --> F[Connection settings y credenciales]
```

### 2.2 · Crear una alerta de Activator desde un Real-Time Dashboard
**Secuencia:** `B → E → C → D → A → F`

```mermaid
flowchart LR
  B[Abrir un Real-Time Dashboard] --> E[Pasar a modo edicion]
  E --> C[Elegir un tile a monitorizar]
  C --> D[Menu More ..., Set alert]
  D --> A[Definir condiciones: campo + umbral]
  A --> F[Fijar ubicacion de guardado y Create]
```

### 2.3 · Configurar una alerta sobre *Fabric workspace item events* (Real-Time hub)
**Secuencia:** `B → D → F → A → E → C`

```mermaid
flowchart LR
  B[Real-Time hub: Fabric events bajo Subscribe to] --> D[Hover sobre Fabric workspace item events, Set alert]
  D --> F[Details: introducir Rule name]
  F --> A[Monitor: Source, Select source events, tipos de evento y workspace]
  A --> E[Save location: Workspace e Item o nuevo activator]
  E --> C[Create]
```

### 2.4 · Habilitar *Trusted workspace access* (ADLS Gen2 con firewall)
**Secuencia:** `B → D → C → A`

```mermaid
flowchart LR
  B[Crear workspace identity asociada al workspace] --> D[Asegurar acceso Contributor con Manage Access]
  D --> C[Configurar trusted workspace access en la cuenta ADLS Gen2]
  C --> A[Crear shortcut de OneLake hacia esa cuenta]
```

### 2.5 · Configurar una *custom action* (Power Automate) en una regla de alerta
**Secuencia:** `B → C → A`

```mermaid
flowchart LR
  B[Crear primero la regla] --> C[Completar la configuracion de la custom action]
  C --> A[En Definition, seleccionar la custom action en el desplegable Action]
```

---

## 5. TANDA 3 — Dataflow Gen2, Mirroring e ingesta en tiempo real

### 3.1 · Crear un Dataflow Gen2 desde un lakehouse e ingestar/cargar datos
**Secuencia:** `B → E → D → A → F → C`

```mermaid
flowchart LR
  B[Crear un Dataflow Gen2] --> E[Ingestar el origen: Get data, conector, Create]
  E --> D[Add data destination, Lakehouse]
  D --> A[Configurar conexion, lakehouse y tabla destino, Next]
  A --> F[Confirmar update method y Save settings]
  F --> C[Publicar el dataflow]
```

### 3.2 · Configurar Mirroring desde una Azure SQL Database
**Secuencia:** `C → E → A → D → B`

```mermaid
flowchart LR
  C[Create hub, Data Warehouse, Mirrored Azure SQL Database] --> E[Introducir nombre de la BD a reflejar y Create]
  E --> A[New sources, Azure SQL Database, detalles de conexion]
  A --> D[Seleccionar tablas a replicar y Create mirrored database]
  D --> B[Monitor replication, esperar a Running]
```

### 3.3 · Configurar una Open Mirroring database
**Secuencia:** `C → D → A → E → B`

```mermaid
flowchart LR
  C[Create hub, seleccionar Create] --> D[Localizar y seleccionar la tarjeta Mirrored Database]
  D --> A[Introducir nombre y Create]
  A --> E[Localizar la Landing zone URL en los detalles de la home]
  E --> B[Empezar a subir archivos a la landing zone]
```

### 3.4 · Ingestar datos desde Azure Event Hubs a una KQL database (Get Data)
**Secuencia:** `B → A → E → C → D`  *(B = prerrequisito)*

```mermaid
flowchart LR
  B[PRE: Configurar SAS en el event hub y recopilar info] --> A[Lower ribbon de la KQL db, Get Data]
  A --> E[Seleccionar la fuente Event Hubs]
  E --> C[Seleccionar tabla destino o + New table]
  C --> D[Crear conexion cloud, Connection settings y Save]
```

### 3.5 · Crear un eventstream desde el Real-Time hub (Connect data source)
**Secuencia:** `C → B → D → A`

```mermaid
flowchart LR
  C[Seleccionar Real-Time en la navegacion izquierda] --> B[+ Connect data source arriba a la derecha]
  B --> D[Data sources: elegir categoria y Connect en el origen]
  D --> A[Connect: introducir el Source name]
```

---

## 5b. TANDA 4 — Pipelines de Copy, mantenimiento de tablas Delta y Environments de Spark

### 4.1 · Crear un data pipeline con una Copy activity (Data Factory)
**Secuencia:** `C → E → D → A → F → B`

```mermaid
flowchart LR
  C[New item, buscar pipeline y seleccionar el tile Data pipeline] --> E[Nombrar el pipeline y Create]
  E --> D[Activities: Copy data, Add to canvas]
  D --> A[Pestana Source: seleccionar o crear la conexion de origen]
  A --> F[Pestana Destination: seleccionar o crear el destino]
  F --> B[Save + run]
```

### 4.2 · Ejecutar mantenimiento de una tabla Delta ad hoc (portal del Lakehouse)
**Secuencia:** `C → E → A → B → D`

```mermaid
flowchart LR
  C[Navegar al Lakehouse deseado] --> E[Lakehouse Explorer, bajo Tables, clic derecho en la tabla]
  E --> A[Seleccionar la entrada de menu Maintenance]
  A --> B[En el dialogo, marcar OPTIMIZE (V-Order opcional) y/o VACUUM]
  B --> D[Run now]
```

### 4.3 · Crear un Environment de Spark con una librería y usarlo en un notebook
**Secuencia:** `B → D → E → A → C`

```mermaid
flowchart LR
  B[Crear un Environment item en el workspace] --> D[Anadir la libreria y configurar runtime/compute]
  D --> E[Save: guarda los cambios pendientes]
  E --> A[Publish: aplica los cambios a Libraries y Spark compute]
  A --> C[En el notebook, seleccionar el environment en el desplegable Environment]
```

### 4.4 · Configurar la Lakehouse Maintenance activity dentro de un pipeline
**Secuencia:** `C → E → B → A → D → F`

```mermaid
flowchart LR
  C[Crear un nuevo pipeline en el workspace] --> E[Buscar Lakehouse Maintenance en Activities y anadirla al canvas]
  E --> B[Configurar la pestana General settings]
  B --> A[Indicar table name y schema, elegir operacion Optimize/Vacuum]
  A --> D[Save del pipeline]
  D --> F[Run o Schedule]
```

---

## 5c. TANDA 5 — Governance, seguridad de datos, Copy job, Spark Job Definition y Monitoring (20/06)

> Cubre las tres áreas del examen: Implementar/gestionar (5.1–5.3), Ingestar/transformar (5.4–5.5), Monitorizar (5.6).
> Resultado del simulacro: 4/6 ✅. Fallos = inversiones contiguas en 5.2 (B-E) y 5.4 (F-A).

### 5.1 · Crear un Domain en el admin portal y asignarle un workspace (Área 1)
**Secuencia:** `D → B → E → A → C`

```mermaid
flowchart LR
  D[Abrir el admin portal: engranaje, Admin portal] --> B[Seleccionar la pestana Domains]
  B --> E[Create new domain: nombre obligatorio + domain admins opcional]
  E --> A[Select Create: se crea el dominio]
  A --> C[Asignar el workspace al dominio desde Workspace settings - lo hace el domain contributor, fuera del admin portal]
```

### 5.2 · Implementar Row-Level Security (RLS) en un Warehouse (Área 1)
**Secuencia:** `B → E → D → A → C`

```mermaid
flowchart LR
  B[Conectarse al Warehouse y abrir un New SQL Query] --> E[CREATE SCHEMA, p.ej. Security]
  E --> D[CREATE FUNCTION: inline TVF con el predicado USER_NAME]
  D --> A[CREATE SECURITY POLICY ADD FILTER PREDICATE ON tabla WITH STATE = ON]
  A --> C[Verificar: iniciar sesion como usuario restringido y consultar la tabla]
```
> **Trampa:** la sesion SQL (B) es el "destino logico" → debe ir antes de `CREATE SCHEMA`. Define el QUE/DONDE antes del COMO.

### 5.3 · Configurar OneLake data access roles en un lakehouse (Área 1)
**Secuencia:** `B → D → A → E → C`

```mermaid
flowchart LR
  B[Abrir el lakehouse desde el workspace] --> D[Manage OneLake security preview en la ribbon y confirmar habilitar]
  D --> A[+ New, nombrar el rol y configurar opciones de permisos]
  A --> E[Selected data: Edit, seleccionar carpetas/tablas y Add data]
  E --> C[Members: asignar usuarios/grupos y Create]
```

### 5.4 · Crear un Copy job que ingesta de una BD a un lakehouse (Área 2)
**Secuencia:** `B → D → C → F → A → E`

```mermaid
flowchart LR
  B[+ New Item, icono Copy job, nombrar y Create] --> D[Elegir el origen BD y su conexion]
  D --> C[Seleccionar las tablas de origen a copiar]
  C --> F[Elegir el destino Lakehouse/Warehouse y el mapeo]
  F --> A[Elegir el modo de copia: Full o Incremental]
  A --> E[Revisar el resumen y Save + Run]
```
> **Trampa:** destino + mapeo (F) antes del modo de copia (A). Primero el DONDE aterrizan los datos, luego el COMO se copian.

### 5.5 · Crear y ejecutar un Spark Job Definition (Área 2)
**Secuencia:** `C → B → D → A → F → E`  *(C = prerrequisito)*

```mermaid
flowchart LR
  C[PRE: disponer de un lakehouse como contexto por defecto] --> B[New item, Spark Job Definition y nombrarlo]
  B --> D[Seleccionar el lenguaje en el desplegable, p.ej. PySpark]
  D --> A[Subir el main definition file - obligatorio]
  A --> F[Anadir la referencia al lakehouse al job - al menos una]
  F --> E[Run manual o Schedule]
```

### 5.6 · Revisar el historial de ejecuciones de un ítem en el Monitoring hub (Área 3)
**Secuencia:** `B → D → E → A → C`

```mermaid
flowchart LR
  B[Seleccionar Monitor en la navegacion izquierda: abrir monitoring hub] --> D[Localizar la actividad/item en la tabla de Activities]
  D --> E[Menu ... del item, seleccionar Historical runs]
  E --> A[Menu ... de una ejecucion, seleccionar View detail]
  A --> C[Cerrar el panel de detalles y Back to main view]
```

---

## 6. Tabla resumen de secuencias

| # | Proceso | Secuencia correcta |
|---|---------|--------------------|
| 1.1 | Conectar workspace a Git | C-B-E-A-D |
| 1.2 | Update workspace desde Git | B-D-C-A |
| 1.3 | Deployment pipeline | C-D-A-E-B |
| 1.4 | Crear eventhouse + ingestar (eventstream nuevo) | C-B-A-D-E |
| 1.5 | Conectar KQL db a eventstream existente | C-D-A-B |
| 1.6 | Configurar ingesta y destino Eventhouse | B-C-D-A |
| 2.1 | Shortcut OneLake a ADLS Gen2 | B-D-A-E-C-F |
| 2.2 | Alerta Activator desde Real-Time Dashboard | B-E-C-D-A-F |
| 2.3 | Alerta sobre Fabric workspace item events | B-D-F-A-E-C |
| 2.4 | Trusted workspace access | B-D-C-A |
| 2.5 | Custom action en regla de alerta | B-C-A |
| 3.1 | Dataflow Gen2 desde lakehouse | B-E-D-A-F-C |
| 3.2 | Mirroring Azure SQL Database | C-E-A-D-B |
| 3.3 | Open Mirroring database | C-D-A-E-B |
| 3.4 | Event Hubs a KQL database | B-A-E-C-D |
| 3.5 | Crear eventstream desde Real-Time hub | C-B-D-A |
| 4.1 | Crear pipeline con Copy activity | C-E-D-A-F-B |
| 4.2 | Mantenimiento tabla Delta ad hoc (portal) | C-E-A-B-D |
| 4.3 | Environment de Spark + uso en notebook | B-D-E-A-C |
| 4.4 | Lakehouse Maintenance activity en pipeline | C-E-B-A-D-F |
| 5.1 | Crear Domain + asignar workspace | D-B-E-A-C |
| 5.2 | RLS en Warehouse | B-E-D-A-C |
| 5.3 | OneLake data access roles en lakehouse | B-D-A-E-C |
| 5.4 | Copy job (BD a lakehouse) | B-D-C-F-A-E |
| 5.5 | Spark Job Definition + ejecutar | C-B-D-A-F-E |
| 5.6 | Monitoring hub: historial de ejecuciones | B-D-E-A-C |

---

## 7. Fuentes oficiales (Microsoft Learn)

- Git integration: `learn.microsoft.com/fabric/cicd/git-integration/git-get-started`
- CI/CD pipelines (Data Factory): `learn.microsoft.com/fabric/data-factory/cicd-pipelines`
- Real-Time Intelligence / Eventstream / Eventhouse: `learn.microsoft.com/fabric/real-time-intelligence/`
- Get data from Event Hubs: `learn.microsoft.com/fabric/real-time-intelligence/get-data-event-hub`
- Shortcut ADLS Gen2: `learn.microsoft.com/fabric/onelake/create-adls-shortcut`
- Trusted workspace access: `learn.microsoft.com/fabric/security/security-trusted-workspace-access`
- Alertas (Activator): `learn.microsoft.com/fabric/data-activator/` y `learn.microsoft.com/fabric/real-time-hub/set-alerts-fabric-workspace-item-events`
- Dataflow Gen2: `learn.microsoft.com/fabric/data-factory/create-first-dataflow-gen2`
- Mirroring: `learn.microsoft.com/fabric/mirroring/`
- Copy activity en pipelines: `learn.microsoft.com/fabric/data-factory/copy-data-activity`
- Mantenimiento de tablas Delta (Lakehouse): `learn.microsoft.com/fabric/data-engineering/lakehouse-table-maintenance`
- Lakehouse Maintenance activity (pipeline): `learn.microsoft.com/fabric/data-factory/lakehouse-maintenance-activity`
- Crear y usar un Environment: `learn.microsoft.com/fabric/data-engineering/create-and-use-environment`
- Domains (governance): `learn.microsoft.com/fabric/governance/domains`
- RLS en Warehouse: `learn.microsoft.com/fabric/data-warehouse/tutorial-row-level-security`
- OneLake data access roles: `learn.microsoft.com/fabric/onelake/security/get-started-data-access-roles`
- Crear un Copy job: `learn.microsoft.com/fabric/data-factory/create-copy-job`
- Crear un Spark Job Definition: `learn.microsoft.com/fabric/data-engineering/create-spark-job-definition`
- Monitoring hub: `learn.microsoft.com/fabric/admin/monitoring-hub`
