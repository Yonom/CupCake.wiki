CupCake allows you to set and retrieve data through a basic KV-Store. `StoragePlatform` is the API class for this purpose.

## Properties
- `StorageProvider`: Gets or sets the `IStorageProvider`.

## Methods
- `Set(string id, string key, string value)`: Stores the given key with the given value in the store.
- `Get(string id, string key)`: Returns the value of the given key in the database, or null if not found.

# Notes
- The `id` parameter is used to prevent your own plugins' settings to be mixed with the ones from other plugins.