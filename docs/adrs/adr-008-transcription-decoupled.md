# ADR-008: Transcripcion Desacoplada del Pipeline

**Estado:** Aceptado

## Contexto
El pipeline comienza con un transcript de reunion. La transcripcion (audio → texto) puede hacerse con diferentes herramientas: Whisper API, Zoom nativo, Fireflies, Otter.ai, etc.

## Decision
**Desacoplar** la transcripcion del pipeline. El input del workflow es texto plano (el transcript ya procesado).

## Consecuencias
- Positivas: El pipeline no depende de un proveedor de transcripcion especifico. Se puede integrar cualquier herramienta post-procesando su output. Simplicidad en el POC.
- Negativas: Requiere un paso manual o externo para obtener el transcript. No hay trazabilidad del audio original.
- Mitigacion: En el futuro se puede agregar un nodo inicial de audio processing (Whisper API via HTTP Request) sin cambiar el resto del pipeline. Documentado como mejora futura.
