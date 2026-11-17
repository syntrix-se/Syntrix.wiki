# Troubleshooting

Syntrix writes lines starting with `Syntrix:` into the game log (`SpaceEngineers.log`, on servers the Torch or dedicated server log).

| Log line | Meaning |
|---|---|
| `Syntrix 1.1.0 (API 2) started, server` | Syntrix runs (`client with player` on a player). |
| `Docked: MyMod (dock file version 2)` | Your mod docked. |
| `UI ready (Rich HUD)` | The UI service works on this player. |
| `UI not available: Rich HUD Master (Workshop 1965654081) is not loaded` | Rich HUD Master is missing from the mod list; windows and key binds are off. Admins also see a chat line. |
| `MyMod: MyMod needs the Syntrix framework mod, which is not loaded.` | Syntrix is missing from the mod list. |
| `... uses dock file version N, oldest supported is M` | Copy a newer `SyntrixApi.cs` into that mod. |
| `Another Syntrix copy ... stays inactive.` | Two copies are loaded; the newer runs. Harmless. |
| `Net channel 'X' of A is already used by B` | Two mods use the same channel name. Prefix with your mod name. |
| `Chat command /x of A is already used by B` | Choose another command. |
| `settings 'X' of A have N characters, more than ...` | The settings text is too long; keep it below 50,000 characters. |
| `UI: key binds of A not saved` | The local storage could not be written; the binds fall back to the defaults next time. |

## Common mistakes

- **Vanilla terminal controls missing:** controls were added in `LoadData` with `AddControl`. Describe them with `SyntrixControls<T>` instead.
- **Toolbar action or script property does nothing on a dedicated server:** call `SyntrixControls<T>.EnsureCreated()` from the block's game logic.
- **Setting changes on the player but not on the server:** the player lacks access to the block (ownership/sharing); the server sends the real value back.
- **Net handler gets messages meant for the server and for the player:** on a hosting player both share one process; check `Syx.IsServer`.
- **Window or terminal page missing after a Rich HUD restart:** build the UI in `onReady` of `SyntrixUi.Load`; it runs again after a restart, when all elements were lost.
- **Compile error about `SyntrixUi`:** copy all three `SyntrixUi*.cs` files, not only `SyntrixUi.cs`.
- **Element does nothing:** its `Handle` is 0, it was made before the UI was ready or under a parent it cannot have (e.g. a terminal control outside a tile, a non-text element in a tree box).
