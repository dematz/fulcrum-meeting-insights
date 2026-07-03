# Plan de Trabajo — AI Engineer

---

## 1. Objetivo de la prueba

> "See how the candidate structures thinking, scopes a build, and applies tools — not whether they ship production code."

Evaluación centrada en:
- Cómo se **estructura el pensamiento** frente a un problema ambiguo.
- Cómo se **acota el alcance** (scope) de forma realista.
- Cómo se **aplican herramientas** de forma criteriosa.
- **No** se evalúa entregar código listo para producción.

**Instrucción:** documentar explícitamente supuestos y detenerse en un punto de cierre limpio.

---

## 2. Estructura oficial del entregable (4 partes)

Se definen 4 partes concretas a entregar. Este es el orden de referencia para organizar el trabajo:

### Parte 1 — Solution Architecture
- Identificar los componentes core: ingestion, processing, AI inference, formatting, storage, delivery.
- Mapear la arquitectura (diagrama o lista estructurada) con puntos de integración, dirección del dataflow, triggers/schedulers.
- Especificar servicios, plataformas, APIs/webhooks, cloud services y lenguajes a usar — **justificados por costo, flexibilidad y mantenibilidad**.

### Parte 2 — Technology Cost Estimate
- Estimar costos recurrentes mensuales: licencias de plataforma, uso de API, storage/hosting, costos por unidad (minutos de transcripción, tokens de modelo).
- **Modelar como mínimo 20 reuniones/mes**, resaltando los costos variables que escalan con volumen.
- Mostrar supuestos (duración promedio de reunión, costo por llamada) en tabla o lista breve.

### Parte 3 — The Functional Build (POC)
- Construir una versión mínima funcional: ingerir archivo de video/audio, transcribir, resumir en los elementos pedidos, generar archivo de presentación.
- **"Demonstrate the flow, not the styling"** — el foco es el flujo funcionando, no el diseño visual del deck.
- Documentar puntos de falla, supuestos y fricciones que se monitorearían si se extendiera el desarrollo.
- **Entregable:** export del workflow, mostrando qué se construyó, **dónde ocurre la revisión humana**, y **cómo surgen los errores**.

### Parte 4 — Documentation (Dual-Audience)
- **Para el cliente (no técnico):** qué hace, cómo ayuda, cómo se usa, pasos manuales si los hay, cadencia de outputs. Sin jerga técnica.
- **Para el equipo (técnico):** cómo está estructurado, dónde viven las API keys, cómo hacer troubleshooting, setup de entorno, y logging/monitoreo recomendado.

---

## 3. Instrucciones de entrega (Submission)

- Compartir un **link a una carpeta** (Google Drive, Dropbox o GitHub) con acceso **"Anyone with the link" como viewer**.
- La carpeta debe contener:
  - Arquitectura (diagrama/documento)
  - Cost sheet
  - Documentación (dual-audiencia)
  - POC: export del workflow y assets relacionados


---

## 4. Principios rectores

- **Soluciones prácticas y low-code** por encima de soluciones "muy developer".
- **No sobreingeniería**: cada componente debe justificarse.
- **Gestión de cliente / requerimientos** tan valorada como la parte técnica.
- **Metodologías ágiles / Kanban** como marco mental para justificar decisiones de alcance.
- **Optimización de costos** como eje central del entregable, no un anexo.

---

## 5. Stack definido

| Categoría | Herramienta elegida | Justificación |
|---|---|---|
| Orquestador de automatización | **n8n (Cloud)** | Mencionado explícitamente en la oferta, low-code, JSON exportable/importable, permite mezclar nodos nativos con código cuando aporta valor |
| Proveedor LLM (para esta prueba) | **OpenAI** | Definido para el reto; se documenta como intercambiable (ver ADR-004) |
| Generación de presentación | **Google Slides API + Google Drive API** (vía plantilla con placeholders) | Requisito del proyecto; evita generar slides desde cero (más simple, más auditable) |
| Autenticación Google | **OAuth 2.0** vía Google Cloud Console (Custom OAuth2 en n8n) | Requisito de la Slides API para edición de contenido |
| Lenguaje para lógica puntual | **JavaScript** (Code Node de n8n) | n8n no soporta Python nativo; JS cubre validación y transformación de payloads |
| Registro/auditoría | **Google Sheets** (Append Row) | Suficiente para trazabilidad sin construir un sistema de logging aparte |
| Notificaciones / Human-in-the-loop | **Slack o Email** (nodo nativo n8n) | Canal de aprobación y de alertas de error |
| Documentación de costos y dual-audience | **Markdown / Google Docs** | Entregable narrativo, no requiere herramienta especial |

**Herramientas alternativas mencionadas (no implementadas, solo discurso de criterio de cliente):**
- Make.com, Zapier, Power Platform → se mencionan como opciones válidas según el stack ya existente del cliente, reforzando el enfoque consultivo ("no reinvento lo que el cliente ya usa bien").

---

## 6. Infraestructura ya configurada (pre-trabajo completado)

### Google Cloud

| Campo | Valor |
|---|---|
| Proyecto | `ai-engineer-test-fulcrum` |
| APIs habilitadas | Google Slides API, Google Drive API |
| Tipo de pantalla de consentimiento | Externo |
| Estado de publicación | Prueba (Testing) — límite 100 usuarios |
| Usuario de prueba autorizado | dennizmauricio@gmail.com |
| Scope sensible | `.../auth/presentations` |
| Scope restringido | `.../auth/drive` |
| Tipo de credencial | ID de cliente de OAuth 2.0 (Aplicación web) |
| Nombre credencial | `n8n-oauth-client` |
| URI de redireccionamiento autorizado | `https://oauth.n8n.cloud/oauth2/callback` |
| Authorization URL (estándar Google) | `https://accounts.google.com/o/oauth2/v2/auth` |
| Access Token URL (estándar Google) | `https://oauth2.googleapis.com/token` |

### n8n

| Campo | Valor |
|---|---|
| Instancia | `dematz.app.n8n.cloud` |
| Tipo de plan | Cloud (free trial) |
| Tipo de credencial creada | Custom OAuth2 (Google Slides / Drive) |
| Scopes configurados en credencial | `https://www.googleapis.com/auth/drive` `https://www.googleapis.com/auth/presentations` |
| Estado de la credencial | ✅ Conectada y verificada (test de operación exitoso) |
| Advertencia esperada al autorizar | "Google no verificó esta app" → normal en modo Testing, se acepta vía "Avanzado → Ir a la app (no seguro)" |

**Pendiente antes del día de la prueba:**
- [ ] Revisar el sample transcript (`synthetic_retail_ai_transcript.txt`) para calibrar el prompt.
- [ ] Diseñar la plantilla de Google Slides con placeholders.
- [ ] Definir y probar el prompt del LLM con structured output.
- [ ] Validar flujo completo con un archivo de audio/video de prueba (para la parte de ingesta/transcripción de la Parte 3).

---

## 7. Flujo del aplicativo (end-to-end)

```mermaid
flowchart TD
    A[Ingesta: archivo de audio/video o transcript] --> T[Transcripción<br/>ej. Whisper API]
    T --> B[Nodo LLM - OpenAI<br/>Prompt estructurado, structured output JSON]
    B --> C[Code Node JS<br/>Validación y normalización del JSON]
    C -->|JSON inválido| C1[Log: status=failed] --> N1[Notificación interna de error]
    C -->|JSON válido| D[Human-in-the-loop<br/>Notificación con contenido propuesto]
    D --> L1[Log: status=pending_approval]
    D -->|Aprobado| E[Drive API: duplicar plantilla Google Slides]
    D -->|Rechazado / editar| B
    E --> F[Slides API batchUpdate<br/>Reemplazo de placeholders]
    F -->|Error| C2[Log: status=failed] --> N2[Notificación interna de error]
    F -->|Éxito| G[Notificación final<br/>stakeholder/cliente]
    G --> H[Log final: status=success, deck_url]
```

**Notas del diagrama:**
- Se incluye el paso de **transcripción** (ej. Whisper API) como parte del journey de ingesta, documentado como supuesto que puede sustituirse por un transcript ya provisto.
- Los nodos de LLM y Slides API tienen **retry nativo activado** (configuración de n8n, sin código adicional).
- El log de auditoría (Google Sheets) es un único componente que resuelve trazabilidad de éxito, trazabilidad de error, y registro del checkpoint humano.

---

## 8. Distribución Conectores Nativos vs. Code Node

| Etapa | Enfoque | Justificación |
|---|---|---|
| Trigger / ingesta | Nativo | Operación estándar, sin lógica adicional |
| Transcripción | Nativo (nodo HTTP Request a Whisper API, o asumido como input ya dado) | No requiere lógica custom |
| Llamada al LLM | Nativo (nodo oficial + structured output) | El conector ya soporta forzar JSON de salida |
| Validación del JSON del LLM | **Code (JS)** | Los conectores nativos no permiten validación condicional con fallback; blindar el flujo contra respuestas malformadas es crítico |
| Armado del payload para Slides API (`batchUpdate`) | **Code (JS)**, disparado vía HTTP Request nativo | La estructura anidada de `replaceAllText` es más rápida y mantenible en código que encadenando múltiples nodos "Set" |
| Duplicar plantilla (Drive API) | Nativo (HTTP Request / nodo Google Drive) | Operación directa, sin transformación compleja |
| Notificaciones (Slack/Email) | Nativo | Sin justificación para código |
| Log de auditoría (Sheets) | Nativo (Append Row) | Persistencia simple, sin lógica de negocio |

**Regla aplicada:** código solo cuando (a) el conector no soporta la operación, (b) se necesita blindar el flujo ante fallos del LLM, o (c) la lógica es transformación pura de datos. Todo lo demás permanece nativo.

---

## 9. Human-in-the-loop

**Punto de control crítico:** inmediatamente después de la validación del JSON del LLM, **antes** de generar el deck final.

- Razón: es el momento de mayor riesgo — antes de ese punto es solo texto crudo; después, el contenido representa a la empresa frente al cliente.
- Mecanismo: notificación (Slack/Email) con el contenido propuesto y una acción de aprobar/editar.
- Se registra en el log como `status: pending_approval` y luego se actualiza a `approved` con el usuario y timestamp.

**Punto de control opcional (mencionado, no implementado):** un segundo checkpoint más ligero antes del envío final al cliente. Se documenta como posible v2, no se construye en la prueba (evita sobreingeniería).

---

## 10. Manejo de errores y reintentos

- **Reintentos:** configuración nativa de n8n (`Retry On Fail`) activada en los nodos que dependen de servicios externos (transcripción, LLM, Slides API, Drive API).
- **Fallos persistentes (tras agotar reintentos):**
  - Se registra en el log de auditoría con `status: failed` y el paso donde ocurrió.
  - Se dispara una notificación interna (no al cliente) indicando el fallo.
- **Seguridad:** credenciales (API keys, OAuth) gestionadas vía el sistema nativo de *credentials* de n8n (encriptado), nunca hardcodeadas en nodos.

---

## 11. Selección dinámica de proveedor/modelo LLM (diseño, no implementación completa)

**Alcance para esta prueba:** se usa **OpenAI** como proveedor único (definido por el reto), pero el diseño contempla la posibilidad de intercambiar proveedor/modelo según:

- **Tamaño y complejidad del transcript** (reunión corta/simple vs. larga/compleja).
- **Balance costo/precisión** que el cliente necesite.

**Implementación en el reto:** un nodo Switch/IF simple como prueba de concepto (ej. modelo económico vs. modelo premium según longitud del transcript), sin construir un router multi-proveedor completo (evita sobreingeniería y respeta el timebox).

**Tabla comparativa (para el documento de costos):**

| Proveedor / Modelo | Costo relativo | Velocidad | Caso de uso ideal |
|---|---|---|---|
| GPT-4o-mini / Claude Haiku | Bajo | Rápido | Extracción simple (resumen, action items) en reuniones cortas |
| GPT-4o / Claude Sonnet | Medio-alto | Medio | Reuniones largas o técnicamente complejas |
| Groq (Llama) | Muy bajo | Muy rápido | Prototipado y validación con presupuesto ajustado |

---

## 12. Modelo de costos

**Supuestos base a documentar explícitamente:**

| Supuesto | Valor asumido |
|---|---|
| Volumen mensual mínimo a modelar | 20 reuniones/mes (requisito base) |
| Duración promedio de reunión | (definir tras revisar el transcript, ej. 30-45 min) |
| Costo de transcripción | por minuto de audio (ej. Whisper API) |
| Costo de LLM | por tokens de input/output, según modelo elegido |
| Costo de generación de Slides | Google Workspace/Drive API — generalmente sin costo adicional si el cliente ya tiene Workspace |
| Costo de orquestación | n8n Cloud (plan mensual) |
| Costo de storage/hosting | Google Drive (incluido en Workspace) |

**Estructura de la tabla de costos a construir:**

| Componente | Tipo de costo | Costo unitario | Costo mensual estimado (20 reuniones) |
|---|---|---|---|
| n8n Cloud | Fijo | — | — |
| OpenAI API (transcripción si aplica) | Variable (por minuto) | — | — |
| OpenAI API (LLM) | Variable (por tokens) | — | — |
| Google Workspace | Fijo/ya existente | — | — |
| **Total estimado** | | | |

**Resaltar:** cuáles costos son fijos (no escalan con volumen) vs. variables (escalan directamente con el número de reuniones).

---

## 13. ADRs (Architecture Decision Records)

### ADR-001: Uso de n8n como orquestador principal
- **Contexto:** la oferta menciona explícitamente n8n, Make.com, Zapier, Lindy.ai.
- **Decisión:** usar n8n (Cloud).
- **Razón:** exportación/importación vía JSON facilita el desarrollo asistido por IA, es rápido de configurar en cloud, y permite combinar nodos nativos con código cuando es necesario.
- **Alternativas descartadas:** Make.com (blueprints menos documentados públicamente, más fricción para generación asistida); n8n self-hosted (mayor riesgo de setup dentro del timebox disponible).

### ADR-002: Plantilla de Slides con placeholders en lugar de generación dinámica
- **Contexto:** generar un deck completo vía API definiendo posición de cada elemento es complejo y propenso a errores. Se prioriza "demonstrate the flow, not the styling".
- **Decisión:** usar una plantilla prediseñada en Google Slides con placeholders (`{{resumen}}`, `{{objetivo_1}}`, etc.) y reemplazar contenido vía `batchUpdate` / `replaceAllText`.
- **Razón:** reduce complejidad, mejora mantenibilidad, evita sobreingeniería, y es coherente con priorizar el flujo sobre el diseño visual.

### ADR-003: Google Slides en lugar de PowerPoint
- **Contexto:** se requiere "Google Slides deck".
- **Decisión:** implementar sobre Google Slides API, no PowerPoint/Office.
- **Nota:** en un caso real, se validaría con el cliente si usa Google Workspace o Microsoft 365 antes de definir el stack.

### ADR-004: OpenAI como proveedor único para la prueba, con diseño extensible
- **Contexto:** existen múltiples proveedores LLM con distintos perfiles de costo/velocidad/precisión.
- **Decisión:** usar OpenAI como proveedor para el alcance del reto; documentar el diseño como intercambiable.
- **Razón:** construir un router multi-proveedor completo excede el timebox disponible y no aporta valor al alcance definido.

### ADR-005: Validación de output del LLM vía Code Node
- **Contexto:** los LLMs pueden devolver JSON malformado o incompleto.
- **Decisión:** insertar un Code Node (JavaScript) inmediatamente después de la llamada al LLM para validar estructura y aplicar fallback controlado.
- **Razón:** los conectores nativos no ofrecen validación condicional; sin este paso, el flujo es frágil ante variabilidad del modelo.

### ADR-006: Checkpoint humano post-validación, pre-generación de deck
- **Contexto:** el contenido generado representará a la empresa frente al cliente final. Se requiere un punto de revisión humana explícito.
- **Decisión:** insertar un punto de aprobación humana entre la validación del JSON y la generación del deck.
- **Razón:** minimiza riesgo reputacional; es el punto de mayor impacto de un error con el menor costo de fricción operativa.

### ADR-007: Log único de auditoría con múltiples estados
- **Contexto:** se necesita trazabilidad de ejecución, de errores y de aprobaciones humanas.
- **Decisión:** usar una única hoja de Google Sheets con campo `status` (success / failed / pending_approval / approved) en lugar de sistemas separados.
- **Razón:** cumple el requisito de auditoría sin construir infraestructura de monitoreo adicional (evita sobreingeniería).

### ADR-008: Transcripción tratada como paso explícito pero desacoplable
- **Contexto:** la ingesta puede darse desde un archivo de audio/video o desde un transcript ya generado.
- **Decisión:** diseñar el flujo incluyendo el paso de transcripción (ej. vía Whisper API), pero documentar como supuesto que puede omitirse si el cliente ya cuenta con transcript generado por su propia herramienta (Zoom, Fireflies, etc.).
- **Razón:** cubre ambos escenarios sin asumir de más, y deja explícito el punto de entrada real usado en el POC (el transcript de muestra).

---

## 14. Etapas del proceso

### Etapa 0 — Preparación previa ✅ en curso
- [x] Configurar proyecto en Google Cloud Console.
- [x] Habilitar Google Slides API y Google Drive API.
- [x] Crear credenciales OAuth 2.0 y probarlas en n8n Cloud.
- [ ] Revisar el sample transcript real (`synthetic_retail_ai_transcript.txt`).
- [ ] Diseñar la plantilla de Google Slides con placeholders.
- [ ] Definir y probar el prompt del LLM con structured output.

### Etapa 1 — Parte 1: Solution Architecture
- Confirmar/ajustar el diagrama de arquitectura (sección 7) con datos reales del material entregado.
- Redactar la justificación de servicios por costo/flexibilidad/mantenibilidad.

### Etapa 2 — Parte 3: Functional Build / POC
*(se prioriza antes que la Parte 2 porque es la de mayor riesgo de tiempo; los costos se pueden estimar en paralelo o después con datos reales del build)*
- Configurar ingesta (transcript de muestra o archivo real).
- Configurar nodo LLM (OpenAI) con structured output.
- Implementar Code Node de validación.
- Implementar checkpoint de human-in-the-loop.
- Configurar Drive API (duplicar plantilla) y Slides API (batchUpdate).
- Activar retry nativo en nodos críticos.
- Configurar notificación final y log de auditoría (Google Sheets).

### Etapa 3 — Parte 2: Technology Cost Estimate
- Completar tabla de costos con base en el modelo de 20 reuniones/mes (sección 12).
- Separar costos fijos vs. variables.
- Incluir tabla comparativa de proveedores LLM.

### Etapa 4 — Parte 4: Documentación dual-audience
- Documento para cliente (no técnico): qué hace, cómo se usa, cadencia de outputs, pasos manuales.
- Documento para equipo técnico: estructura, ubicación de API keys, troubleshooting, setup, logging/monitoreo recomendado.

### Etapa 5 — Cierre y empaquetado
- Exportar el workflow.json de n8n.
- Documentar explícitamente supuestos, puntos de falla y fricciones no resueltas (si se llega al límite de tiempo).
- Subir todo a carpeta compartida (Drive/Dropbox/GitHub) con acceso "Anyone with the link" como viewer.
- Revisión final de todos los entregables contra el checklist de submission (sección 3).

---

## 15. Checklist de entregables finales (submission)

- [ ] Carpeta compartida con acceso "Anyone with the link" (viewer)
- [ ] **Arquitectura** — diagrama/documento (Parte 1)
- [ ] **Cost sheet** — modelo a 20 reuniones/mes, fijos vs. variables (Parte 2)
- [ ] **POC** — workflow.json exportado (Parte 3)
- [ ] **Documentación dual-audience** — cliente y técnico (Parte 4)
- [ ] Supuestos documentados explícitamente en cada sección donde falten detalles

---


