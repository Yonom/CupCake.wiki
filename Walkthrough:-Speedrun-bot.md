Welcome, CupCake coder!  

The goal of this tutorial is to show you how easy it is to write bots with CupCake. You will learn the basics of the API and will be able to start writing your own unique bot in just a few minutes!  

#Prerequisite 
Make sure to follow the instructions in the [New Plugin Tutorial](https://github.com/Yonom/CupCake/wiki/New-Plugin-Tutorial) first to create a new project.  

#Coding the bot
Our goal is to create a bot that assists you in measuring your times in speedruns. Let's start! 

We begin by creating a new class called `SpeedrunBot`.
```csharp
using System;
using CupCake;
using CupCake.Command;
using CupCake.Command.Source;
using CupCake.Players;

namespace Speedrun
{
    public class SpeedrunBot : CupCakeMuffin
    {
        protected override void Enable()
        {
            Logger.Log("SpeedrunBot started.");
        }
    }
}
```

Then we add the functions for two commands "!start" and "!stop":
```csharp
[Command("start")]
private void StartCommand(IInvokeSource source, ParsedCommand message)
{
}

[Command("stop")]
private void StopCommand(IInvokeSource source, ParsedCommand message)
{
}
```
*CupCake automatically detects these two methods and calls them whenever somebody says "!start" or "!stop"!*

Now, lets write the actual code.
```csharp
[Command("start")]
private void StartCommand(IInvokeSource source, ParsedCommand message)
{
    Player player = source.ToPlayerInvokeSource().Player;
    player.Set("StartTime", DateTime.Now);
    source.Reply("A timer has been started for you!");
}
```
Here, we first call `source.ToPlayerInvokeSource()`. This converts our `IInvokeSource` into a `PlayerInvokeSource`. IInvokeSource can be a player, the console or anything else, so it doesn't have a Player variable. That's why we need to first convert it. Again, CupCake detects that your command can only be used ingame and if you try to run the command from the console you get an error:
```
[12:00:00] > start
[12:00:00] (Message) <Speedrun> Error: You must call this command as a player.
```
What happens next is that we save the current time in the player's object using the `Set` function. Later, we retrieve this value and compare it with the current time to see how much time has passed since they started their speed run.
We also inform the player using the `source.Reply` function.

```
[12:00:00] (Message) <processor> !start
[12:00:00] (Message) <processor> <Speedrun (@Processor)> A timer has been started for you!
```
Time to implement the !stop function:
```csharp
[Command("stop")]
private void StopCommand(IInvokeSource source, ParsedCommand message)
{
    Player player = source.ToPlayerInvokeSource().Player;
    DateTime startTime = player.Get<DateTime>("StartTime");
    TimeSpan timePassed = DateTime.Now.Subtract(startTime);
    source.Reply(@"Your time: {0:hh\:mm\:ss}!", timePassed);
}
```
This time, we use the Get function to receive the time we stored. We then substract that time from the current time to know how much time has passed. We inform the user using `source.Reply`.  
Notice how timePassed is inserted in the output with our specified formatting (hh:mm:ss)? This works the same was String.Format does, and you can find more info on the MSDN page [http://msdn.microsoft.com/en-us/library/system.string.format(v=vs.100).aspx](http://msdn.microsoft.com/en-us/library/system.string.format%28v=vs.100%29.aspx).

We might want to add a small feature to automatically call `!stop` when players collect the crown:

```csharp
[EventListener]
private void OnCrown(CrownPlayerEvent e)
{
    CommandService.InvokeFromPlayer(e.Player, new ParsedCommand("stop"));
}
```
CupCake detects this method and calls the method once a player collects a crown. CupCake contains more than 100 events for every possible thing that could happen in EE!  
Using CommandService, we can simulate a command excecution.

#Overview
Here is the final code:

```csharp
using System;
using CupCake;
using CupCake.Command;
using CupCake.Command.Source;
using CupCake.Core;
using CupCake.Players;

namespace Speedrun
{
    public class SpeedrunBot : CupCakeMuffin
    {
        protected override void Enable()
        {
            Logger.Log("SpeedrunBot started.");
        }

        [Command("start")]
        private void StartCommand(IInvokeSource source, ParsedCommand message)
        {
            Player player = source.ToPlayerInvokeSource().Player;
            player.Set("StartTime", DateTime.Now);
            source.Reply("A timer has been started for you!");
        }

        [Command("stop")]
        private void StopCommand(IInvokeSource source, ParsedCommand message)
        {
            Player player = source.ToPlayerInvokeSource().Player;
            DateTime startTime = player.Get<DateTime>("StartTime");
            TimeSpan timePassed = DateTime.Now.Subtract(startTime);
            source.Reply(@"Your time: {0:hh\:mm\:ss}!", timePassed);
        }

        [EventListener]
        private void OnCrown(CrownPlayerEvent e)
        {
            CommandService.InvokeFromPlayer(e.Player, new ParsedCommand("stop"));
        }
    }
}
```

See how easy it was? Now it's **your** turn to create something awesome with CupCake!