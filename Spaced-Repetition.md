```mermaid
flowchart TD
    A[Start] --> B{Nye kort igjen?}

    B -- Ja --> C[Studer nytt kort]
    C --> D[Sett første repetisjon]
    D --> B

    B -- Nei --> E{Repetisjoner forfalte?}

    E -- Ja --> F[Repetér mest forfalte kort]
    F --> G[Oppdater statestikk]
    G --> E

    E -- Nei --> H[Ferdig]
```