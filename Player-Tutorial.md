`PlayerService` provides you information about users in the room. To do actions with your own player, use `ActionService`.

## Players
A `Player` class represents a player in the room. Players contain many properties like `Username`, `IsGod`, `Coins` and `Smiley` that allow you to get information about a specific player.

# Getting a player by UserId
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

# Accessing the bot player
The bot player can be accessed through `PlayerService.OwnPlayer`.

# Player with the crown
The player currently owning the crown is stored in the `PlayerService.CrownPlayer`. This value can be `null` if there is no user with a crown. If a user with the crown leaves, this value does not become `null` and will still represent that player. Use `Player.IsDisconnected` to make sure a player is still in the room.