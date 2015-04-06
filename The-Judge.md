I didn't want to call it the referee and give Christian chills, but this is the moderator for game. State validation as James called it in his doc. Hopefully we can get some discussion and ideas down here.

## Technical Implementation

The Judge needs to keep track of several things:
* Game State
* Possession
* Current Score
* Player Turn 
* Time Remaining

You guys can help me out here, but I was trying to think about an open way to create states that define what is happening in a game. A way that allows us to reorder states or substitute in new ones without having to discard or break existing ones. Some of the other things James mentioned in the basic requirements document were card drawing and resolution. I feel like depending on possession and player turn, we can determine a game state which will hold rules on what is allowed to happen in the game. These should probably be as granular as possible so that we can swap them out, or skip from one to another depending on a game situation. This means game systems can simply query the game state for things like `.CanPlayCard` or `.StateDuration` and have simple starting and ending functions if necessary.

How we move between states isn't as clear to me. It seems like each state would know what action has to be completed for it to end and provide a result, but where we go next needs to be decided in another way. I initially thought the states would decide themselves, but that would create too much dependency if we change their organization. So a graph of some sort is probably in order. I know there might be some tools that would provide a visual interface for doing this sort of thing, or we could always just code up a system that wraps the states in a node that allows for connections from one state to another. Suggestions are welcome if you guys have used something tried and true for this.

I'll be adding a base class for the states as an initial example.