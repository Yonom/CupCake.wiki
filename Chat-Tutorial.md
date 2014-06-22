CupCake provides you with an API to send chat messages. These chat messages will be formatted automatically to make all chat messages by the bot consistent.

## About Chatter
`Chatter` provides you with methods that allow you to send EE chat messages and also run EE commands. 

### Features
- `Chatter` automatically adds a delay between chats to prevent the bot from sending too many chat messages. 
- If a given chat message is longer than 80 characters, it will be split in smaller parts. 
- If the same message is trying to be sent for the 4th time, a dot is added in the front of the message to bypass the anti-spam system of EE.

### Properties
- `ChatService`: Returns the underlying ChatService.

### Methods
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
- `ChangeVisibility(bool visible)`: Changes the visibility of the room (`/visible <visible>`).

## Important things to consider
- You first have to receive an InitReceiveEvent, before you are able to send any chat messages.
- Most of the `Chatter` functions only work if the bot is the world owner.

## Examples
### Hello World
```csharp
using CupCake;
using CupCake.Messages.Receive;

namespace ChatDemo
{
    public class HelloWorld : CupCakeMuffin
    {
        protected override void Enable()
        {
            this.Events.Bind<InitReceiveEvent>(this.OnInit);
        }

        private void OnInit(object sender, InitReceiveEvent e)
        {
            this.Chatter.Chat("Hello World!");
        }
    }
}
```
Output: `<ChatDemo> Hello World!`

### Welcome everyone!
```csharp
using CupCake;
using CupCake.Players;

namespace ChatDemo
{
    public class WelcomeBot : CupCakeMuffin
    {
        protected override void Enable()
        {
            this.Events.Bind<JoinPlayerEvent>(this.OnJoin);
        }

        private void OnJoin(object sender, JoinPlayerEvent e)
        {
            this.Chatter.Reply(e.Player.Username, "Welcome to this world!");
        }
    }
}
```
Output: `<ChatDemo (@Processor)> Welcome to this world!`

## Advanced Usage
### Changing the chat prefix for a plugin
The chat prefixes (along with log prefixes) normally default to your class's namespace. If you want to alter this behavior, there are two options:
#### Change the chat prefix for an assembly (Recommended)
This changes the prefixes for all `CupCakeMuffin`/`CupCakeService` classes in the project.

1. In solution explorer, navigate to `AssemblyInfo.cs` located under `Properties`.
2. Add the following line somewhere in the file:
```csharp
[assembly: PluginName("CupCake")]
```

#### Change the chat prefix for a single class
This method is **NOT recommended** and should only be used if the above method can not be used in your case.

1. Add the following code to the `CupCakeMuffin`/`CupCakeService` where you want to change the prefix.

```csharp
protected override string GetName()
{
    return "New Prefix";
}
```

***

### Changing the chat format (For all plugins)
If you want to change the chat format of every CupCake message, you can replace the `IChatSyntaxProvider` of the `ChatService` with your own.
Here is an empty template to use for this purpose:

```csharp
using CupCake.Chat;

namespace ChatDemo
{
    public class NewChatSyntaxProvider : IChatSyntaxProvider
    {
        public string ApplyChatSyntax(string chat, string chatName)
        {
            // Normal chats
        }

        public string ApplyReplySyntax(string chat, string chatName, string playerName)
        {
            // When replying to a specific person
        }

        public string ApplyKickSyntax(string chatName, string playerName, string reason)
        {
            // Format used for the kick message
        }
    }
}
```

To make CupCake use `NewChatSyntaxProvider` instead of its original SyntaxProvider, you can use the following code in `Enable()`:
```csharp
protected override void Enable()
{
    this.Chatter.ChatService.SyntaxProvider = new NewChatSyntaxProvider();
}
```