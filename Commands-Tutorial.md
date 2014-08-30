CupCake bots do not include a UI, all interaction with the bots is done through commands. `CommandService` contains methods for invoking commands. All other command API features are used with attributes.

To learn how commands are used, refer to the [Commands documentation](Commands).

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
**Important:** Make sure to read the [Commands documentation](Commands) for choosing the MinGroup value. Usually, you can set most commands' minimum group to `Group.Moderator` unless they are too dangerous and can cause permanent damage.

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

# Guidelines for CorrectUsageAttribute
- Use a single word per parameter
-- If this is not possible, use camelCasing (e.g. "thisIsALongDescription")
- Wrap optional parameters in brackets (e.g. "[kickReason]")
- If there are multiple ways to use a command, use multiple CorrectUsageAtrributes!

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