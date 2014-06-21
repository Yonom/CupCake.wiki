To output text visible only to the bot owner, you can use the Logging API.

## About Logger
The `Logger.Log` method can be used to output text to the GUI.

## Log priorities
The following priorities exist:
- **Debug:** Messages with this priority will only be shown if a debugger is attached.
- **Message:** Informational messages.
- **Warning:** Inform the user of something unusual.
- **Error:** Something went wrong.

## Example
The following program will output "Test message" only if run from inside visual studio.
```csharp
using CupCake;
using CupCake.Core.Log;

namespace LogDemo
{
    public class TestLog : CupCakeMuffin
    {
        protected override void Enable()
        {
            this.Logger.Log(LogPriority.Debug, "Test message");
        }
    }
}
```

## Advanced Usage
### Listening for other plugins' logs
The `Logger.LogPlatform.LogReceived` event is raised every time a message is logged.
### Changing the log prefix for a plugin
This works exactly the same way as chat prefixes do. Please visit the [Chatter Tutorial](https://github.com/Yonom/CupCake/wiki/Chat-Tutorial#changing-the-chat-prefix-for-a-plugin) for an explanation on how to archive this.