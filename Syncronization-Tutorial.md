Not every part of CupCake is thread-safe (although some parts are). Therefore it is recommended that you execute all interactions with the API on the main thread of CupCake. `SynchronizationPlatform` assists you while doing so.

## Properties
- `SynchronizingObject`: Returns an `ISynchronizeInvoke` object.

## Methods
- `Do(Action action)`: Queues the given task to be executed by the main thread.
- `DoSynchronously(Action action)`: Queues the given task to be executed by the main thread and waits for it to finish.
- `DoSynchronously(Action action, TimeSpan timeout)`: Queues the given task to be executed by the main thread and waits (with timeout) for it to finish.
- `DoGet<T>(Func<T> action)`: Queues the given task to be executed synchronously and returns its result.

# Notes
- CupCake supports `async`/`await` operators. The code that is run after an `await` statement will run on the main thread again.
- When using a timer created by CupCake, it's callbacks also run on the main thread.