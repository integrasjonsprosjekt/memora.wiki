```mermaid
flowchart TD
    Decks@{ shape: procs} --> C["Deck A"] & D["Deck B"] 
    C --> C_cards["Cards (A)"] 
    D --> D_cards["Cards (B)"] 
    C_cards@{ shape: procs} 
    D_cards@{ shape: procs}
```