These are the guidelines we recommend you to follow when writing bots for CupCake.

### Delays and timers
- No `Thread.Sleep()`! We strongly recommend you to avoid writing code with thread whenever possible. Use the async/await keywords in .NET 4.5 instead. (e.g. `async Task.Delay(100)`)
- When using custom threads, it is recommended to execute all interactions with CupCake on the main thread of CupCake (using `SynchronizePlatform`). **UPDATE:** Most of the API is thread-safe now.

### Working with special classes
- Add the "Event" suffix to every `Event` class.
- Add the "Command" suffix to every `Command` class.
- Do not instantiate `CupCakeMuffinParts`. Use the `EnablePart()` method of `CupCakeMuffin` instead.
- Do not instantiate `Commands`. Use the `EnablePart()` method of `CupCakeMuffin` instead.
- Mark `Command`/`CupCakeMuffin`/`CupCakeMuffinPart`/`CupCakeService`/`CupCakeServicePart` classes as sealed

### Working with the API
- Do not use `ConnectionPlatform`!
  - Send messages by raising `SendEvent`s
  - Receive messages by listening to `ReceiveEvent`s
- Unless you really have to, do not raise `ReceiveEvent` events.
- Try to pick unique names for storage and metadata keys.
