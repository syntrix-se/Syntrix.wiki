# Services

## Network

One secure channel (52741) for all docked mods. Payloads are `byte[]`; serialize your own classes with `MyAPIGateway.Utilities.SerializeToBinary`. Classes of other assemblies cannot be passed through Syntrix.

```csharp
Syx.NetRegister("MyMod.sync", (senderSteamId, data) => { ... });
Syx.NetSendToServer("MyMod.sync", bytes);              // player -> server
Syx.NetSendToPlayer("MyMod.sync", steamId, bytes);     // server -> one player
Syx.NetSendToAll("MyMod.sync", bytes);                 // server -> every player
```

- The server receives from anyone; players accept data only from the server. There is no player-to-player path.
- On a hosting player (single player, or a listen server) server and player run in one process and both directions arrive at the same handler. Check `Syx.IsServer`.
- A channel name belongs to the first mod that registers it.

## Block settings

Text values per block, per `modKey` and `key`. Stored in the block's mod storage, so they are saved with the world and copied with blueprints. Only the server writes; players send a request, the server checks `HasPlayerAccess` and sends the new state to everybody.

```csharp
Syx.BlockSetBool(door.EntityId, "MyMod", "auto", true);
bool auto = Syx.BlockGetBool(door.EntityId, "MyMod", "auto", true);   // default if unset
Syx.BlockOnChanged("MyMod", (entityId, key, value) => { ... });       // server and players
```

- `null` or `""` removes a value. Limits: 4096 characters per value, 256 values per block.
- A player asks the server for the current values the first time a block is read; `BlockRequestSync` forces it.
- Do not store player secrets: every player can read the values.

## Terminal controls

`SyntrixControls<TBlock>` creates controls the first time a player opens the terminal or toolbar of such a block. Adding controls in `LoadData` would break the vanilla controls of that type.

```csharp
SyntrixControls<IMyDoor>.Checkbox(Syx, "MyMod_Auto", "MyMod_Auto", "MyMod_Auto_Tip", "MyMod", "auto", true);
SyntrixControls<IMyDoor>.Slider(Syx, "MyMod_Delay", "MyMod_Delay", null, "MyMod", "delay", 1, 60, 3, " s");
SyntrixControls<IMyDoor>.TextBox(Syx, "MyMod_Name", "MyMod_Name", null, "MyMod", "name");
SyntrixControls<IMyDoor>.Button("MyMod_Go", "MyMod_Go", null, block => { ... });
SyntrixControls<IMyDoor>.Action("MyMod_Cycle", "MyMod_Cycle", null, block => { ... });
```

Titles are text keys (MyTexts); a missing key shows the key itself. Toolbar actions triggered by timers or buttons on a **dedicated server** need the action on the server: call `SyntrixControls<IMyDoor>.EnsureCreated()` from your block's game logic (`UpdateOnceBeforeFrame`).

## Chat commands

```csharp
Syx.ChatRegister("mymod", MyPromoteLevel.Admin, true, "admin tools", (senderSteamId, args) =>
{
    return "done";   // reply shown to the sender, null for none
});
```

- `onServer = true`: the command travels to the server and runs there; register it on every machine.
- The promote level is checked on the player and again on the server.
- `/syntrix` shows the version, docked mods and all commands the player may use.

## Events

Publish/subscribe between mods on the same machine, e.g. "core destroyed" or "quest goal reached".

```csharp
Syx.Subscribe("MyMod.coreDestroyed", payload => { ... });
Syx.Publish("MyMod.coreDestroyed", gridEntityId);
```

Use simple payload types (numbers, strings, `MyTuple`, arrays of those).

## Notifications

The server sends a text key; each player resolves it in their own language.

```csharp
Syx.Notify(steamId, "MyMod_Pumping", "Airlock {0} is pumping", new[] { lockName });
Syx.Notify(0, "MyMod_Alarm", "Alarm in {0}", new[] { SyntrixApi.TextArg("MyMod_Sector7") });
```

`steamId` 0 sends to everybody. Arguments made with `TextArg(key)` are translated too.

## Helpers in the dock file

- `SyntrixText.Get(key, fallback)`, `SyntrixText.Format(key, fallback, args)`, `SyntrixText.Id(key)`
- `new SyntrixLog("MyMod")` with `Info`, `Warn`, `Error`, `Dbg`
