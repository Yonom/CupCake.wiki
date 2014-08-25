CupCake includes a built-in permission system and commands for setting ranks for every player.

CupCake supports the following ranks by default:

- **Host:** This rank is only given to the bot console.
- **Admin:** Admins have access to absolutely everything except console-only commands. 
- **Operator:** Operators have almost the same rights as admins, but are restricted from performing certain actions on admins (kicking, banning, etc.).
- **Moderator:** This rank is temporary (reset once the user leaves the room), most level bot commands (other than setting wins for example) require this rank.
- **Trusted:** These users can kick normal users and might be able to test alpha stage commands.
- **User:** Default rank.
- **Limited:** The pre-ban stage. If there are any commands available to normal users, this group will not have access to them.
- **Banned:**  May not join the world. Does not have access to any commands.

## Setting ranks
`PermissionService` has methods to set players' ranks. To make a player be an admin, you can use the following code:
```csharp
this.PermissionService.Admin(player);
```

## Permission changes
If a player's permissions change, `ChangedPermissionEvent` gets raised. It contains 3 properties:
- `Player`: The player that got its permission changed.
- `OldPermission`: The old permission.
- `NewPermission`: The new permission.

## Offline players
Saving and loading players' rank is not a part of the CupCake api. The code that saves the player's ranks is inside `CupCake.DefaultCommands` (not a part of CupCake API). If you want to give an offline player a certain rank, it is best to wait until they next come online.