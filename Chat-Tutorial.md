CupCake provides you with an API to send chat messages. These chat messages will be formatted automatically to make all chat messages by the bot consistent.

## About Chatter
`Chatter` provides you with methods that allow you to send EE chat messages and also run EE commands. 

### Features
- Chatter automatically adds a delay between chats to prevent the bot from sending too many chat messages. 
- If a given chat message is longer than 80 characters, it is split in smaller parts. 
- If the same message is trying to be sent for the 5th time, a dot is added in the front of the message to bypass the anti-spam system of EE.

### Functions
This is the list of methods the `Chatter` contains:
- `Send(string msg)`: Sends the specified chat message without formatting.
- `Chat(string msg)`: Sends the specified chat message with the current chat style.
- `Reply(string username, string msg)`: Sends the specified message to the specified user.
- `Kick(string username)`: Kicks the specified user (`/kick <username>`).
- `Kick(string username, string reason)`: Kicks the specified user with the specified message (`/kick <username> <reason>`).
- `KickGuests`: Silently kicks all guests (`/kickguests`).
- `LoadLevel`: Loads the level to the latest saved version (`/loadlevel`).
- `Reset`: Resets all the users' positions (`/reset`).
- `GiveEdit(string username)`: Gives the specified user edit rights in the world (`/giveedit <username>`).
- `RemoveEdit(string username)`: Removes the edit rights of the specified user in the world (`/removeedit <username>`).
- `Respawn`: Respawns the bot (`/respawn`).
- `RespawnAll`: Respawns all the users in the world (`/respawnall`).
- `Kill(string username)`: Kills the specified user (`/kill <username>`).
- `KillAll`: Kills all the users in the world (`/killemall`).
- `Teleport(string username)`: Teleports the specified user to the client's location (`/teleport <username>`).
- `Teleport(string username, int x, int y)`: Teleports the specified user to the specified coordinates (`/teleport <username> <x> <y>`).
- `Mute(string username)`: Mutes the specified user (`/mute <username>`).
- `Unmute(string username)`: Unmutes the specified user (`/unmute <username>`).
- `ReportAbuse(string username, string reason)`: Reports the specified user with the specified reason (`/reportabuse <username> <reason>`).
- `PotionsOn(params Potion[] potions)`: Enables the given potions (`/potionson <potion1> <potion2> ...`).
- `PotionsOff(params Potion[] potions)`: Disables the given potions (`/potionsoff <potion1> <potion2> ...`).

## Examples
[TODO]