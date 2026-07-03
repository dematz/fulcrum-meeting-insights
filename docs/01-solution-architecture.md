# Solution Architecture — Fulcrum AI Meeting Intelligence Pipeline

## Diagrama de Arquitectura

```mermaid
flowchart TD
    A[Ingesta: transcript de reunión] --> B[Code Node JS<br/>Input Transcript]
    B --> C[Code Node JS<br/>Build Body]
    C --> D[HTTP Request<br/>OpenAI API - gpt-4o-mini]
    D --> E[Code Node JS<br/>Validate Output]
    E -->|JSON invalido| F[Log: status=failed]
    E -->|JSON valido| G[Code Node JS<br/>Prepare Approval]
    G --> H[Human Approval<br/>Wait / Webhook]
    H -->|Rechazado| C
    H -->|Aprobado| I[HTTP Request<br/>Drive API: Copy Template]
    I --> J[Code Node JS<br/>Build Slides Payload]
    J --> K[Code Node JS<br/>Build Slides Update]
    K --> L[HTTP Request<br/>Slides API: batchUpdate]
    L --> M[Google Sheets<br/>Audit Log]
    M --> N[Notificacion<br/>Email / Slack]
```

## Flujo de Datos

```
Transcript (texto)
  → JSON estructurado (OpenAI)
    → JSON validado + defaults
      → Payload de aprobacion
        → Slide IDs (Drive API)
          → requests de reemplazo (Slides API)
            → Deck final + Log
```

## Componentes Core

| Componente | Tecnologia | Justificacion |
|---|---|---|
| Orquestador | n8n Cloud | Low-code, exportable JSON, mezcla nodos nativos + codigo cuando aporta valor. Mencionado explicitamente en la oferta. |
| Proveedor LLM | OpenAI (gpt-4o-mini) | Definido por el reto. Costo eficiente (~$0.15/1M input tokens). Intercambiable por diseno (ver ADR-004). |
| Generacion de Slides | Google Slides API + Drive API | Template con placeholders evita generar slides desde cero (ADR-002). |
| Autenticacion Google | OAuth 2.0 via n8n | Custom OAuth2 con scopes de Drive y Presentations. Consent screen en modo testing. |
| Logica condicional | Code Node (JavaScript) | Validacion de JSON, defaults, armado de payloads. Solo donde los conectores nativos no alcanzan (ADR-005). |
| Human-in-the-loop | Wait + Webhook (n8n) | Checkpoint post-validacion, pre-generacion de deck. Punto de revision explicito (ADR-006). |
| Auditoria | Google Sheets (Append Row) | Log unico con estados success/failed/pending_approval (ADR-007). |
| Notificaciones | Slack o Email (n8n nativo) | Alerta de error y notificacion de deck generado. |
| Transcripcion | Whisper API / asumida como input | Paso desacoplable (ADR-008). En el POC se parte de transcript ya generado. |

## Puntos de Integracion

1. **n8n → OpenAI**: HTTP Request con API Key en headers. Structured output via sistema de mensajes.
2. **n8n → Google Drive API**: POST a `/copy` con OAuth2. Duplica plantilla y retorna nuevo ID.
3. **n8n → Google Slides API**: POST a `:batchUpdate` con OAuth2. Reemplaza placeholders en el deck copiado.
4. **n8n → Google Sheets**: Append Row. Registro de auditoria.
5. **Humano → n8n**: Webhook callback via URL de aprobacion.

## Decisiones de Diseno Clave

- **Template-based Slides**: Se uso plantilla con placeholders (`{{COMPANY}}`, `{{summary}}`, etc.) en lugar de generar slides desde cero. Reduce complejidad y mantiene el deck editable.
- **Code solo donde necesario**: Validacion y armado de payload en JS; todo lo demas en nodos nativos (HTTP Request, Wait, Google Sheets).
- **Checkpoint humano temprano**: La aprobacion ocurre antes de tocar Google APIs, minimizando costo y riesgo reputacional.
- **Manejo de errores**: Retry nativo en nodos externos (OpenAI, Drive, Slides). Log de fallos con estado failed.
