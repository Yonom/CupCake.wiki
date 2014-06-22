`UploadService` uploads blocks and makes sure they are actually uploaded. If a block is missed, it will try to place it again.

## Properties
- `Count`: An integer representing the number of blocks that still need to be uploaded.
- `LagCheckCount`: An integer representing the number of blocks that have been uploaded, but not yet confirmed.

## Methods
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