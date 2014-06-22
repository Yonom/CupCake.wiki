`WorldService` stores all the blocks inside a room.

## Properties
- `RoomWidth`: Returns the width of the current room.
- `RoomHeight`: Returns the height of the current room.
- `this[Layer layer, int x, int y]`: Returns the `WorldBlock` object at the given point.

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
- `Metadata`: Returns the MetadataStore object. View [Metadata Tutorial](../Metadata-Tutorial) for more information.

## Methods
- `IsSame(IBlockPlaceSendEvent other)`: Returns whether the `IBlockPlaceSendEvent` has the same values as this block.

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
            this.Events.Bind<PlaceWorldEvent>(this.OnPlace);
        }

        private void OnPlace(object sender, PlaceWorldEvent e)
        {
            string playerName = "World owner";

            if (e.Player != null)
                playerName = e.Player.ChatName;

            this.Logger.Log(LogPriority.Message,
                String.Format("{0} has placed block with id {1}", playerName, e.WorldBlock.Block));
        }
    }
}
```