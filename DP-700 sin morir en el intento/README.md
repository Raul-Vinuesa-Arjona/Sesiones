# DP-700 sin morir en el intento

**Flashcards, chuletas y una IA para aprender Fabric**

Sesión presentada en:

- **2º Power Platform Weekend Castilla-La Mancha** (Madridejos, Toledo, 25 y 26 de septiembre de 2026), organizado por Albacete Power BI & Fabric User Group.
- **Christmas Power Data Platform 2026**.

## De qué trata

Cómo preparé la certificación **DP-700 (Microsoft Fabric Data Engineer)** con un asistente de estudio construido con IA, después de un primer intento suspendido (651/1000, con el aprobado en 700).

### Agenda

1. **Contexto**: el diagnóstico con datos. No faltaron horas, faltó foco. Las áreas débiles fueron Administración, Real-Time y control de versiones. La hipótesis es que el problema estaba en el repaso, no en el temario.
2. **Sistema**: un asistente de estudio sobre una base de conocimiento versionada de 6 ficheros, con 7 modos de estudio. La teoría se apoya siempre en la documentación oficial de Microsoft Learn y tiene una regla anti-alucinación: si no lo sabe, lo dice.
3. **Método**: un plan por fases ordenado según las debilidades, un diario de sesiones y la medición con el practice test oficial de Microsoft Learn (del 74 % al 80 %). Cada fallo lleva a un repaso dirigido y a un nuevo test.
4. **Cierre**: un patrón replicable para cualquier certificación. El resultado final fue 740/1000.

### Los 6 componentes del asistente

| Componente | Descripción |
|---|---|
| Asistente Master | El cerebro del sistema: instrucciones, temario, plan por fases, diario de sesiones… |
| Chuleta de Decisión | Árboles de "cuándo uso qué". |
| Procesos Secuenciales | El orden correcto de los pasos. |
| Referencia KQL | Chuletas de sintaxis y patrones de consulta en Kusto (KQL). |
| Banco de Preguntas | Repositorio fijo de preguntas tipo examen por área para autoevaluarse (casi 100 preguntas). |
| Flashcards | Tarjetas de pregunta y respuesta por área, para repasar rápido y memorizar. |

### Los 7 modos de estudio

| Modo | Qué hace |
|---|---|
| 1. 📚 Teoría | Explica un tema basándose en la documentación oficial de Microsoft Learn, con comparativas, lo que suele preguntar el examen y un enlace recomendado. |
| 2. ❓ Pregunta de examen | Una pregunta tipo examen con 4 opciones, nivel de dificultad y explicación de por qué cada opción es correcta o no. |
| 3. 🔥 Simulacro express | 5 preguntas seguidas sobre un área, con puntuación y análisis de errores. |
| 4. 🗺️ Mapa conceptual | Cómo se relacionan los componentes de Fabric en un tema concreto. |
| 5. 🔍 Repaso de área débil | Modo guiado: primero evalúa lo que sabes y después refuerza lo que falta. |
| 6. ⚡ Flashcards | Tarjetas breves de pregunta y respuesta para memorizar. |
| 7. 🧩 Caso práctico | Un escenario de arquitectura en Fabric con preguntas de decisión. |

## Contenido de la carpeta

| Fichero | Descripción |
|---|---|
| `DP-700 sin morir en el intento.pptx` | Presentación de la sesión en el 2º Power Platform Weekend Castilla-La Mancha. |
| `DP-700 sin morir en el intento - CPDP 2026.pptx` | Presentación de la sesión en Christmas Power Data Platform 2026. |
| [`DP700_Asistente_Estudio_Master.md`](./DP700_Asistente_Estudio_Master.md) | El cerebro del sistema: el *system prompt* del asistente con los 7 modos de estudio, el temario por dominios, el plan de estudio por fases, los conceptos clave, los recursos, el seguimiento del progreso y el diario de sesiones. |
| [`DP700_Chuleta_Decision.md`](./DP700_Chuleta_Decision.md) | Referencia rápida de última hora: árboles de decisión ("cuándo uso X") y trampas habituales del examen. |
| [`DP700_Procesos_Secuenciales.md`](./DP700_Procesos_Secuenciales.md) | Preguntas de ordenación de pasos (*drag-and-drop*): un marco mental para resolverlas y las secuencias de Git, CI/CD, Real-Time, shortcuts, Activator, Dataflow Gen2, Mirroring, pipelines, mantenimiento Delta, governance y Monitoring. |
| [`DP700_Referencia_KQL.md`](./DP700_Referencia_KQL.md) | Chuleta de KQL: operadores esenciales, funciones de tiempo, joins, *windowing*, ingesta y políticas, comandos de gestión, patrones tipo examen y errores frecuentes. |
| [`DP700_Banco_Preguntas.md`](./DP700_Banco_Preguntas.md) | Unas 84 preguntas tipo examen repartidas en 9 áreas, con las respuestas separadas para autoevaluarte. |
| [`DP700_Flashcards.md`](./DP700_Flashcards.md) | Flashcards por área en formato tabla (pregunta a la izquierda, respuesta a la derecha) para repasar rápido. |

## Cómo usarlo

1. Abre un proyecto en tu asistente de IA (por ejemplo, un proyecto de Claude) y sube los 6 ficheros `.md` como conocimiento del proyecto.
2. Adapta la sección **CONTEXTO DEL ESTUDIANTE** del *system prompt* de `DP700_Asistente_Estudio_Master.md` a tu caso: tu nombre, tu punto de partida y tus áreas débiles.
3. Empieza cada sesión indicando el área y el modo, por ejemplo:

   ```
   Hola, soy [tu nombre]. Quiero estudiar para el DP-700.
   Hoy quiero trabajar en [ÁREA]. Modo: [MODO].
   ```

4. Registra cada sesión en el diario y añade los fallos a la chuleta y a las flashcards para cerrar el bucle de mejora.

> El contenido está anclado a la documentación oficial de Microsoft Learn en el momento en que lo preparé (2026). Contrasta siempre con el temario vigente del examen en Microsoft Learn.

## Ponente

**Raúl Vinuesa Arjona**: Associate Manager y Power BI Champion. Fundador del grupo de usuarios de Power BI y Fabric de Albacete. Certificaciones PL-300, DP-600 y DP-700.

[LinkedIn](https://www.linkedin.com/in/raulvinuesaarjona/)
