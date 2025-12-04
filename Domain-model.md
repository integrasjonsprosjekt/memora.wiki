```mermaid
---
config:
  layout: elk
  look: classic
title: Memora
---
classDiagram
direction LR
class User {
    -string id
    -string name
    -string email
    -string password
}
class Deck {
    -string id
    -User owner
    -User[] shared_with
    -string title
    +share(user: User)
}
class Card {
    -string id
}
class Progress {
    -string owner
    -int easeFactor
    -float interval
    -Time due
    -int reps
    -int lapses
    -Time lastReviewed
}

class FrontBackCard {
    -string front
    -string back
}
class FillBlanksCard {
    -string question
    -string[] answers
}
class MultipleChoiceCard {
    -string question
    -Option[] options
}
class OrderedCard {
    -string question
    -string[] options
}
class Option {
    -string key
    -string value
}
User "1" --> "0..*" Deck : owns
Deck "0..*" --> "0..*" User : shared_with
Deck "1" --> "0..*" Card : contains
Card "1" --> "0..*" Progress : has
Card <|-- FrontBackCard
Card <|-- FillBlanksCard
Card <|-- MultipleChoiceCard
Card <|-- OrderedCard
MultipleChoiceCard --> "0..*" Option

```