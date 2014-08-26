`WorldService` stores all the blocks inside a room. To place blocks, use `UploadService` instead.

## Properties
- `RoomWidth`: Returns the width of the current room.
- `RoomHeight`: Returns the height of the current room.
- `[Layer layer, int x, int y]`: Returns the `WorldBlock` object at the given point.

## Events
- `PlaceWorldEvent`: Raised whenever a block is placed.
- `ResizeWorldEvent`: Raised whenever the room dimensions change. 

# WorldBlock
A WorldBlock object represents a block in the world.

## Properties
- `BlockType`: Returns the block type.
- `Layer`: Returns the layer of the block.
- `X`: Returns the X location of the block.
- `Y`: Returns the Y location of the block.
- `Block`: Returns the block.
- `Text`: Returns the Text. (Only on label blocks)
- `WorldPortalTarget`: Returns the WorldPortalTarget. (Only on world portal blocks)
- `CoinsToCollect`: Returns the CoinsToCollect. (Only on coin doors)
- `PortalId`: Returns the PortalId. (Only on portal blocks)
- `PortalTarget`: Returns the PortalTarget. (Only on portal blocks)
- `PortalRotation`: Returns the PortalRotation. (Only on portal blocks)
- `SoundId`: Returns the SoundId. (Only on sound blocks)
- `Rotation`: Returns the Rotation. (Only on rotatable blocks)

## Methods
- `IsSame(IBlockPlaceSendEvent other)`: Returns whether the `IBlockPlaceSendEvent` has the same values as this block.
- `ToEvent()`: Creates an `IBlockPlaceSendEvent` object with this block's data.
- `Clone()`: Creates a copy of this WorldBlock.

#Example
In the following example, a message will be displayed in the log every time a player places a block.

```csharp
using System;
using CupCake;
using CupCake.Core.Log;
using CupCake.World;

namespace WorldDemo
{
    public class BlockLogger : CupCakeMuffin
    {
        protected override void Enable()
        {
        }

        [EventListener]
        private void OnPlace(PlaceWorldEvent e)
        {
            string playerName = "World owner";

            if (e.Player != null)
                playerName = e.Player.ChatName;

            this.Logger.Log("{0} has placed block with id {1}", playerName, e.WorldBlock.Block);
        }
    }
}
```

# Metadata support
All `WorldBlock` objects support storing metadata. Take a look at the [Metadata Tutorial](Metadata-Tutorial) for more information.