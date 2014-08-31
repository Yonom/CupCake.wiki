`UploadService` uploads blocks and makes sure they are actually uploaded. If a block is missed, it will try to place it again.

## Properties
- `Count`: An integer representing the number of blocks that still need to be uploaded.
- `LagCheckCount`: An integer representing the number of blocks that have been uploaded, but not yet confirmed.

## Methods
- `ClearQueue()`: Clears the upload queue.
- `UploadBlock(int x, int y, Block block)`: Uploads a block with the given data. (layer will default to `Layer.Foreground`)
- `UploadBlock(Layer layer, int x, int y, Block block)`: Uploads a block with the given data.
- `UploadCoinDoor(int x, int y, CoinDoorBlock block, int coinsToCollect)`: Uploads a coin door with the given data.
- `UploadLabel(int x, int y, LabelBlock block, string text)`: Uploads a label with the given data.
- `UploadPortal(int x, int y, PortalBlock block, int id, int target, PortalRotation rotation)`: Uploads a portal door with the given data.
- `UploadWorldPortal(int x, int y, WorldPortalBlock block, string roomId)`: Uploads a world portal with the given data.
- `UploadSound(int x, int y, SoundBlock block, int soundId)`: Uploads a sound block with the given data.
- `UploadRotatable(int x, int y, RotatableBlock block, int rotation)`: Uploads a rotatable with the given data.
- `GetBlock(int x, int y, Block block)`: Gets an `UploadRequest` with the given data. (layer will default to `Layer.Foreground`)
- `GetBlock(Layer layer, int x, int y, Block block)`: Gets an `UploadRequest` with the given data.
- `GetCoinDoor(int x, int y, CoinDoorBlock block, int coinsToCollect)`: Gets an `UploadRequest` with the given data.
- `GetLabel(int x, int y, LabelBlock block, string text)`: Gets an `UploadRequest` with the given data.
- `GetPortal(int x, int y, PortalBlock block, int id, int target, PortalRotation rotation)`: Gets an `UploadRequest` with the given data.
- `GetWorldPortal(int x, int y, WorldPortalBlock block, string roomId)`: Gets an `UploadRequest` with the given data.
- `GetSound(int x, int y, SoundBlock block, int soundId)`: Gets an `UploadRequest` with the given data.
- `GetRotatable(int x, int y, RotatableBlock block, int rotation)`: Gets an `UploadRequest` with the given data.

## Events
- `UploadRequestEvent`: Raised whenever a block upload is requested. This event can be raised manually or using the `Upload__` methods of `UploadService`.
- `FinishUploadEvent`: Raised whenever the upload queue empties.

# Example
In this example, the bot will fill a 20x20 rectangle with basic grey blocks.
```csharp
using CupCake;
using CupCake.Messages.Blocks;
using CupCake.Messages.Receive;

namespace UploadDemo
{
    public class FillDemo : CupCakeMuffin
    {
        protected override void Enable()
        {
        }

        [EventListener]
        private void OnInit(InitReceiveEvent e)
        {
            for (int x = 0; x < 20; x++)
            {
                for (int y = 0; y < 20; y++)
                {
                    this.UploadService.UploadBlock(x, y, Block.BasicGrey);
                }
            }
        }
    }
}
```

# Example 2
In this example, we will place special block types like coin doors and portals.
```csharp
using CupCake;
using CupCake.Messages.Blocks;
using CupCake.Messages.Receive;

namespace UploadDemo
{
    public class FillDemo : CupCakeMuffin
    {
        protected override void Enable()
        {
        }

        [EventListener]
        private void OnInit(InitReceiveEvent e)
        {
            // Place a coin door requiring 10 coins to pass.
            this.UploadService.UploadCoinDoor(1, 1, CoinDoorBlock.DoorCoinDoor, 10); 

            // Place a portal with id = 0, target = 1, direction = right.
            this.UploadService.UploadPortal(1, 2, PortalBlock.Portal, 0, 1, PortalRotation.Right);
            
            // Place a world portal to the world "PW01".
            this.UploadService.UploadWorldPortal(1, 3, WorldPortalBlock.WorldPortal, "PW01");

            // Place a sign saying "Hey".
            this.UploadService.UploadLabel(1, 4, LabelBlock.DecorSign, "Hey");

            // Place a piano sound block 
            this.UploadService.UploadSound(1, 5, SoundBlock.MusicPiano, 1);

            // Place a spike facing upwards
            this.UploadService.UploadRotatable(1, 6, RotatableBlock.HazardSpike, (uint)SpikeRotation.Up);
        }
    }
}
```
# Advanced Usage
## UploadRequestEvents
Every time one of the Upload methods is called, a new `UploadRequestEvent` is created and raised. Using `UploadBlock` is the same as:
```csharp
UploadRequestEvent request = Uploader.GetBlock(x, y, Block);
this.Events.Raise(request);
```

`UploadRequestEvent` has some interesting properties:
- `IsUrgent`: Determines whether the message should be put in the front or back of the queue. Must be set before raising the Event.
- `SendTries`: Gets the number of times this message was attempted to be sent.
- `Verified`: Gets whether this message has been successfully sent.

There are also two events:
- `TryingSend`: Occurs when this request is attempted to be sent. Can be called multiple times on the same block if the send fails.
- `VerifyComplete`: Occurs when verification on this request completes.