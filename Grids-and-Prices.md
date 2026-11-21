# Grid storage and price requests (1.3)

Two services for mods that do not know each other: a hangar stores grids, an economy mod prices services.

## Grid storage (server only)

A mechanical grid group becomes a text and back. The text holds the blueprint with the block storage (so mod data on blocks survives), the position relative to a reference frame, and the outline. **Syntrix does not save the text; your mod does** (e.g. with `SyntrixFiles.WriteWorld`).

```csharp
long[] near = Syx.GridsNearby(connector.WorldMatrix.Translation, 150, stationGridId);
string text = Syx.GridsCapture(near[0], connector.WorldMatrix);   // null if the grid does not exist
// save the text first, then close the grids
if (Syx.GridsFits(text, connector.WorldMatrix, 0))
{
    int result = Syx.GridsSpawn(text, connector.WorldMatrix, 0);
    // SyntrixApi.GridSpawnedKeptIds (0), GridSpawnedNewIds (1), GridInvalid (-1),
    // GridBlocked (-2), GridNotServer (-3), GridNoFramework (-4)
}
```

- `GridsNearby(centre, radius, exceptGrid)`: main grids (the one with most blocks) of the mechanical groups whose centre is within the radius. Groups with a static grid, grids without physics and the group of `exceptGrid` (e.g. the station) are left out.
- `GridsCapture(gridId, frame)` leaves the grids in the world.
- `GridsSpawn` checks the space first. It keeps all entity ids when they are free, otherwise all get new ones (the result tells which).
- `GridsFits` only checks the space. `exceptGrid` is a group that does not count as obstacle.
- The text starts with the head `SyxGrid/1`.

## Price requests

One mod gives prices for a service name, other mods ask. Without a price giver the answer is -1 ("no price") and the asking mod uses its own price.

```csharp
// the economy mod (usually on the server)
Syx.PriceRegister("Npc.Repair", (service, description) => 1000L);   // return -1 for "no price"

// the NPC mod
string description = SyntrixApi.PriceLine("station", stationId.ToString())
                   + SyntrixApi.PriceLine("blocks", "812");
long price = Syx.PriceAsk("Npc.Repair", description);   // -1: use your own price
bool hasGiver = Syx.PriceHas("Npc.Repair");
```

- A description is lines `key=value`. Common keys: `station` (entity id), `faction` (tag), `player` (identity id), `blocks` (count), `item:TypeId/SubtypeId` (amount), `block:TypeId/SubtypeId` (count).
- Service names are free; the Syntrix mods use `Npc.Repair`, `Npc.RepairFull`, `Npc.Recycle`, `Npc.Store` and `Npc.BaseBuy`. Prefix yours with your mod name.
- A `null` giver removes the registration. May be called before Syntrix is ready.

### When prices change (1.5)

A price giver that changes its prices (new stock, a new price table) tells the askers, and they ask again instead of keeping an old price.

```csharp
// the economy mod, after its prices for a service changed
Syx.PriceChanged("Npc.Repair");

// the asking mod
Syx.Subscribe(SyntrixApi.PriceChangedEvent, payload =>
{
    if ((string)payload == "Npc.Repair") RefreshRepairPrice();   // ask again with PriceAsk
});
```

- The event `Syntrix.Price.Changed` carries the service name and is raised on the machine where `PriceChanged` was called, usually the server.
- An empty service name raises nothing.
