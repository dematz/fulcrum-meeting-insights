# Fulcrum AI — Meeting Transcript to Google Slides Pipeline

Pipeline que toma un transcript de reunion comercial, extrae informacion estructurada via OpenAI, agrega un punto de aprobacion humana, y genera un deck editable de Google Slides.

Stack: **n8n Cloud** + **Google Slides API** + **OpenAI (gpt-4o-mini)**

---

## Como navegar este repositorio

| Si buscas... | Archivo |
|---|---|---|
| Diagrama de arquitectura + justificacion de componentes | [`docs/01-solution-architecture.md`](./docs/01-solution-architecture.md) |
| Costos mensuales estimados (20 reuniones) | [`docs/02-technology-cost-estimate.md`](./docs/02-technology-cost-estimate.md) |
| Que se construyo en el POC y como probarlo | [`docs/03-poc-guide.md`](./docs/03-poc-guide.md) |
| Documentacion para el cliente (no tecnica) | [`docs/04-documentation-client.md`](./docs/04-documentation-client.md) |
| Documentacion tecnica (setup, troubleshooting) | [`docs/05-documentation-technical.md`](./docs/05-documentation-technical.md) |
| Decisiones de arquitectura (ADRs) | [`docs/adrs/`](./docs/adrs/) |

## Estructura del repositorio

```
fulcrum/
├── README.md                        ← Este archivo
├── docs/
│   ├── 01-solution-architecture.md  ← Parte 1: Arquitectura
│   ├── 02-technology-cost-estimate.md  ← Parte 2: Costos
│   ├── 03-poc-guide.md              ← Parte 3: Guia del POC
│   ├── 04-documentation-client.md   ← Parte 4: Documentacion cliente
│   ├── 05-documentation-technical.md   ← Parte 4: Documentacion tecnica
│   └── adrs/
│       └── adr-001 ... 008.md       ← Decisiones de arquitectura
├── assets/
│   ├── fulcrumai-template.pptx      ← Plantilla Google Slides
│   └── architecture-diagram.md      ← Diagrama Mermaid
├── workflow/
│   └── fulcrum-workflow.json        ← Export del workflow n8n
└── samples/
    ├── synthetic_retail_ai_transcript.txt  ← Transcript usado en POC
    └── sample-output-deck.json            ← Ejemplo del output generado
```

## Estado del POC

- [x] Workflow funcional extremo a extremo (transcript → Slides deck)
- [x] Validacion de JSON con defaults para campos faltantes
- [x] Aprobacion humana via URL (Wait/Webhook)
- [x] Reemplazo de 12 placeholders en template via Slides API
- [x] Workflow exportado (`workflow/fulcrum-workflow.json`)
- [x] Repositorio git inicializado
- [x] Video demo: [Fulcrum AI POC - Screen Share](https://drive.google.com/file/d/1-I7ZzLxUXZXbK68sExvAZYIQ41IP5QIs/view?usp=drive_link)

