# Troubleshooting

Syntrix writes lines starting with `Syntrix:` into the game log (`SpaceEngineers.log`, on servers the Torch or dedicated server log).

| Log line | Meaning |
|---|---|
| `Syntrix 1.0.0 (API 1) started, server` | Syntrix runs. |
| `Docked: MyMod (dock file version 1)` | Your mod docked. |
| `MyMod: MyMod needs the Syntrix framework mod, which is not loaded.` | Syntrix is missing from the mod list. |
| `... uses dock file version N, oldest supported is M` | Copy a newer `SyntrixApi.cs` into that mod. |
| `Another Syntrix copy ... stays inactive.` | Two copies are loaded; the newer runs. Harmless. |
| `Net channel 'X' of A is already used by B` | Two mods use the same channel name. Prefix with your mod name. |
| `Chat command /x of A is already used by B` | Choose another command. |

## Common mistakes

- **Vanilla terminal controls missing:** controls were added in `LoadData` with `AddControl`. Describe them with `SyntrixControls<T>` instead.
- **Toolbar action does nothing on a dedicated server:** call `SyntrixControls<T>.EnsureCreated()` from the block's game logic.
- **Setting changes on the player but not on the server:** the player lacks access to the block (ownership/sharing); the server sends the real value back.
- **Net handler gets messages meant for the server and for the player:** on a hosting player both share one process; check `Syx.IsServer`.
