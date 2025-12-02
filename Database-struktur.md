```mermaid
flowchart TB
    Decks[/"decks"/] --> DeckA["Deck A"] & DeckB["Deck B"]
    DeckA --> CardsA[/"cards"/]
    DeckB --> CardsB[/"cards"/]
    CardsA --> CardA1["Card 1"] & CardA2["Card 2"]
    CardsB --> CardB1["Card 1"] & CardB2["Card 2"]
```