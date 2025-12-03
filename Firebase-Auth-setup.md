```mermaid
sequenceDiagram
    participant Bruker
    participant Frontend
    participant Firebase
    participant API

    Bruker->>Frontend: Fyller inn email/passord
    Frontend->>Firebase: Login(email/password eller Oauth)
    Firebase-->>Frontend: Returnerer ID token
    Frontend->>API: Sender request med ID token i Authorization header
    API->>Firebase: Verifiserer ID token
    Firebase-->>API: Token gyldig / ugyldig
    API-->>Frontend: Returnerer data eller 401 Unauthorized
    Frontend-->>Bruker: Viser innhold eller feilmelding
```