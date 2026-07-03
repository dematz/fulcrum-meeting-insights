# ADR-007: Auditoria en Google Sheets

**Estado:** Aceptado (postergado implementacion)

## Contexto
Necesitamos un registro de auditoria de todas las ejecuciones del pipeline: timestamps, estado, datos clave, URL del deck generado.

## Decision
Usar **Google Sheets Append Row** para escribir un log estructurado.

## Consecuencias
- Positivas: Zero-config, visible para no-tecnicos, editable. Sheet unico con columnas: timestamp, status, company, meeting_date, deck_url, approval_by, error.
- Negativas: No es un sistema de logging real (sin alertas, sin rotacion). Depende de disponibilidad de Google Shets API.
- Mitigacion: Texto plano registrado en Workflow Data como backup. Implementacion postergada por simplicidad del POC.
