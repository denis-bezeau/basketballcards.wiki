Use this page to write up information and ideas about deck management.

## Design

Do we need a tool for this yet? Are we just going to begin with random decks?

## Technical Implementation

I think a deck as a list of cards makes sense, but it should be a class that comes with additional functionality. For instance:

* Shuffling
* Cards in deck
* Cards on table
* Discard pile
* Legality checking (maybe based on provided rule requirements)
* Add/remove ability for deck building

I think it's important that a deck always keep track of all cards that belong to it. Then we can do sanity checks against what's on the table etc to ensure integrity of the game.