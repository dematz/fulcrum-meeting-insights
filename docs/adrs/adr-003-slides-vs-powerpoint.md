# ADR-003: Google Slides vs PowerPoint

**Estado:** Aceptado

## Contexto
Se requiere Google Slides como plataforma de presentacion. Sin embargo, analizamos ambas opciones para justificar la decision.

## Decision
Usar **Google Slides API**.

## Consecuencias
- Positivas: API REST nativa. Integracion directa con Google Drive (copia de template). Acceso desde cualquier lugar. Colaboracion en tiempo real.
- Negativas: Requiere OAuth2. Depende de Google Cloud Console para credenciales. Limitaciones de quota (sin impacto a 20 reuniones/mes).
- Comparativa: PowerPoint requires Microsoft Graph API y licencias 365. Mayor complejidad sin beneficio claro frente al requisito del proyecto.
