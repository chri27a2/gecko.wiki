insert overview of code structure and class diagram

```mermaid
classDiagram
    class Card {
        + Suit : suit
        + int : number
        + bool : isFaceUp
        + Color : color
        + void : flip()
    }
    
    class Suit{
    <<enumeration>>
        CLUBS
        DIAMONDS
        HEARTS
        SPADES
    }

    class Color{
        <<enumeration>>
        BLACK
        WHITE
    }
    
    Card -- Suit
    Card -- Color
```