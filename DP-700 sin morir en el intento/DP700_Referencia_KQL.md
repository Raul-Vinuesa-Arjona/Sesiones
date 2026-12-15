# ⚡ REFERENCIA RÁPIDA KQL — DP-700
## Kusto Query Language para el examen Microsoft Fabric Data Engineer Associate

> **Orientación**: Este fichero asume que conoces Fabric y has leído la teoría. El objetivo es consolidar sintaxis y patrones de examen, no explicar conceptos desde cero.

---

## 🏗️ ESTRUCTURA BÁSICA DE UNA QUERY KQL

```kql
NombreTabla
| operador1 condición
| operador2 condición
| operador3 condición
```

KQL es **pipe-based**: cada `|` pasa el resultado al siguiente operador. Se lee de arriba a abajo.

---

## 🔧 OPERADORES ESENCIALES (los que caen en examen)

### `where` — Filtrar filas
```kql
Eventos
| where Timestamp > ago(1h)
| where Ciudad == "Madrid"
| where Temperatura between (20 .. 35)
```
> ⚠️ **Examen**: `ago()` es relativo al momento de ejecución. `ago(1h)` = hace 1 hora.

---

### `project` — Seleccionar columnas (equivale a SELECT en SQL)
```kql
Eventos
| project Timestamp, Ciudad, Temperatura
```

### `project-away` — Excluir columnas
```kql
Eventos
| project-away ColumnaQueNoNecesito
```

---

### `extend` — Añadir columna calculada
```kql
Eventos
| extend TemperaturaF = Temperatura * 9/5 + 32
| extend EsCaluroso = Temperatura > 30
```

---

### `summarize` — Agrupar y agregar (el más importante del examen)
```kql
Eventos
| summarize Count = count(), AvgTemp = avg(Temperatura) by Ciudad
```

**Con ventana temporal** (patrón crítico para el examen):
```kql
Eventos
| summarize Count = count() by bin(Timestamp, 5m), Ciudad
```
> ⚠️ `bin(Timestamp, 5m)` es la forma KQL de crear **tumbling windows de 5 minutos**.

---

### `sort by` / `order by` — Ordenar (son equivalentes)
```kql
Eventos
| summarize Total = count() by Ciudad
| sort by Total desc
```

---

### `top` — Los N primeros resultados
```kql
Eventos
| top 10 by Timestamp desc
```

---

### `take` / `limit` — Muestra rápida (equivalentes)
```kql
Eventos
| take 100
```

---

### `distinct` — Valores únicos
```kql
Eventos
| distinct Ciudad
```

---

### `count` — Contar filas
```kql
Eventos
| count
```

---

### `render` — Visualizar resultados
```kql
Eventos
| summarize Count = count() by bin(Timestamp, 1h)
| render timechart
```
> Tipos: `timechart`, `barchart`, `piechart`, `table`

---

## ⏱️ FUNCIONES DE TIEMPO (críticas para streaming)

| Función | Qué hace | Ejemplo |
|---------|----------|---------|
| `now()` | Timestamp actual | `where Timestamp > now() - 1h` |
| `ago(n)` | Hace n tiempo desde ahora | `where Timestamp > ago(24h)` |
| `bin(col, intervalo)` | Agrupa en ventanas temporales | `bin(Timestamp, 5m)` |
| `startofday(col)` | Inicio del día | `bin(Timestamp, 1d)` ó `startofday(Timestamp)` |
| `format_datetime(col, fmt)` | Formatear fecha | `format_datetime(Timestamp, "yyyy-MM-dd")` |
| `datetime_diff(parte, dt1, dt2)` | Diferencia entre fechas | `datetime_diff('hour', EndTime, StartTime)` |

**Intervalos válidos para `ago()` y `bin()`**:
`1s`, `1m`, `1h`, `1d`, `7d`, `30d`

---

## 🔗 JOINS Y COMBINACIÓN DE TABLAS

### `join` — Combinar tablas
```kql
Tabla1
| join kind=inner (Tabla2) on CampoComun
```

**Tipos de join más frecuentes en examen**:
| Tipo | Equivalente SQL | Cuándo usarlo |
|------|----------------|---------------|
| `inner` | INNER JOIN | Solo filas que coinciden en ambas tablas |
| `leftouter` | LEFT JOIN | Todas las filas de la izquierda |
| `fullouter` | FULL OUTER JOIN | Todas las filas de ambas tablas |
| `leftanti` | NOT IN / NOT EXISTS | Filas de la izquierda SIN coincidencia |

```kql
Pedidos
| join kind=leftouter (Clientes) on ClienteId
| project PedidoId, Importe, NombreCliente
```

---

### `union` — Combinar resultados de varias tablas
```kql
union Tabla1, Tabla2
| where Timestamp > ago(1h)
```

---

## 📦 VARIABLES Y REUTILIZACIÓN

### `let` — Definir variables o subconsultas
```kql
let UmbraTemperatura = 35;
let HorasAtras = ago(6h);

Sensores
| where Timestamp > HorasAtras
| where Temperatura > UmbraTemperatura
```

```kql
let EventosRecientes = 
    Eventos
    | where Timestamp > ago(1h);

EventosRecientes
| summarize count() by Ciudad
```
> ⚠️ **Examen**: `let` es muy frecuente en preguntas de código. Recuerda el `;` al final de cada `let`.

---

## 🪟 WINDOWING FUNCTIONS (patrón crítico RTI)

En KQL el windowing se implementa con `summarize` + `bin()`. No hay palabras clave `TUMBLING`, `HOPPING` o `SESSION` como en otros motores.

### Tumbling Window (ventana fija, sin solapamiento)
```kql
Eventos
| summarize Count = count() by bin(Timestamp, 5m)
```
> Ventanas de 5 minutos que no se solapan: [0-5min], [5-10min], [10-15min]...

### Hopping Window (ventana deslizante con solapamiento)
```kql
Eventos
| summarize Count = count() 
    by bin(Timestamp, 1m)   // paso de avance
```
> Para simular hopping real (ventana de 10min, avance de 2min) se usa una combinación con `range` — no es frecuente en examen, pero sí la diferencia conceptual.

### Session Window (agrupa por inactividad)
No existe función nativa directa en KQL estándar. Se implementa con lógica de diferencias de tiempo entre eventos. En examen, lo importante es conocer el **concepto** y saber que `bin()` equivale a tumbling.

---

### Resumen windowing para el examen
| Ventana | Solapamiento | KQL | Cuándo usar |
|---------|-------------|-----|-------------|
| Tumbling | No | `bin(col, intervalo)` | Agregados fijos periódicos |
| Hopping | Sí | Combinación bin + range | Tendencias con ventana deslizante |
| Session | Por inactividad | Lógica custom | Sesiones de usuario |

---

## 📥 INGESTION EN KQL DATABASE

### Modos de ingestion
| Modo | Latencia | Cuándo usar |
|------|----------|-------------|
| **Streaming ingestion** | Segundos | Datos en tiempo real, baja latencia |
| **Batch ingestion** | Minutos (default) | Alto volumen, latencia aceptable |
| **One-time / bulk** | Variable | Carga histórica inicial |

> ⚠️ **Examen**: Por defecto, KQL Database usa **batch ingestion**. Para activar streaming ingestion hay que habilitarlo explícitamente en la tabla o database.

### Políticas clave (las que pregunta el examen)

**Retention policy** — Cuánto tiempo se conservan los datos:
```kql
.alter table MiTabla policy retention
```
```json
{
  "SoftDeletePeriod": "30.00:00:00",
  "Recoverability": "Enabled"
}
```

**Caching policy** — Qué datos se mantienen en hot cache (SSD):
```kql
.alter table MiTabla policy caching hot = 7d
```
> Hot cache = acceso rápido. Cold cache = datos más antiguos en almacenamiento más lento.

**Ingestion batching policy** — Controla cómo se agrupan los lotes:
```kql
.alter database MiDB policy ingestionbatching
```
> Parámetros: `MaximumBatchingTimeSpan`, `MaximumNumberOfItems`, `MaximumRawDataSizeMB`

---

## 🗂️ COMANDOS DE GESTIÓN (`.` commands)

Los comandos de gestión empiezan con `.` y **no son queries**, son operaciones administrativas.

```kql
// Ver tablas de una database
.show tables

// Ver esquema de una tabla
.show table MiTabla schema as json

// Crear tabla
.create table MiTabla (Timestamp: datetime, Ciudad: string, Temperatura: real)

// Ingestar desde CSV/JSON en línea (testing)
.ingest inline into table MiTabla <|
2024-01-01T00:00:00Z,Madrid,22.5
2024-01-01T00:01:00Z,Barcelona,21.0

// Ver políticas de una tabla
.show table MiTabla policy retention
.show table MiTabla policy caching
```

---

## 🧪 PATRONES TIPO EXAMEN

### Patrón 1: Top N por categoría en último período
```kql
Ventas
| where Timestamp > ago(24h)
| summarize TotalVentas = sum(Importe) by Producto
| top 5 by TotalVentas desc
```

### Patrón 2: Detectar anomalías / valores fuera de rango
```kql
Sensores
| where Timestamp > ago(1h)
| where Temperatura > 80 or Temperatura < 0
| project Timestamp, SensorId, Temperatura
```

### Patrón 3: Comparar dos periodos de tiempo
```kql
let PeriodoActual = Eventos | where Timestamp between (ago(1h) .. now());
let PeriodoAnterior = Eventos | where Timestamp between (ago(2h) .. ago(1h));
union 
    (PeriodoActual | extend Periodo = "Actual"),
    (PeriodoAnterior | extend Periodo = "Anterior")
| summarize Count = count() by Periodo
```

### Patrón 4: Eventos por ventana de tiempo (tumbling)
```kql
ClickEvents
| where Timestamp > ago(1h)
| summarize Clicks = count() by bin(Timestamp, 5m), PaginaWeb
| render timechart
```

### Patrón 5: Join para enriquecer datos
```kql
Pedidos
| where Timestamp > ago(7d)
| join kind=inner (
    Productos
    | project ProductoId, NombreProducto, Categoria
) on ProductoId
| summarize TotalVentas = sum(Importe) by Categoria
| sort by TotalVentas desc
```

---

## ⚠️ ERRORES FRECUENTES EN EXAMEN

| Error | Causa habitual | Solución |
|-------|---------------|----------|
| Sintaxis incorrecta de `ago()` | Escribir `ago(1 hour)` en lugar de `ago(1h)` | Usar formato compacto: `1h`, `30m`, `7d` |
| `bin()` fuera de `summarize` | Usarlo como filtro en `where` | `bin()` va siempre dentro de `summarize by` |
| Olvidar `;` después de `let` | Error de sintaxis | Cada `let` termina en `;` |
| `join` sin `kind=` | Usa `innerunique` por defecto (no `inner`) | Especificar siempre el tipo de join |
| Confundir `project` con `extend` | `project` reemplaza columnas; `extend` añade | Para añadir sin quitar, usar `extend` |

---

## 🔍 IDENTIFICAR Y RESOLVER ERRORES EN EVENTHOUSE

### Tipos de error más frecuentes en examen

**Ingestion failures**:
- Ver en: Monitoring Hub → Eventhouse → Ingestion failures
- Causas: esquema incorrecto, formato de datos inválido, permisos insuficientes
- Comando: `.show ingestion failures`

**Query timeouts**:
- Causa: queries sin filtros de tiempo o sobre datasets muy grandes sin caching policy
- Solución: añadir filtro `where Timestamp > ago(Xh)`, revisar caching policy

**Capacity errors**:
- Causa: capacidad de la SKU de Fabric insuficiente para el volumen de streaming
- Solución: escalar capacidad o reducir tasa de ingestion

---

## 📎 REFERENCIAS OFICIALES

- **KQL reference completa**: https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/
- **KQL quick reference**: https://learn.microsoft.com/en-us/azure/data-explorer/kql-quick-reference
- **Eventhouse overview**: https://learn.microsoft.com/en-us/fabric/real-time-intelligence/eventhouse
- **Ingestion policies**: https://learn.microsoft.com/en-us/azure/data-explorer/kusto/management/ingestionbatchingpolicy
- **Retention policy**: https://learn.microsoft.com/en-us/azure/data-explorer/kusto/management/retentionpolicy

---

*Fichero 2/3 — Preparación DP-700 — Versión 1.0 (Mayo 2026)*
