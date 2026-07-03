# ADR-006: Human-in-the-Loop (Checkpoint de Aprobacion)

**Estado:** Aceptado

## Contexto
Generar un deck automaticamente tiene riesgo reputacional si los datos extraidos son incorrectos o sensibles. Necesitamos un punto de aprobacion humana.

## Decision
Insertar un nodo **Wait + Webhook** despues de la validacion y antes de tocar Google APIs.

## Consecuencias
- Positivas: Humano revisa y aprueba/rechaza antes de cualquier accion externa. Evita costos innecesarios de API si se rechaza. URL de aprobacion simple (GET).
- Negativas: Dependencia de que el humano apruebe dentro del timeout configurado. Agrega latencia al pipeline (~minutos, no segundos).
- Mitigacion: Timeout configurable. Notificacion push (email/Slack) cuando llega una URL de aprobacion pendiente.
