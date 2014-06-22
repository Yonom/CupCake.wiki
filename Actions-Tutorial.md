`ActionService` provides functions to change the state of the bot's player (such as smiley, position, etc.)

## Methods
- `ChangeFace(Smiley newSmiley)`: Changes smiley to the given one.
- `MoveToLocation(int x, int y)`: Moves to the given location.
- `GetCrown()`: Gets the crown.
- `GetCoin(int count, int x, int y)`: Collects the coin at the given point.
- `TouchPlayer(int userId, Potion reason)`: Touches the player. (Curse potion transfer)
- `TouchCake(int x, int y)`: Touches the cake at the given point.
- `TouchDiamond(int x, int y)`: Touches the diamond at the given point.
- `Checkpoint(int x, int y)`: Sets the checkpoint to the given X and Y points.
- `CompleteLevel()`: Completes the current level.
- `Die()`: Makes the bot die.
- `AutoSay(AutoText text)`: Chats the given autotext.
- `WootUp()`: Gives this room a woot.
- `GodMode(bool enabled)`: Enters god mode. (Requires the bot to have edit rights)
- `ModMode()`: Enters mod mode. (Requires the bot to be an EE moderator!)