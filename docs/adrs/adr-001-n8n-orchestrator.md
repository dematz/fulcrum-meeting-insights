# ADR-001: n8n como Orquestador del Pipeline

**Estado:** Aceptado

## Contexto
Necesitamos un orquestador que conecte APIs externas (OpenAI, Google Drive, Google Slides) con logica condicional, aprobacion humana, y logging. Se selecciona n8n como plataforma de orquestacion.

## Decision
Usar **n8n Cloud** como plataforma de orquestacion.

## Consecuencias
- Positivas: Low-code reduce tiempo de desarrollo. Exportable a JSON para control de versiones. Nodos nativos para HTTP, Google, Sheets, Wait/Webhook.
- Negativas: Dependencia de plataforma (n8n). El sandbox de Code Node no tiene `fetch` ni `require('https')`. Costo fijo mensual del plan Starter ($20).
- Mitigacion: Workflow exportado en JSON protege contra vendor lock-in. Logica critica en Code Node con JS simple y documentado.
