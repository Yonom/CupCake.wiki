All communication between the different parts of CupCake, and also with plugins, is done through the central events system of CupCake.

# Events
An event is a class that inherits from the `Event` class. There can only be one event type per class.  
Here are some examples of Events included in CupCake's API:  
- `JoinPlayerEvent`: Raised when a player is added to the player's list.
- `InitReceiveEvent`: Raised when the bot has received the "init" message from EE.
- `ClearWorldEvent`: Raised when the room is cleared.
- `ChangedPermissionEvent`: Raised once a player's rank has been changed.

# EventsManager
The `EventsManager` class is a class which allows a `CupCakeMuffin` or `CupCakeService` to listen to events and also raise them. An `EventsManager` instance is created for every `CupCakeMuffin`/`CupCakeService` instance and can be accessed from `this.Events`. It holds a list of registered events for a specific plugin. Once a plugin is disabled, all command handlers are automatically removed and there is no need to do so manually.

## Properties
- `EventsPlatform`: Returns the underlying EventsPlatform.

## Methods
- `Bind<T>(EventHandler<T> callback, EventPriority priority = EventPriority.Normal)`: Registers the given event handler and enables it.
- `Contains<T>(EventHandler<T> callback)`: Returns whether the handler has been registered.
- ` TryGetBinding<T>(EventHandler<T> callback, out IBinding binding)`: Tries to get the IBinding object for the given event handler.
- `Raise<T>(T eventArgs)`:

#Binding to an event using attributes (Recommended method)
Just by simply adding the `[EventListener]` line to a method in your `CupCakeMuffin`, you will bind to an event. The last parameter of the method must be the Event class you are listening for. You might also optionally include a `sender` parameter of type `object` as the first parameter.  
This is an example code that praises every player who gets the crown in your room:
```csharp
using CupCake;
using CupCake.Players;

namespace CrownAnnouncer
{
    public class CrownAnnouncer : CupCakeMuffin
    {
        protected override void Enable()
        {
        }

        [EventHandler]
        private void OnCrown(CrownPlayerEvent e)
        {
            this.Chatter.Reply(e.Player.Username, "Congrats, you have completed this level!");
        }

        // Or
        //[EventHandler]
        //private void OnCrown(object sender, CrownPlayerEvent e)
        //{
        //    this.Chatter.Reply(e.Player.Username, "Congrats, you have completed this level!");
        //}
    }
}
```
# Binding to an event manually
If it is not possible to know what event to listen on, you can use the `EventsManager` to bind to an event dynamically.  
The `EventsManager.Bind<T>(EventHandler<T> handler, EventPriority priority = EventPriority.Normal)` is the method to use in these situations. 
The same example above can be also written in this way as well:
```csharp
using CupCake;
using CupCake.Players;

namespace CrownAnnouncer
{
    public class CrownAnnouncer : CupCakeMuffin
    {
        protected override void Enable()
        {
            this.Events.Bind<CrownPlayerEvent>(this.OnCrown);
        }

        private void OnCrown(object sender, CrownPlayerEvent e)
        {
            this.Chatter.Reply(e.Player.Username, "Congrats, you have completed this level!");
        }
    }
}
```

# Creating and raising your own events
To create an event, simply inherit from the Event class located in `CupCake.Core.Events`.
```csharp
using CupCake.Core.Events;

namespace EventsDemo
{
    public class SimpleEvent : Event
    {
        public int Number { get; set; }

        public SimpleEvent(int number)
        {
            this.Number = number;
        }
    }
}
```

Here is a simple plugin that demonstrates both listening to and raising our `SimpleEvent`:
```csharp
using CupCake;
using CupCake.Core.Log;
using CupCake.Messages.Receive;

namespace EventsDemo
{
    public class EventsDemo : CupCakeMuffin
    {
        protected override void Enable()
        {
        }

        [EventListener]
        private void OnInit(InitReceiveEvent e)
        {
            // Raise a new SimpleEvent, with its number variable set to this room's woots
            int number = e.TotalWoots;
            this.Events.Raise(new SimpleEvent(number));
        }

        [EventListener]
        private void OnSimpleEvent(SimpleEvent e)
        {
            // Log the number of woots received.
            this.Logger.Log(LogPriority.Debug, "Number of woots: " + e.Number);
        }
    }
}
```

# Advanced Usage
## Event priorities
The following priorities exist:  
- Highest
- High
- Normal
- Low
- Lower

The event handlers for every command will be run in in the following order: Highest, High, Normal, Low, Lowest.  
Most CupCake components add their listener with the priority of "High". To change a variable in an event, you should listen to it with a priority of Highest.

The following code demonstrates this:
```csharp
[EventListener(EventPriority.Highest)]
// or
this.Events.Bind<InitReceiveEvent>(this.OnInit, EventPriority.Highest);
```