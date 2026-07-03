# ADR-004: OpenAI con Proveedor Intercambiable

**Estado:** Aceptado

## Contexto
Se define OpenAI como LLM inicial, pero el diseno debe permitir cambiar de proveedor sin reescribir el pipeline.

## Decision
Usar **HTTP Request node** para llamar a OpenAI, manteniendo la URL y payload como parametros modificables.

## Consecuencias
- Positivas: Para cambiar de proveedor se edita la URL, headers y body template en el nodo HTTP Request. No tocar Code Nodes.
- Negativas: El formato de response es especifico de OpenAI. Migrar a otro LLM requiere modificar el Code Node Validate Output para adaptarse al schema del nuevo proveedor.
- Mitigacion: Validate Output usa defaults y esquema generico. Un adapter Code Node puede transformar responses de otros proveedores.
