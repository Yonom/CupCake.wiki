To communicate with a CupCake bot, you must use commands. Commands can be provided by Plugins you install, but CupCake itself also has its own list of commands. For example, if you are building a map with a group of people, all you need is just vanilla CupCake without any plugins and everyone in your team will be able to save the map at any time.

## Calling Commands
The following syntax is used for calling commands:  
`label [argument1] [argument2] [...]`

The `label` part determines what command will be executed.  
`arguments` can be passed to commands to provide them with additional data. Usually, providing too many arguments results those being ignored.

### Prefixes
Inside the game, you must prefix command executions with a character (typically `!`). When calling commands from other sources (the UI, for example), this prefix must be omitted.

### Possible Errors
- If no command registered in the bot can handle a specific `label` this results in an error message which looks similar to this:  
`<Bot (@Username)> Unknown command.`
- If the calling user does not have enough rights to execute a command, the following message will be displayed:  
`<Plugin (@Username)> You are not allowed to run this command!`
-  If a command requires more arguments than it was given, its output will look like this:  
`<Plugin (@Username)> Too few arguments. Correct usage: !label arg1`
- Other errors are displayed in the following format:  
`<Plugin (@Username)> Error: Error message...`

## Permissions
CupCake supports the following ranks by default:

- **Host:** This rank is only given to the bot console.
- **Admin:** Admins have access to absolutely everything except console-only commands. 
- **Operator:** Operators have almost the same rights as admins, but are restricted from performing certain actions on admins (kicking, banning, etc.).
- **Moderator:** This rank is temporary (reset once the user leaves the room), most level bot commands (other than setting wins for example) require this rank.
- **Trusted:** These users can kick normal users and might be able to test alpha stage commands.
- **User:** Default rank.
- **Limited:** The pre-ban stage. If there are any commands available to normal users, this group will not have access to them.
- **Banned:**  May not join the world. Does not have access to any commands.

## Common argument types
### Strings
Strings are the most simple type of arguments. They can represent a name, or any abstract text. If they are the last argument in the arguments list, they might also accept spaces in them, making them useful for providing reasons when banning people, for example.

### Integers
Numbers, can range from -2,147,483,648 to 2,147,483,647.

### Players
Many commands can do actions on players. These usually require you to specify the player's username. There following rules are applied when searching for players:

1. CupCake will try to find players whose names start with the given input. (The length of this input may not be smaller than two characters)
2. If the player's username contains repeating characters (e.g. `SPAAAAAAAAAM`) CupCake will also try to match the input with the trimmed version of the username (`SPAAAM`).
3. If no player is found, or if more than one player is found, an error will be displayed.
4. If only one player matches the criteria, it will be chosen.

CupCake also supports the following modifiers which alter the behavior of the searching algorithm:

- **`@`:** Adding `@` before the actual username (eg. `@processor`), makes CupCake search for people with the exact name, instead of those whose names start with it. (Please note that rule number 2 from above still applies)
- **`~`:** Adding `~` to the left side of an input, makes CupCake use the first player it finds instead of returning an error if more than two players are found. (Useful if a player has joined the room multiple times with the same username)

### Intervals
An interval is requested by certain commands like `!tempban`. It represents a duration of time from now.
Here are some examples:

- `2`: Represents two days
- `15:00` Represents 15 hours
- `00:30` Represents 30 minutes
- `00:00:50` Represents 50 seconds
- `5.12:00` Represents five days and twelve hours

#### Advanced usage
The following is the formatting used to parse Intervals.

`[-]{ d | [d.]hh:mm[:ss[.ff]] }`

- `-` An optional minus sign, which indicates a negative interval.
- `d` Days, ranging from 0 to 10675199.
- `hh` Hours, ranging from 0 to 23.
- `mm` Minutes, ranging from 0 to 59.
- `ss` Optional seconds, ranging from 0 to 59.
- `ff` Optional fractional seconds, consisting of one to seven decimal digits.

### Smileys
Either a smiley ID or one of these:

- Smile
- Grin
- Tongue
- Happy
- Annoyed
- Sad
- Crying
- Wink
- Frustrated
- Shades
- Devil
- Inquisitive
- Ninja
- Santa
- Worker
- BigSpender
- Superman
- Surprise
- Indifferent
- Girl
- NewYear2010
- Coy
- Wizard
- FanBoy
- Terminator
- ExtraGrin
- Bully
- Commando
- Kissing
- Bird
- Bunny
- Diamond
- FireWizard
- ExtraTongue
- Postman
- Templar
- Angel
- Nurse
- Vampire
- Ghost
- Frankenstein
- Witch
- Indian
- Pilgrim
- Pumpkin
- LitPumpkin
- Snowman
- Reindeer
- Grinch
- Maestro
- Sigh
- Robber
- Police
- Pirate
- Viking
- Karate
- Cowboy
- Diver
- Tanned
- Propeller
- HardHat
- GasMask
- Robot
- Peasant
- Soldier
- Blacksmith
- Lol
- Laika
- Alien
- Astronaut
- BirthdayHappy
- BirthdaySmile
- BirthdayGrin
- BirthdayTongue
- Cannonball
- Monster
- Skeleton
- MadScientist
- Headhunter
- Safari
- Archaeologist
- NewYear2013
- Winter
- FireDemon
- Bishop
- Zombie
- Bruce
- Unit
- Spartan
- Helen
- MooMoo
- Scarecrow
- DarkWizard
- KungFuMaster
- Fox
- NightVision
- SummerGirl

### Potions
Either a potion ID or one of these:

- RedAura
- BlueAura 
- YellowAura
- Jump
- Fire        
- Curse
- Protection
- Zombie
- Respawn
- Levitation
- Flaunt
- Solitude

### Autotexts
Either the text ID or one of these:

- Hi
- Bye
- Help
- Thanks
- Come
- Stop
- Yes
- No
- Right
- Left

## Default commands
CupCake includes a large list of commands that are automatically included in every CupCake bot.
Commands that accept a player as their first argument, usually have an alias with the `player` prefix (for example: `!tele player` or `!teleplayer player`

### Utility commands
#### `!hi` / `!hello` / `!ping` (Moderator)
These commands simply reply with a basic message such as "Hello!" or "Pong!". They are used to make sure the bot is still alive.

#### `!help command` (Moderator)
The `!help` command returns the command usage for a specific command.  
**Example:** `!help kick` -> `<CupCake (@Username)> Command usage: !kick player [reason]`

#### `!say text` (Moderator)
Makes the bot send the given chat message.  
**Example:** `!say Hello world!` -> `<username> Hello world!`

#### `!sayraw text` (Admin)
Makes the bot send the given chat message without any prefixes. This command is admin-only as it allows you to run commands that normally would require you to have a higher permission (ex. `!sayraw !admin username`).  
**Example:** `!say /loadlevel` -> `/loadlevel`

### Permission commands
Permission commands also support editing offline players' ranks. If the given player is not found, instead of outputting an error, the rank of the player is changed from the database.  
All ranks, except moderators are saved in the database. Players with the rank of Moderator or higher, usually automatically get edit rights (if the bot itself is owner).  
**Note:** You are only allowed to change ranks of players ranked *lower* than yourself.

#### `!admin player` (Host)
Changes the rank of a player to admin.

#### `!op player` (Admin)
Changes the rank of a player to operator.

#### `!mod player` (Operator)
Changes the rank of a player to moderator.  
**Note:** This rank is not permanent and only lasts for the current playing session of a player. If the player was an Operator or higher before, their permanent rank will be changed to User. Trusted players won't lose their rank.

#### `!user player` (Operator)
Changes the rank of a player to user.  
The aliases `!unban`, `!unlimit`, `!unmod`, etc.  also exist.

#### `!limit player` (Operator)
Changes the rank of a player to limited.

#### `!ban player [reason]` (Operator)
Bans a player, with a reason if provided. Also kicks the given player if they are online.

#### `!tempban player timeout [reason]` (Operator)
Temporarily bans a player, with a reason if provided. `timeout` is an interval. Also kicks the given player if they are online.

### Owner commands
These commands work only if the bot account is the owner of the world. 
If they accept a player as their first argument, this player may not be ranked *higher* than the caller. If the first argument is optional, it will otherwise default to the caller.

#### `!kick player [reason]` (Trusted)
Kicks the player with the given reason. If no reason is provided, the reason will default to `Tsk tsk tsk`.  
**Example:** `!kick processor` -> `/kick processor <username> Tsk tsk tsk`

#### `!kill [player]` (Moderator)
Kills the player.  
**Example:** `!kill processor` -> `/kill processor`

#### `!giveedit [player]` (Moderator)
Gives edit to the player.  
**Example:** `!giveedit processor` -> `/giveedit processor`

#### `!removeedit [player]` (Moderator)
Takes edit from the player.  
**Example:** `!removeedit processor` -> `/removeedit processor`

#### `!tele [player] [target]` / `!teleport player [target]` (Moderator)
Teleports a player to the given target. If no target is specified, it will default to yourself. If run from the bot console, it will teleport you to the bot itself.  
**Example:** `!tele processor thebot` -> `/tele processor 25 184`

#### `!tele player x y` / `!teleport player x y` (Moderator)
Teleports a player to the given location.  
**Example:** `!tele processor 10 10` -> `/tele processor 10 10`

#### `!mute player` (Host)
Mutes the given player.  
**Example:** `!mute processor` -> `/mute processor`

#### `!unmute player` (Host)
Mutes the given player.  
**Example:** `!unmute processor` -> `/unmute processor`

#### `!reportabuse player reason` (Host)
Reports the given player for abuse.  
**Example:** `!reportabuse processor He sucks.` -> `/reportabuse processor He sucks.`

#### `!clear CLEAR` (Moderator)
Clears the world. The second parameter must be "CLEAR" in all caps.

#### `!reset` (Moderator)
Resets everyone in the room.

#### `!loadlevel` (Moderator)
Loads the map from its saved version.

#### `!save SAVE` (Operator)
Saves the current state of the room. The second parameter must be "SAVE" in all caps.

#### `!setkey key` (Host)
Sets the room key.

#### `!killall` / `!killemall` (Moderator)
Kills everyone in the room.

#### `!respawnall` (Moderator)
Respawns everyone in the room.

#### `!potionson potion1 [potion2 [...]]` (Moderator)
Enables a set of potions.

#### `!potionsoff potion1 [potion2 [...]]` (Moderator)
Disables a set of potions.

#### `!visible isVisible` (Moderator)
Sets the visibility of the room.

### Misc

#### `!shutdown` / `!end` (Admin)
Terminates the bot.

#### `!restart` (Admin)
Restarts the bot.

#### `!access [key]` (Moderator)
Tries to gain edit access using the given key.

#### `!autosay text` (Moderator)
Make the bot say the given autotext.

#### `!blue` / `!green` / `!red` (Moderator)
Presses the provided key.

#### `!completelevel` (Moderator)
Completes the level.

#### `!die` (Moderator)
Dies.

#### `!getcrown` (Moderator)
Gets crown.

#### `!givewoot` / `!wootup` (Moderator)
Gives a woot.

#### `!setsmiley smiley` (Moderator)
Sets the bot's smiley.

#### `!usepot potion` / `!usepotion potion` (Operator)
Consumes a potion of given type.

#### `!godmode [enabled]` (Moderator)
Enters or leaves god mode. If `enabled` is left empty, god mode will be toggled. (Requires the bot to have edit access)

#### `!modmode` (Moderator)
Enters mod mode. (Requires the bot to be an EE moderator!)

#### `!killroom` (Operator)
Kills the room! (Requires the bot to be an EE moderator!)