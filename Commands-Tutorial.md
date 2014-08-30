CupCake bots do not include a UI, all interaction with the bots is done through commands. `CommandService` contains methods for invoking commands. All other command API features are used with attributes.

To learn how commands are used, refer to the [Commands Documentation](Commands).

# Creating a command
The `CommandAttribute` can be used to create a new command. The following code demonstrates how you can create a new command that gets invoked when anybody says "!hi".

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
The `CorrectUsageAttribute` lets you set a message to be displayed when a command is used in a wrong way or if  `!help` is used.

```csharp
[Command("test")]
[MinArgs(1)]
[CorrectUsage("message")]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
   source.Reply("You said: {0}", message.Args[0]);
}
```
Now, if you run `!help test`, this will result in:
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
[Command("test")]
[MinArgs(1)]
[CorrectUsage("message")]
private void TestCommand(IInvokeSource source, ParsedCommand message)
{
   source.Reply("You said: {0}", message.Args[0]);
}

[EventListener]
private void OnInvoke(InvokeEvent e)
{
    
}
```

# Exceptions
To provide users with error messages, throw exceptions of type `CommandException`:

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
**Warning:** If the exception is not of type `CommandException`, the bot will crash! CupCake will only handle `CommandExceptions`!

# IInvokeSource
The `IInvokeSource` class represents a caller of a command. By using `IInvokeSource.Reply` you can reply to the caller of a command regardless of whether it was called from the console or in game or anywhere else!

It also contains properties for getting the `Name`, `Group` and the `Sender`.

# Matching players
CupCake includes built-in support for searching for specific players. This will allow your plugins to take advantage of features explained in [Commands Documentation (Players)](Commands#players).

`PlayerService.MatchPlayer` methods can be used for this purpose.

```csharp
[Command("test")]
[MinArgs(1)]
[CorrectUsage("player")]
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