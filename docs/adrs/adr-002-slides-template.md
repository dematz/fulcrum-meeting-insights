# ADR-002: Template-based Generation de Slides

**Estado:** Aceptado

## Contexto
Necesitamos generar un deck de Google Slides a partir de datos estructurados. Dos opciones: (A) crear slides desde cero via API, (B) usar una plantilla con placeholders y reemplazar texto.

## Decision
Usar **Template con placeholders** (opcion B).

## Consecuencias
- Positivas: El deck resultante es editable en Google Slides. No requiere diseno programatico. La plantilla puede ser disenada por un no-tecnico.
- Negativas: Limitado a reemplazo de texto (`replaceAllText`). No se pueden agregar/eliminar slides dinamicamente. Si el template cambia (se borra un placeholder), el batchUpdate falla.
- Mitigacion: Template versionado en assets/ del repo.
