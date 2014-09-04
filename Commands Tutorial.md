CupCake bots do not include a UI, all interaction with the bots is done through commands. `CommandService` contains methods for invoking commands. All other command API features are consumed through attributes.

To learn how commands are used, refer to the [Commands Documentation](Commands).

# Creating a command
The `CommandAttribute` can be used to create a new command. The following code demonstrates how you can create a new command that gets invoked when anybody says `!test`.

```csharp
[Command("test")]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
   source.Reply("Hello world!");
}
```
Note that the defined method above contains two parameters `source` and `message`, these are required and will be discussed later.

## Restricting command access
The `MinGroupAttribute` can be used to restrict the access to a certain command.

```csharp
[Command("test")]
[MinGroup(Group.Moderator)]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
   source.Reply("Hello world!");
}
```
Now, only people ranked Moderator or higher will be able to run this command.  

**Important:** Make sure to read the [Commands Documentation (Permissions)](Commands#permissions) for choosing the MinGroup value. Usually, you can set most commands' minimum group to `Group.Moderator` unless they are too dangerous and can cause permanent damage.

## Setting a minimum number of arguments
The `MinArgsAttribute` can be used to prevent a command from being called if there aren't enough parameters provided.
```csharp
[Command("test")]
[MinArgs(1)]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
   source.Reply("You said: {0}", message.Args[0]);
}
```

## Providing help
The `CorrectUsageAttribute` lets you set a message to be displayed when a command is used in a wrong way or if  [`!help`](Commands#help-command-moderator) is used.

```csharp
[Command("test")]
[MinArgs(1)]
[CorrectUsage("message")]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
   source.Reply("You said: {0}", message.Args[0]);
}
```
Now, if you run `!help test`, it will result in:
```csharp
PROCESSOR: <MyBot> Command usage: !test message
```

### Guidelines for CorrectUsageAttribute
- Use a single word per parameter
-- If this is not possible, use camelCasing (e.g. "thisIsALongDescription")
- Wrap optional parameters in brackets (e.g. "[kickReason]")
- If there are multiple ways to use a command, use multiple CorrectUsageAtrributes!

## Overriding commands (Advanced)
It is possible to replace a command with another one if you **really** need to.  
`HighPriorityAttribute` allows your command to reliably run before any other command with the same name does.

```csharp
[Command("kick")]
[CorrectUsage("")]
[HighPriority]
private void KickCommand(IInvokeSource source, ParsedCommand message)
{
   source.Reply("The kick command has been disabled. Muhahahahaha!");
}

[EventListener]
private void OnInvoke(InvokeEvent e)
{
    // This method is run whenever a command is called.

    if (String.Equals(e.Message.Type, "kick", StringComparison.OrdinalIgnoreCase))
    {
        // Ignore the warning that there is already a command with the same name.
        e.IgnoresDuplicateWarning = true;
    }
}
```
**Warning:** Make sure you really, really, really need to do this. This can cause serious incompatibility issues.

## Creating command handlers that are not automatically loaded
`LabelAttribute` works just like `CommandAttribute` with the exception that it is not automatically registered. This command can later be registered through the `Commands` object. (More documentation is found below.) 

# Exceptions
To provide users with error messages, throw exceptions of type `CommandException`:

```csharp
[Command("test")]
[CorrectUsage("")]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
   if (source.Group > Group.User)
   {
       throw new CommandException("Moderators are not allowed to use this command!");
   }
   
   // Do stuff here (this will only run if the user doesn't have any mod rights!)
}
```
**Warning:** If the exception is not of type `CommandException`, the bot will crash! CupCake will only handle `CommandExceptions`!

# IInvokeSource
The `IInvokeSource` class represents a caller of a command. By using `IInvokeSource.Reply` you can reply to the caller of a command regardless of whether it was called from the console or in game or anywhere else!

It also contains properties for getting the `Name`, `Group` and the `Sender`.

There are multiple types of IInvokeSource. The following types are included in the CupCake API:
- `PlayerInvokeSource`
- `ConsoleInvokeSource`
- `ExternalInvokeSource`

## Getting the player that called a command
Because an `IInvokeSource` does not always represent a player in EE, it contains no `Player` property.  
To get the player that called a command, you must call the `IInvokeSource.ToPlayerInvokeSource` extension method to convert it into a `PlayerInvokeSource` first. 

```csharp
[Command("test")]
[CorrectUsage("")]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
   var caller = source.ToPlayerInvokeSource().Player;
   if (caller.IsGod)
   {
       throw new CommandException("Not allowed to run this command in god mode!");
   }
   
   // Do stuff here (this will only run if the user is not in god mode!)
}
```

Note that if the test command is run from the console, `source.ToPlayerInvokeSource()` will throw a `InvalidInvokeSourceCommandException` which will abort the command excecution as well.

# ParsedCommand
A `ParsedCommand` is a string that is broken into arguments.

## Accessing the original command
Use `ParsedCommand.Source` to get the original string that was used to generate the command. This does not include the prefix. (i.e. "!")

## Accessing the arguments
- `ParsedCommand.Args` array contains every argument that a command has. 
- The command label is stored in `ParsedCommand.Type`.  
- `ParsedCommand.Count` will return the number of arguments this command has.

*Example:* `new ParsedCommand("kick somebody Hacker.")` will result in `{ Type = "kick", Args = ["somebody", "Hacker."], Count = 2 }`.

- The `ParsedCommand.GetInt` method can be used to get an integer at the specified position. This will throw a `CommandException` if it fails.  
- The `ParsedCommand.GetTrail` will get a string made of all parameters after the specified index added together with spaces. Useful for getting values of parameters that can contain spaces.  
*Example:* `string reason = new ParsedCommand("kick somebody Please, do not hack.").GetTrail(1);` will be equal to `"Please, do not hack."`,

# Matching players
CupCake includes built-in support for searching for specific players. This will allow your plugins to take advantage of features explained in [Commands Documentation (Players)](Commands#players).

`PlayerService.MatchPlayer` method can be used for this purpose.

```csharp
[Command("test")]
[MinArgs(1)]
[CorrectUsage("player")]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
   var player = this.PlayerService.MatchPlayer(message.Args[0]);
   this.Chatter.Reply(player.Username, "Test!");
}
```
## Offline support
Some commands can work even if there is no player online. There is a second version of `MatchPlayer` that does not throw an exception if the player was not found. Here is an example:
```csharp
[Command("test")]
[MinArgs(1)]
[CorrectUsage("player")]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
   this.PlayerService.MatchPlayer(message.Args[0],
       player =>
       {
           // This code is run if the player is online
           source.Reply("Found {0}!", player.Username);
       },
       username =>
       {
           // This code is run if the player isn't online
           source.Reply("{0} is offline. :(", username);
       });
}
```

# CommandService
CommandService is responsible for raising `InvokeEvent` events.
## Properties
- `CommandService.CommandPrefix`: Gets or sets what character every command in game must start with.
- `CommandService.ResponseMinGroup`: The minimum Group you must have before the bot starts giving you feedback about commands that do not exist.

## Invoking commands
### As a plugin
```csharp
This simulates a command call from a plugin. 
var source = new ExternalInvokeSource(this, Group.Host, "MyAwesomePlugin",
    (pluginName, message) =>
    {
        this.Logger.Log("{0}: {1}", pluginName, message);
    });
this.CommandService.Invoke(source, new ParsedCommand("test"));
```
### As a player
This simulates a command call from a player. 

```csharp
// Example 1
this.CommandService.InvokeFromPlayer(player, new ParsedCommand("test"));

// Example 2
this.CommandService.InvokeFromPlayer(player, Group.Admin, new ParsedCommand("test"));
```
In the first example, the command might fail if the user does not have enough rights to call the test command.  
In the second example however, we will override the player's rank and the call should always work.

### As the console
This simulates a command call from the console. 

```csharp
// Example 1
this.CommandService.InvokeFromPlayer(new ParsedCommand("test"));

// Example 2
this.CommandService.InvokeFromPlayer(Group.User, new ParsedCommand("test"));
```

In the first example, the command will run with `Group.Host` rights.  
In the second example, the command will run with `Group.User` rights.

# CommandManager
The `CommandManager` class of every CupCakeMuffin is stored in the `Properties` property. It contains methods for enabling, disabling and editing commands.

## Example: Removing Commands
```csharp
[Command("test")]
[CorrectUsage("(this command can be run only once!)")]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
    this.Commands.Remove(this.TestCommand);
}
```

## Example: Renaming Commands
```csharp
[Command("test")]
[CorrectUsage("")]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
    ICommand command;
    if (this.Commands.TryGetCommand(this.TestCommand, out command))
    {
        command.Labels[0] = "surprise";

        source.Reply("!test was renamed to !surprise.");
    }
}
```