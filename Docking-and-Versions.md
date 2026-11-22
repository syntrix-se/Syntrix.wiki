# Docking and Versions

## Handshake

All messages use mod message channel `8346120579001`.

1. In `LoadData` every Syntrix copy announces itself (`syx.instance`). If several copies are loaded (e.g. a local development copy and the Workshop one), the higher API version wins, then the lower mod id. The others stay inactive.
2. The dock file sends `syx.register` (mod name, dock file version, reply callback) when you call `Load`.
3. In `BeforeStart` the active Syntrix starts its services and broadcasts `syx.hello`. Every dock file answers with `syx.register`.
4. Syntrix answers each registration with its version and a `Dictionary<string, Delegate>` made for that mod. The dock file binds the functions by name, hands over the registrations made before (net channels, change handlers, chat commands, event subscriptions, settings) and calls your `onReady` once.
5. On unload Syntrix broadcasts `syx.bye`.

So the load order of mods does not matter: a mod that loads before Syntrix is reached by `syx.hello`, a later one gets its answer right away.

The window dock file (`SyntrixGui.cs`) uses the same connection: it takes its endpoints from the `SyntrixApi` of the mod and binds again whenever it docks again.

## Versions

| Syntrix | API version | Dock files | New |
|---|---|---|---|
| 1.5.1 | 6 | `SyntrixApi.cs`; optional `SyntrixGui.cs` | terminal of programmable blocks no longer empty for joining players |
| 1.5.0 | 6 | `SyntrixApi.cs`; optional `SyntrixGui.cs` | accounts, reputation gate for any block type, `RepPrice`, `PriceChanged`, world clock, HUD values, supply, AutoLCD |
| 1.4.1 | 5 | `SyntrixApi.cs`; optional `SyntrixGui.cs` | F and K stay closed where a faction does not trade with the player |
| 1.4.0 | 5 | `SyntrixApi.cs`; optional `SyntrixGui.cs` | reputation service (`Rep*`, `/syxrep`) |
| 1.3.0 | 4 | `SyntrixApi.cs`; optional `SyntrixGui.cs` | `SyntrixUse`, grid storage, fixed screens, admin-only blocks, price requests, block lights, short sounds |
| 1.2.x | 3 | `SyntrixApi.cs`; optional `SyntrixGui.cs` | windows without Rich HUD, F action, in-game wiki |
| 1.1.0 | 2 | `SyntrixApi.cs`; optional `SyntrixUi.cs`, `SyntrixUi.Controls.cs`, `SyntrixUi.Terminal.cs` | Rich HUD UI service |
| 1.0.0 | 1 | `SyntrixApi.cs` | |

Syntrix 1.5.1 accepts dock files of API version 1 to 6. A mod with an older dock file keeps working unchanged; copy the new file to use the new services.

### The version rule

The version has three numbers, `major.minor.fix`, and the API version is always the **middle number plus one** (1.0 = API 1, 1.1 = API 2, 1.2 = API 3, 1.3 = API 4, 1.4 = API 5, 1.5 = API 6).

- New endpoints only come with a new middle number; then the API version goes up by one.
- Bug fixes change only the last number. The API version stays, so dock files stay valid and nothing needs copying (1.2.1 and 1.2.2 are API 3, 1.4.0 and 1.4.1 are API 5).
- A version that is not released yet may still get new endpoints under the same API number. After release the number is fixed, because it is written into the dock files of the mods.

### Rich HUD (removed in 1.2)

Syntrix 1.2 no longer ships the Rich HUD client and no longer needs Rich HUD Master. The dock files `SyntrixUi*.cs` are gone. The old `Ui.*` endpoints (API 2) stay registered but report "not available" (`Ui.State` returns -1) and write a log line naming the mod that still uses them, so old mods keep loading. The old window module lives on as source in [`syntrix-se/Syntrix.RichHud`](https://github.com/syntrix-se/Syntrix.RichHud), for mods that want to include Rich HUD themselves.

## Compatibility rules

- Endpoint names are never removed and never change meaning. A changed signature gets a new name (`Net.Send2`).
- Syntrix accepts dock files from `MinApiVersion` up. Older ones are refused with a message in the log and for admins in chat.
- A dock file newer than the running Syntrix binds what exists. `SyntrixApi.Has("Name")` tells whether an endpoint is there; missing ones do nothing.
- Methods of the dock files are only added, never changed; numbers of window kinds, properties and events (`GuiKind`, `GuiProp`, `GuiEvent`) never change meaning.
- Signatures only use game and system types (`string`, numbers, `byte[]`, `MyTuple`, `Action`, `Func`, VRageMath types), never classes of a mod.
- Version numbers: `ApiVersion` (integer, for the check) and a semantic version for people. See the CHANGELOG.

## Server and players

`SendModMessage` works only inside one process. Syntrix runs on the dedicated server and on every player; each side docks on its own. On a dedicated server there are no terminal, HUD, UI or chat parts; the window service reports `State == -1` there. Grid storage, block lights, sounds and changes of reputation work on the server; reading reputation works on both; windows, fixed screens, the F action, the wiki and the admin-only rule (G menu per admin rank) on players.

## Without Syntrix

The dock file stays not ready, never throws, writes one log line and shows admins one chat line when the session is ready. Your blocks and definitions keep working; only scripted features that need Syntrix are off. Add Syntrix as a Workshop dependency and this only happens with a wrong local or server mod list.
