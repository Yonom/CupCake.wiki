Instead of storing data about the players in your own lists, which is very annoying and time consuming, you can use the Metadata API of CupCake!

All `Player` and `WorldBlock` objects, contain two methods that allow you to archive this functionality:
- `Get<T>(string id)`: Gets the metadata associated with the given id. (T is the type of metadata)
- `Set<T>(string id, T value)`: Sets the metadata object associated with the given id. (T is the type of the metadata)

There is also a `MetadataChanged` event that gets called whenever a metadata gets changed.

#Example
[Walkthrough: Speedrun bot](Walkthrough:-Speedrun-bot) shows how you can use the Metadata API to store data in player objects.