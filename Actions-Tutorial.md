`ActionService` provides functions to change the state of the bot's player (such as smiley, position, etc.) To work with potions, use `PotionService`. To press keys, use `KeyService`.

## Methods
- `ChangeFace(Smiley newSmiley)`: Changes smiley to the given one.
- `MoveToLocation(int x, int y)`: Moves to the given location.
- `GetCrown()`: Gets the crown.
- `GetCoin(int count, int x, int y)`: Collects the coin at the specified point.
- `TouchPlayer(int userId, Potion reason)`: Touches the player. (Curse potion transfer)
- `TouchCake(int x, int y)`: Touches the cake at the specified point.
- `TouchDiamond(int x, int y)`: Touches the diamond at the specified point.
- `Checkpoint(int x, int y)`: Sets the checkpoint to the specified X and Y points.
- `CompleteLevel()`: Completes the current level.
- `Die()`: Makes the bot die.
- `AutoSay(AutoText text)`: Chats the given autotext.
- `WootUp()`: Gives the room a woot.
- `GodMode(bool enabled)`: Toggles god mode. (Requires the bot to have edit rights)
- `GuardianMode(bool enabled)`: Toggles guardian mode. (Requires the bot to be an EE guardian!)
- `ModMode()`: Enters mod mode. (Requires the bot to be an EE moderator!)
- `Purple(bool show)`: Toggles purple switch for the bot.