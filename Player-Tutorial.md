`PlayerService` provides you information about users in the room. To do actions with your own player, use `ActionService`.

# Players
A `Player` class represents a player in the room. Players contain many properties like `Username`, `IsGod`, `Coins` and `Smiley` that allow you to get information about a specific player.

## Getting a player by UserId
The `PlayerService.TryGetPlayer` method can be used to get a player's object by its userId.
```csharp
Player player;
if (this.PlayerService.TryGetPlayer(userId, out player))
{
    // This code gets run if a player with the given Id exists.
    // Let's print their username!
    this.Logger.Log(player.Username);
}
```

## Looping through players
```csharp
foreach (Player p in this.PlayerService.Players)
{
    this.Logger.Log("{0} is in the world!", p.ChatName);
}
```

## Accessing the bot player
The bot player can be accessed through `PlayerService.OwnPlayer`.

## Player with the crown
The player currently owning the crown is stored in the `PlayerService.CrownPlayer`. This value can be `null` if there is no user with a crown. If a user with the crown leaves, this value does not become `null` and will still represent that player. Use `Player.IsDisconnected` to make sure a player is still in the room.

## Checking if a player is flying
`Player.IsGod`, `Player.IsMod`, `Player.IsGuardian` are set to true when a user enters their mode.   `Player.IsFlying` is set to true when at least one of them are set to true.

## Checking the position of a player
`Player.PosX` and `Player.PosY` tell you about the exact X and Y positions of a player.  
`Player.BlockX` and `Player.BlockY` tell you what block a player is currently one.  
**Note:** This is the block where the center of the player's smiley is currently on (i.e.: the block on which the physics apply)

## Checking if a player is a guest/has chat
`Player.IsGuest` gets whether a user is a guest or not.  
`Player.HasChat` gets whether a user is a guest or not.

## Checking if a player has the crown
`Player.HasCrown` gets whether a user is has a crown or not.  
`Player.HasSilverCrown` gets whether a user has a silver crown or not.

## Utility properties
`Player.StorageName` gets the name that should be associated with a player when saving data about a player.  
**Important:** use this value instead of `Player.Username` when working with `StoragePlatform`.  
`Player.ChatName` gets the name that would appear when a player's name is tab completed (without the colon). Use this when mentioning players in your chat messages.

# Events
`CupCake.Players` includes many events. Most of these are duplicates to similar `ReceiveEvent`s but it is recommended to use these whenever possible. PlayerEvents include a `Player` property that contains the player object for the event.

In this example, every move by any player is logged.
```csharp
[EventListener]
private void OnMove(MovePlayerEvent e)
{
    this.Logger.Log("{0} moved to X:{1} Y:{2}", e.Player.ChatName, e.Player.PosX, e.Player.PosY);
}
```

## JoinPlayerEvent vs AddPlayerEvent
`JoinPlayerEvent` is raised whenever a player is added to the players list.  
`AddPlayerEvent` is raised after receiving a `AddReceiveEvent`.  

The difference between these two is that `JoinReceiveEvent` is also raised for the bot's own player while `AddPlayerEvent` is only raised for other players. If you aren't sure, use `JoinPlayerEvent`.