# POC Guide — Fulcrum AI Meeting Intelligence Pipeline

> **Estado:** Funcional. El workflow se ejecuta de extremo a extremo: transcript → OpenAI → validacion → aprobacion humana → Google Slides con datos reales.

## Que se Construyo

Un workflow de n8n con los siguientes pasos:

```mermaid
flowchart LR
    A[Manual Trigger] --> B[Input Transcript]
    B --> C[Build Body]
    C --> D[Call OpenAI]
    D --> E[Validate Output]
    E --> F[Prepare Approval]
    F --> G[Human Approval<br/>Wait / Webhook]
    G -->|Aprobado| H[Build Slides Payload]
    G -->|Rechazado| C
    H --> I[Copy Template<br/>Drive API]
    I --> J[Build Slides Update]
    J --> K[Apply Slides Update<br/>Slides API]
```

## Demo

1. **Trigger:** Ejecutar el workflow manualmente en n8n.
2. **Input:** Pegar el transcript de ejemplo en `samples/synthetic_retail_ai_transcript.txt`.
3. **Procesamiento:** El workflow llama a OpenAI y extrae: objetivos, action items, riesgos, metricas, impacto, hoursSaved, nextSteps.
4. **Aprobacion:** Llega una URL de aprobacion. Al abrirla, se genera el deck.
5. **Resultado:** Un deck de Google Slides editable con 6 slides pobladas con datos reales de la reunión.

## Enlaces

- **n8n Cloud:** https://dematz.app.n8n.cloud
- **Template ID:** `1cngkMhLEul-2-Mx5PKo4odbRW6-z-wMFipzV0zWNRas`
- **Transcript de prueba:** `samples/synthetic_retail_ai_transcript.txt`
- **Workflow export:** `workflow/fulcrum-workflow.json`

## Checklist de Verificacion

- [ ] Nodo Call OpenAI retorna JSON valido con `status.ok`
- [ ] Validation Code Node aplica defaults si faltan campos
- [ ] URL de aprobacion se genera correctamente
- [ ] Al aprobar, Google Drive crea copia del template
- [ ] Slides API reemplaza los 12 placeholders
- [ ] El deck resultante se puede editar manualmente

## Archivos de Referencia

| Archivo | Proposito |
|---|---|
| `assets/fulcrumai-template.pptx` | Plantilla con placeholders |
| `workflow/fulcrum-workflow.json` | Export completo del workflow (importar en n8n) |
