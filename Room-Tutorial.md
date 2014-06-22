`RoomService` stores metadata about the room you are currently inside. Please note that the contents of a room (blocks, etc) are stored in `WorldService`. To access data related to potions, use `PotionService`. Pressing keys can be done through `KeyService`

## Properties
- `WorldName`: A string representing the name of the world.
- `Owner`: A string representing the username of the owner.
- `Plays`: An integer representing the number of plays of the world.
- `CurrentWoots`: An integer representing the current amount of 'woots' the world has.
- `TotalWoots`: An integer representing the total amount of 'woots' the world has.
- `AccessRight`: Represents the bot's access right to the current world. (Owner or Edit)
- `Encryption`: Gets the room's token used when sending some messages. (Rot13)
- `GravityMultiplier`: A double representing the gravity multiplier of the current world.
- `IsTutorialRoom`: A boolean representing whether the current world is a Tutorial World.
- `InitComplete`: A boolean representing whether the init message has been received.
- `JoinComplete`: A boolean representing whether the join process has completed.

## Methods
- `Access(string roomKey)`: Tries to gain access by using the given room key.
- `ChangeKey(string newKey)`: Changes the level's edit key. (Requires owner rights)
- `Clear()`: Clears the level. (Requires owner rights)
- `Save()`: Saves the level. (Requires owner rights)
- `SetAllowPotions(bool allowed)`: Sets whether potions are allowed or not. (Requires owner rights)
- `SetName(string newName)`: Changes the room name. (Requires owner rights)
- `KillRoom()`: Kills the room. (Requires bot to be an EE moderator)

## Events
- `AccessRoomEvent`: Raised whenever the `AccessRight` has been changed.
- `MetaRoomEvent`: Raised whenever the room's metadata (name/plays/woots/etc.) are changed.
- `JoinCompleteRoomEvent`: Raised when the bot has finished joining the room. (Init message received, all players added, crown set)