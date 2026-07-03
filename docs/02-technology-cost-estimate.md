# Technology Cost Estimate — Fulcrum AI Meeting Intelligence Pipeline

## Supuestos Base

| Supuesto | Valor |
|---|---|
| Volumen mensual | 20 reuniones/mes (requisito base) |
| Duracion promedio de reunion | 30 min |
| Modelo LLM | GPT-4o-mini (costo eficiente) |
| Input tokens promedio por reunion | ~3,000 tokens (transcript) |
| Output tokens promedio por reunion | ~1,500 tokens (JSON estructurado) |
| Transcripcion | Asumida externa (Zoom, Fireflies, etc.) — no incluida en costo |
| Google Workspace | Asumido existente en el cliente |
| n8n Cloud | Free trial durante POC, plan Starter post-POC |

## Desglose de Costos Mensuales (20 reuniones)

### Costos Fijos

| Componente | Costo mensual | Notas |
|---|---|---|
| n8n Cloud (Starter) | $20.00 | Plan base con 5000 ejecuciones/mes. Suficiente para 20 reuniones + overhead. |
| Google Workspace | $0.00 | Asumido ya contratado por el cliente. |
| **Total Fijo** | **$20.00** | |

### Costos Variables

| Componente | Unidad | Costo unitario | Cantidad mensual | Costo mensual |
|---|---|---|---|---|
| OpenAI GPT-4o-mini (input) | 1M tokens | $0.15 | 60,000 tokens (3,000 x 20) | $0.009 |
| OpenAI GPT-4o-mini (output) | 1M tokens | $0.60 | 30,000 tokens (1,500 x 20) | $0.018 |
| Google Slides API | request | $0.00 | 20 decks (batchUpdate) | $0.00 |
| Google Drive API | request | $0.00 | 20 copies | $0.00 |
| Google Sheets API | request | $0.00 | 20 rows | $0.00 |
| **Total Variable** | | | | **~$0.03** |

### Total Estimado

| Tipo | Monto |
|---|---|
| Costos fijos | $20.00/mes |
| Costos variables (20 reuniones) | $0.03/mes |
| **Total estimado** | **~$20.03/mes** |

## Escalabilidad

### Costo por reunion adicional

| Componente | Costo adicional |
|---|---|
| OpenAI (input + output) | ~$0.0014 |
| n8n (dentro del plan) | $0.00 (hasta 5000 ejecuciones) |
| APIs Google | $0.00 |
| **Total por reunion extra** | **~$0.0014** |

### Proyecciones por volumen

| Volumen | Costo OpenAI | n8n | Total |
|---|---|---|---|
| 20 reuniones/mes | $0.03 | $20.00 | $20.03 |
| 50 reuniones/mes | $0.07 | $20.00 | $20.07 |
| 100 reuniones/mes | $0.14 | $20.00 | $20.14 |
| 500 reuniones/mes | $0.68 | $50.00 (plan Growth) | $50.68 |

## Tabla Comparativa de Proveedores LLM

| Proveedor / Modelo | Costo input (1M tokens) | Costo output (1M tokens) | Velocidad | Caso de uso ideal |
|---|---|---|---|---|
| GPT-4o-mini | $0.15 | $0.60 | Rapido | Extraccion simple en reuniones cortas |
| GPT-4o | $2.50 | $10.00 | Medio | Reuniones largas o tecnicamente complejas |
| Claude Haiku | $0.25 | $1.25 | Rapido | Alternativa economica a OpenAI |
| Claude Sonnet | $3.00 | $15.00 | Medio | Analisis profundo de contenido |
| Groq (Llama 3) | $0.08 | $0.08 | Muy rapido | Prototipado y validacion con presupuesto ajustado |

**Nota:** Para el POC se uso GPT-4o-mini. El diseno permite intercambiar proveedor sin modificar la arquitectura (ver ADR-004).

## Observaciones

1. **El costo dominante es n8n Cloud**, no el LLM ni las APIs de Google.
2. **OpenAI representa <0.2% del costo total** a 20 reuniones/mes.
3. **Migrar a n8n self-hosted** eliminaria el costo fijo mensual (~$20/mes) pero agregaria costo de infraestructura (~$5-10/mes en VPS) y overhead de mantenimiento.
4. **El plan Starter de n8n** cubre 5000 ejecuciones/mes — suficiente para 20 reuniones + flujos auxiliares. Si el volumen supera ~200 reuniones/mes, se necesitaria el plan Growth ($50/mes).
