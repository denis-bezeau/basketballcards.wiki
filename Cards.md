# Game Cards

Use this page and it's children to go over the design and technical implementation of the game cards.

## Design

We'll probably divide this up into sub pages as necessary, but for now list card types, categorizations, and ideas for specific card ideas here. Since none of this is final, just get stuff down so we can talk about it. We'll get these organized as things move along.

* Player cards
* Technique cards
* Offensive cards

## Technical implementation

As it stands right now, I think we'll need a base card class from which all others should inherit; seems pretty obvious. I'd also suggest that this _information-centric_ class not be a monobehaviour, so we can keep all "physical" object code in separate class that concentrates on positioning, moving, and behaviour of the cards the user sees on screen.

From here we can build other card types, perhaps a general categorization first, then actual cards inherit from that. I don't have access to all of James' card tyes right now, but I'd imagine a hierarchy like `Card > Technique > Break Ankles` would make sense. Then we can make easy tests like `Card is Technique` and we can enforce individual cards have certain functions based on their role in the game. As we see fit to add these, they can go in parent classes and propagate to the children as we see fit.

I want us to be very aware of this hierarchy because we are prototyping; cards are going to change a lot. Things cards are going to connect to are going to change a lot; player statistics for instance. A player card should not hold individual player statistics, rather a statistics class. That way, if we change the number or type of statistics, we don't change the card. Sorry if this seems obvious, but we should make it a priority if we want to try as many things as possible.