# Docking and Versions

## Handshake

All messages use mod message channel `8346120579001`.

1. In `LoadData` every Syntrix copy announces itself (`syx.instance`). If several copies are loaded (e.g. a local development copy and the Workshop one), the higher API version wins, then the lower mod id. The others stay inactive.
2. The dock file sends `syx.register` (mod name, dock file version, reply callback) when you call `Load`.
3. In `BeforeStart` the active Syntrix starts its services and broadcasts `syx.hello`. Every dock file answers with `syx.register`.
4. Syntrix answers each registration with its version and a `Dictionary<string, Delegate>` made for that mod. The dock file binds the functions by name, hands over the registrations made before (net channels, change handlers, chat commands, event subscriptions, settings) and calls your `onReady` once.
5. On unload Syntrix broadcasts `syx.bye`.

So the load order of mods does not matter: a mod that loads before Syntrix is reached by `syx.hello`, a later one gets its answer right away.

The UI dock files (`SyntrixUi*.cs`) use the same connection: they take their endpoints from the `SyntrixApi` of the mod and bind again whenever it docks again.

## Versions

| Syntrix | API version | Dock files |
|---|---|---|
| 1.1.0 | 2 | `SyntrixApi.cs`; optional `SyntrixUi.cs`, `SyntrixUi.Controls.cs`, `SyntrixUi.Terminal.cs` |
| 1.0.0 | 1 | `SyntrixApi.cs` |

Syntrix 1.1.0 accepts dock files of API version 1 and 2. A mod with a dock file of API version 1 keeps working unchanged; copy the new file to use the new services.

## Compatibility rules

- Endpoint names are never removed and never change meaning. A changed signature gets a new name (`Net.Send2`).
- Syntrix accepts dock files from `MinApiVersion` up. Older ones are refused with a message in the log and for admins in chat.
- A dock file newer than the running Syntrix binds what exists. `SyntrixApi.Has("Name")` tells whether an endpoint is there; missing ones do nothing.
- Methods of the dock files are only added, never changed; numbers of UI kinds, properties and events (`UiKind`, `UiProp`, `UiEvent`) never change meaning.
- Signatures only use game and system types (`string`, numbers, `byte[]`, `MyTuple`, `Action`, `Func`, VRageMath types), never classes of a mod.
- Version numbers: `ApiVersion` (integer, for the check) and a semantic version for people. See the CHANGELOG.

## Server and players

`SendModMessage` works only inside one process. Syntrix runs on the dedicated server and on every player; each side docks on its own. On a dedicated server there are no terminal, HUD, UI or chat parts; the UI service reports `State == -1` there.

## Without Syntrix

The dock file stays not ready, never throws, writes one log line and shows admins one chat line when the session is ready. Your blocks and definitions keep working; only scripted features that need Syntrix are off. Add Syntrix as a Workshop dependency and this only happens with a wrong local or server mod list.
