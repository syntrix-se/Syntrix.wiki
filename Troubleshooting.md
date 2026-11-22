# Troubleshooting

Syntrix writes lines starting with `Syntrix:` into the game log (`SpaceEngineers.log`, on servers the Torch or dedicated server log).

| Log line | Meaning |
|---|---|
| `Syntrix 1.4.1 (API 5) started, server` | Syntrix runs (`client with player` on a player). |
| `Docked: MyMod (dock file version 4)` | Your mod docked. |
| `MyMod asks for the Rich HUD UI service (Ui.*, API 2). Since Syntrix 1.2 it is not part of Syntrix ...` | The mod still uses the old Rich HUD endpoints (API 2), which do nothing now. It needs the window service of 1.2 or newer, or the module `Syntrix.RichHud`. |
| `MyMod: MyMod needs the Syntrix framework mod, which is not loaded.` | Syntrix is missing from the mod list. |
| `... uses dock file version N, oldest supported is M` | Copy a newer `SyntrixApi.cs` into that mod. |
| `Another Syntrix copy ... stays inactive.` | Two copies are loaded; the newer runs. Harmless. |
| `Net channel 'X' of A is already used by B` | Two mods use the same channel name. Prefix with your mod name. |
| `Chat command /x of A is already used by B` | Choose another command. |
| `Reputation definitions of A ignored, B defines them.` | Two mods define the reputation; only the first one (the faction mod) may. The other mod only changes and reads values. |
| `settings 'X' of A have N characters, more than ...` | The settings text is too long; keep it below 50,000 characters. |

## Common mistakes

- **Vanilla terminal controls missing:** controls were added in `LoadData` with `AddControl`. Describe them with `SyntrixControls<T>` instead.
- **K menu of every block of a type is empty:** a mod called `GetActions`, `GetControls` or `AddControl` for that type before the game made the type's controls with its first block (players joining a server get their grids later). Wait for the first block of the type, or use `SyntrixControls<T>`. Syntrix itself did this for programmable blocks until 1.5.1.
- **Toolbar action or script property does nothing on a dedicated server:** call `SyntrixControls<T>.EnsureCreated()` from the block's game logic.
- **Setting changes on the player but not on the server:** the player lacks access to the block (ownership/sharing); the server sends the real value back.
- **Net handler gets messages meant for the server and for the player:** on a hosting player both share one process; check `Syx.IsServer`.
- **Window code does nothing:** `SyntrixGui.IsAvailable` is false (dedicated server, Syntrix older than 1.2 or not ready yet). Check it before building a window.
- **New endpoint does nothing:** the running Syntrix is older than the dock file. `Syx.Has("Grids.Capture")` tells whether the endpoint exists; the version table is in [[Docking and Versions]].
- **F opens the terminal instead of your action:** the block's entity container lacks the `SyntrixUse` component, or the block key in `UseRegister` is not `TypeId/SubtypeId` of the block (see [[Block Features]]).
- **Fixed screen stays empty or the K menu still shows screen settings:** the block key or the surface index is wrong, or your function returns `null`/`""`.
- **Admin-only block shows for players:** the rule is registered only on one machine; call `AdminBlockRegister` on the server and on every player. Players without admin rank can still weld such a block from a projection; the rule only hides it in the G menu and its search.
- **`GridsSpawn` returns -2 (`GridBlocked`):** a grid or a character is in the place; check with `GridsFits` first. -3 means the call was not made on the server.
- **`PriceAsk` returns -1:** no price giver for that service name, or it answered -1. Use your own price then.
- **`RepGet` returns `int.MinValue`:** the faction tag does not exist in the world (factions come from `Factions.sbc` or the game) or Syntrix is missing.
- **Terminal or turrets show other tiers than your mod:** the game's economy definition still has the vanilla scale; the faction mod ships `MySessionComponentEconomyDefinition` with the same range as `RepDefineScale` (see [[Reputation]]).
- **F or K does nothing at an NPC block, a red notice says the faction refuses you:** your reputation with the block's faction is in a tier without trade (1.4.1, see [[Reputation]]). Raise it, e.g. `/syxrep set <TAG> <value>` as admin.
- **Block lights are gone after a restart:** the state is not saved; set it again when the block loads.
