# ADR-005: Validacion y Defaults en Code Node

**Estado:** Aceptado

## Contexto
OpenAI puede devolver JSON malformado, incompleto, o con campos faltantes. Necesitamos validar antes de continuar.

## Decision
Usar un **Code Node JavaScript** para parsear el JSON raw, verificar `status`, y aplicar defaults para campos faltantes.

## Consecuencias
- Positivas: Control total sobre la validacion. Defaults garantizan que el pipeline no se rompe por omision de campos. Log claro del estado (`ok`, `ok_with_defaults`, `failed`).
- Negativas: Codigo en n8n no se exporta correctamente al importar JSON (bug conocido). El usuario debe pegar el JS manualmente.
- Mitigacion: Codigo fuente del Code Node documentado en workflow-steps/ para copiar manualmente.
