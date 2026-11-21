# Supply (1.5)

Since 1.5.0 Syntrix can keep a grid group supplied on the server: reactors stay on and fuelled, weapons stay loaded, out of nothing and without conveyors. Made for NPC bases, but the service knows nothing about NPCs, cores or factions; the mod that owns the base decides which groups are watched.

- **Reactors:** switched on, the first item fuel of the reactor definition is topped up to `ReactorFuel` (whole pieces for fuel rods).
- **Weapons:** loaded up to `WeaponMagazines` with the magazines of their weapon definition, from the stock of the group.
- **Stock:** `StockPerWeapon` default magazines per weapon, filled once on the first check, then `RefillPerWeapon` per weapon every `RefillSeconds` up to that target.
- **Where the stock lies:** in source blocks of the group, block types that any mod registers (an ammo store). There it is loot. A group without such a block gets an invisible stock that Syntrix saves with the world (`Syntrix-Supply.txt`), so nobody is worse off without the store mod.
- With `NpcOnly` (default) only blocks owned by an NPC (identity without Steam account) are supplied.

```csharp
// the mod that owns the bases (server)
Syx.SupplyProfile("MyMod.Base",
    SyntrixApi.SupplyLine("CheckSeconds", "5") +
    SyntrixApi.SupplyLine("ReactorFuel", "10") +
    SyntrixApi.SupplyLine("WeaponMagazines", "4") +
    SyntrixApi.SupplyLine("StockPerWeapon", "10") +
    SyntrixApi.SupplyLine("RefillSeconds", "120") +
    SyntrixApi.SupplyLine("RefillPerWeapon", "1"));
Syx.SupplyWatch(coreBlock.EntityId, "MyMod.Base");   // anchor: any block or grid of the group
Syx.SupplyUnwatch(coreBlock.EntityId);               // base dead or sold: stop and forget the stock

// a store mod (where the server runs)
Syx.SupplyRegisterSource("CargoContainer/MyAmmoStore");
```

| Key | Default | Meaning |
|---|---|---|
| `CheckSeconds` | 5 | seconds between two checks of a group |
| `NpcOnly` | true | only blocks owned by an NPC |
| `Reactors` | true | keep reactors on and fuelled |
| `ReactorFuel` | 10 | fuel pieces kept in every reactor |
| `WeaponMagazines` | 4 | magazines kept in every weapon |
| `StockPerWeapon` | 10 | target stock of the group per weapon (its default magazine) |
| `RefillSeconds` | 120 | seconds between two refills of the stock |
| `RefillPerWeapon` | 1 | magazines added per weapon at every refill |

- Watches are not saved: watch again after a restart (the stock is saved). Calling `SupplyWatch` again only changes the profile.
- A group that is not loaded right now (streaming) is skipped; its watch and stock stay.
- Watch one anchor per group, otherwise the group is supplied twice.

Endpoints: `Supply.Profile`, `Supply.RegisterSource`, `Supply.Watch`, `Supply.Unwatch`, `Supply.IsWatched`.
