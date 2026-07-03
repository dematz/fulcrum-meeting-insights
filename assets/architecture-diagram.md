# Architecture Diagram

> GitHub renders Mermaid natively. View this file on GitHub to see the diagram.

```mermaid
flowchart TD
    subgraph Input
        A[Transcript<br/>(texto plano)]
    end

    subgraph "n8n Workflow"
        B[Code Node<br/>Input Transcript]
        C[Code Node<br/>Build Body]
        D[HTTP Request<br/>OpenAI API]
        E[Code Node<br/>Validate Output]
        F[Code Node<br/>Prepare Approval]
        G[Wait / Webhook<br/>Human Approval]
        H[Code Node<br/>Build Slides Payload]
        I[HTTP Request<br/>Drive API: Copy]
        J[Code Node<br/>Build Slides Update]
        K[HTTP Request<br/>Slides API: batchUpdate]
        L[HTTP Request<br/>Sheets API: Audit<br/><i>postergado</i>]
    end

    subgraph External
        M[OpenAI<br/>gpt-4o-mini]
        N[Google Drive]
        O[Google Slides]
        P[Google Sheets]
    end

    subgraph "Humano"
        Q[Operador<br/>aprueba/rechaza]
    end

    A --> B --> C --> D --> M
    M --> D --> E --> F --> G
    G -->|Rechazado| C
    G -->|Aprobado| Q
    Q --> H --> I --> N
    N --> J --> K --> O
    K --> L --> P
```

## Flujo Simplificado

```
Transcript → OpenAI → Validacion → Aprobacion Humana → Drive Copy → Slides Update → Deck Listo
```
