# Services

Registrations (net channels, block change handlers, chat commands, event subscriptions, settings) may be made right after `Syx.Load`: the dock file keeps them and hands them over when Syntrix is ready. Everything that sends works after `OnReady`. Windows are on their own page: [[UI]]; F action, fixed screens, admin-only blocks, lights and sounds on [[Block Features]]; grid storage and prices on [[Grids and Prices]]; reputation on [[Reputation]]; the in-game wiki on [[Ingame Wiki]].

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
Syx.BlockSetFloat(door.EntityId, "MyMod", "delay", 2.5f);
Syx.BlockOnChanged("MyMod", (entityId, key, value) => { ... });       // server and players
```

- `null` or `""` removes a value. Limits: 4096 characters per value, 256 values per block.
- A player asks the server for the current values the first time a block is read; `BlockRequestSync` forces it.
- Do not store player secrets: every player can read the values.

## Terminal controls and properties

`SyntrixControls<TBlock>` creates controls the first time a player opens the terminal or toolbar of such a block. Adding controls in `LoadData` would break the vanilla controls of that type.

Bound controls store their value as a block setting (`modKey`, `key`) in one line:

```csharp
SyntrixControls<IMyDoor>.Checkbox(Syx, "MyMod_Auto", "MyMod_Auto", "MyMod_Auto_Tip", "MyMod", "auto", true);
SyntrixControls<IMyDoor>.OnOff(Syx, "MyMod_Lock", "MyMod_Lock", null, "MyMod", "lock", false);
SyntrixControls<IMyDoor>.Slider(Syx, "MyMod_Delay", "MyMod_Delay", null, "MyMod", "delay", 1, 60, 3, " s");
SyntrixControls<IMyDoor>.Slider(Syx, "MyMod_Range", "MyMod_Range", null, "MyMod", "range", 1, 10000, 100,
    SyntrixSliderScale.Logarithmic, " m");
SyntrixControls<IMyDoor>.TextBox(Syx, "MyMod_Name", "MyMod_Name", null, "MyMod", "name");
SyntrixControls<IMyDoor>.Combo(Syx, "MyMod_Mode", "MyMod_Mode", null, "MyMod", "mode", modes, "auto");
SyntrixControls<IMyDoor>.ColorPicker(Syx, "MyMod_Light", "MyMod_Light", null, "MyMod", "light", Color.White);
SyntrixControls<IMyDoor>.Listbox(Syx, "MyMod_Alarm", "MyMod_Alarm", null, "MyMod", "alarm", true, 4, alarms);
```

`modes` and `alarms` are lists of `MyTuple<string, string>` (stored value, text key). A multiselect list box stores the selected values separated by a line break. Most bound controls take optional `visible` and `enabled` checks.

Every control also exists with your own getter and setter instead of a block setting, e.g.
`Checkbox(id, title, tooltip, block => ..., (block, value) => ...)`, `Slider(...)` with limits from functions and a `writer` for the value text, `Listbox(...)` with your own content and selection callbacks, `Checkbox`/`OnOff` with own on and off texts. Further: `Button`, `Label`, `Separator`, and `Refresh()` to redraw the controls after values changed elsewhere.

Terminal properties make values readable for programmable block scripts (`GetValue` / `SetValue`); they are never shown in the terminal:

```csharp
SyntrixControls<IMyDoor>.PropertyBool(Syx, "MyMod.Auto", "MyMod", "auto", true);    // GetValueBool("MyMod.Auto")
SyntrixControls<IMyDoor>.PropertyFloat(Syx, "MyMod.Delay", "MyMod", "delay", 3f);
SyntrixControls<IMyDoor>.PropertyText(Syx, "MyMod.Name", "MyMod", "name");          // GetValue<StringBuilder>
SyntrixControls<IMyDoor>.PropertyColor(Syx, "MyMod.Light", "MyMod", "light", Color.White);
SyntrixControls<IMyDoor>.Property<int>("MyMod.Count", block => ..., (block, value) => ...);
```

Toolbar actions, with optional writer (status text on the toolbar slot), invalid toolbar types and "valid for groups":

```csharp
SyntrixControls<IMyDoor>.Action("MyMod_Cycle", "MyMod_Cycle", null, block => { ... });
SyntrixControls<IMyDoor>.Action("MyMod_Cycle", "MyMod_Cycle", icon, block => { ... }, null,
    (block, text) => text.Append("on"), new List<MyToolbarType> { MyToolbarType.Character }, false);
```

- Titles are text keys (MyTexts); a missing key shows the key itself.
- `ListMode(controlsFor, actionsFor)`: one set of controls for several block types; use a broad `TBlock` (e.g. `IMyFunctionalBlock`) and say which blocks show them. Properties are always registered for `TBlock`.
- Toolbar actions triggered by timers or buttons on a **dedicated server**, and properties used by scripts there, need the controls on the server: call `SyntrixControls<IMyDoor>.EnsureCreated()` from your block's game logic (`UpdateOnceBeforeFrame`). `Created` tells whether it happened.
- The ModAPI has no HSV terminal colour control and no toolbar actions with own parameters; both are therefore missing.

## Chat commands

```csharp
Syx.ChatRegister("mymod", MyPromoteLevel.Admin, true, "admin tools", (senderSteamId, args) =>
{
    return "done";   // reply shown to the sender, null for none
});
Syx.ChatUnregister("mymod");
```

- `onServer = true`: the command travels to the server and runs there; register it on every machine.
- The promote level is checked on the player and again on the server.
- `/syntrix` shows the version, docked mods and all commands the player may use.

## Events

Publish/subscribe between mods, e.g. "core destroyed" or "quest goal reached".

```csharp
Syx.Subscribe("MyMod.coreDestroyed", payload => { ... });
Syx.Publish("MyMod.coreDestroyed", gridEntityId);              // this machine only, any payload
Syx.SendEventToServer("MyMod.questDone", "q12");               // player -> subscribers on the server
Syx.SendEventToAll("MyMod.alarm", "sector7", "red");           // server -> server and every player
Syx.SendEventToPlayer("MyMod.reward", steamId, "500");         // server -> one player
```

- Local payloads may be anything; use simple types (numbers, strings, `MyTuple`, arrays of those).
- Over the network the payload is the `string[]` of the arguments.
- `Syx.EventSender` is the Steam id of the sender while a network event is handled (0 for local events). On the server, check it before trusting a player's event.

## Settings

A text file in your mod's world storage, the same on every player:

```csharp
Syx.SettingsLoad("MyMod.ini", "speed=1\n", true, text => Parse(text));
// server, later:
Syx.SettingsSave("MyMod.ini", newText);     // writes the file, every player gets the text
string current = Syx.SettingsText("MyMod.ini");
```

- Server: reads the file; if it is missing or empty, uses the default and writes it when `writeDefault` is true. `onText` runs at once.
- Player: `onText` runs when the server's text arrives (after joining and after every `SettingsSave`).
- The format is yours (ini, XML ...). Keep it below 50,000 characters.

## Notifications

The server sends a text key; each player resolves it in their own language.

```csharp
Syx.Notify(steamId, "MyMod_Pumping", "Airlock {0} is pumping", new[] { lockName });
Syx.Notify(0, "MyMod_Alarm", "Alarm in {0}", new[] { SyntrixApi.TextArg("MyMod_Sector7") });
```

`steamId` 0 sends to everybody. Arguments made with `TextArg(key)` are translated too.

## Helpers in the dock file

- `SyntrixFiles.ReadWorld`, `WriteWorld`, `ExistsWorld`, `DeleteWorld`, `ReadLocal`, `WriteLocal`: text files in your mod's world storage or in the local storage of this computer. They never throw; a missing file reads as `null`.
- `Syx.NotifyNear`, `SyntrixApi.PlayersNear`, `SyntrixApi.PlayersIn` (1.3): see [[Block Features]].
- `SyntrixText.Get(key, fallback)`, `SyntrixText.Format(key, fallback, args)`, `SyntrixText.Id(key)`
- `new SyntrixLog("MyMod")` with `Info`, `Warn`, `Error`, `Dbg` (when `Debug` is true); `new SyntrixLog("MyMod", "MyMod.log")` also writes every line with the time into that file in local storage, call `Close()` in `UnloadData`.
