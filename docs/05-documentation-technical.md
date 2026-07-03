# Documentacion Tecnica — Fulcrum AI Meeting Intelligence Pipeline

## Setup Inicial

### Requisitos

- Cuenta en n8n Cloud (https://app.n8n.cloud) o instancia propia
- API Key de OpenAI (https://platform.openai.com/api-keys)
- Cuenta de Google con API de Slides y Drive habilitadas
- Template de Google Slides (ID: `1cngkMhLEul-2-Mx5PKo4odbRW6-z-wMFipzV0zWNRas`)

### Post-clone: Importar y configurar el workflow

1. Clonar el repositorio.
2. En n8n, ir a **Workflows → Add Workflow → Import from File**.
3. Seleccionar `workflow/fulcrum-workflow.json`.
4. n8n mostrara un dialogo de **credenciales faltantes**. Configurar:

   **OpenAI API Key** — en el nodo "Call OpenAI", property `headerParameters`:
   - Reemplazar `YOUR_OPENAI_API_KEY` con tu API key real

   **Google OAuth2** — en los nodos "Copy Template" y "Apply Slides Update":
   - Crear una credencial tipo **Custom OAuth2** en n8n
   - Client ID y Secret desde Google Cloud Console
   - Scopes: `https://www.googleapis.com/auth/drive` y `https://www.googleapis.com/auth/presentations`
   - Nombrar la credencial **"Google account"** (debe coincidir con el nombre referenciado en el JSON)
   - Consent screen en modo Testing (autorizar tu email como tester)
   - Callback URI: la que n8n genera automaticamente

5. Verificar que el template `1cngkMhLEul-2-Mx5PKo4odbRW6-z-wMFipzV0zWNRas` existe en tu Google Drive (o crear uno propio y actualizar el ID en el nodo "Copy Template").

### Nota sobre credenciales en el export

El JSON exportado (`fulcrum-workflow.json`) NO contiene valores de API keys ni tokens OAuth. La API key de OpenAI fue reemplazada por `YOUR_OPENAI_API_KEY`. Las credenciales Google OAuth2 se referencian por nombre — al importar, n8n pedira mapearlas a credenciales existentes de tu instancia.

## Estructura del Workflow

### Nodos

| # | Nodo | Tipo | Proposito |
|---|---|---|---|
| 1 | Manual Trigger | Trigger | Inicia el workflow |
| 2 | Input Transcript | Code Node | Almacena el transcript como variable |
| 3 | Build Body | Code Node | Arma payload para OpenAI |
| 4 | Call OpenAI | HTTP Request | POST a OpenAI API con raw body |
| 5 | Validate Output | Code Node | Parsea JSON, aplica defaults |
| 6 | Prepare Approval | Code Node | Agrega resumeUrl al payload |
| 7 | Human Approval | Wait/Webhook | Checkpoint de aprobacion |
| 8 | Build Slides Payload | Code Node | Mapea datos validados a slidesData |
| 9 | Copy Template | HTTP Request | POST a Drive API para copiar template |
| 10 | Build Slides Update | Code Node | Arma requests de replaceAllText |
| 11 | Apply Slides Update | HTTP Request | POST a Slides API batchUpdate |

### Formato de OpenAI Response

```json
{
  "status": "ok",
  "company": "Nombre Cliente",
  "meeting_date": "2025-01-15",
  "duration_minutes": 45,
  "participants": ["Nombre1", "Nombre2"],
  "summary": "Texto del resumen ejecutivo...",
  "objectives": [
    {"objective": "Meta", "detail": "Detalle", "priority": "Alta"}
  ],
  "actionItems": [
    {
      "id": 1,
      "action": "Hacer X",
      "owner": "Persona",
      "deadline": "2025-01-20",
      "priority": "Alta",
      "status": "Pendiente"
    }
  ],
  "risks": [
    {"risk": "Riesgo X", "severity": "Alta", "mitigation": "Plan B"}
  ],
  "metrics": [
    {"metric": "KPI", "value": "95%", "target": "98%", "status": "on_track"}
  ],
  "impact": "Texto del business impact...",
  "hoursSaved": 10,
  "nextSteps": [
    {"step": "Paso 1", "owner": "Persona", "timeframe": "1 semana"}
  ]
}
```

### Placeholders en Template

| Placeholder | Fuente | Tipo |
|---|---|---|
| `{{COMPANY}}` | OpenAI response | String |
| `{{meeting_date}}` | OpenAI response | String |
| `{{duration_minutes}}` | OpenAI response | String |
| `{{participants}}` | OpenAI response | String (join) |
| `{{summary}}` | OpenAI response | String |
| `{{objectives}}` | OpenAI response | String |
| `{{actionItems}}` | OpenAI response | String |
| `{{risks}}` | OpenAI response | String |
| `{{metrics}}` | OpenAI response | String |
| `{{impact}}` | OpenAI response | String |
| `{{hoursSaved}}` | OpenAI response | String |
| `{{nextSteps}}` | OpenAI response | String |

## Manejo de Errores

| Escenario | Comportamiento |
|---|---|
| OpenAI devuelve JSON invalido | Validate Output marca `status: failed`, workflow se detiene |
| Campos faltantes en JSON | Validate Output aplica defaults, `status: ok_with_defaults` |
| Aprobacion rechazada | Workflow vuelve a Build Body para reintentar |
| Google Drive API timeout | Retry nativo (1s, 3 max) |
| Slides API batchUpdate falla | Retry nativo (1s, 3 max) |
| Placeholder no encontrado | Slides API responde con error — verificar template |

## Troubleshooting

**Problema:** `"Code Node language must be 'JavaScript'"`  
**Solucion:** En el Code Node, property `language` debe ser `"JavaScript"` (con J mayuscula, sin comillas en el selector).

**Problema:** `fetch is not defined` en Code Node  
**Solucion:** n8n sandbox no tiene `fetch`. Usar HTTP Request node para llamadas externas.

**Problema:** Slides API responde 404  
**Solucion:** Verificar que el endpoint use `https://slides.googleapis.com/v1/presentations/{id}:batchUpdate` (con dos puntos, no slash).

**Problema:** `replaceText` falla con TYPE_MISMATCH  
**Solucion:** Los valores deben ser strings. Usar `String(valor)`.

## ADRs Relacionados

- ADR-001: n8n como orquestador
- ADR-002: Template-based slides
- ADR-005: Validacion en Code Node
- ADR-006: Human-in-the-loop
- ADR-008: Transcripcion desacoplada
