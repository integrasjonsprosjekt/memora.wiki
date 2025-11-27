```mermaid
flowchart TB
    A(["HTTP forespørsel"]) --> B{"Handler lag"}

    B --> C{"Kortstokk Service"}
    B --> D{"Bruker Service"}

    C --> H{"Kort Service"}
    C --> E["Kortstokk Repository"]
    C --> I["Redis"]

    E --> F["Repository Implementasjon"]
    F --> G["Firebase"]

    H --> I
    H --> J["Kort Repository"]
    J --> K["Repository Implementasjon"]
    K --> G

    D --> I
    D --> L["Bruker Repository"]
    L --> M["Repository Implementasjon"]
    M --> G
```
