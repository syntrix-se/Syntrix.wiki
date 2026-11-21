# Block features

Services for blocks and their screens. All endpoints are reached through the dock file `Api/SyntrixApi.cs`; the calls do nothing without Syntrix. "Block key" is `TypeId/SubtypeId` without `MyObjectBuilder_`, e.g. `FunctionalBlock/MyTerminal`.

## F action (1.2, use object since 1.3)

A block gets its own F action; K still opens the Vanilla terminal. Without a registered action F opens the terminal of the block. Players only.

Since 1.5 a block with `SyntrixUse` and no registered action keeps its Vanilla use points (store, vending machine buttons, door, conveyor port). Syntrix hands every press on to them after the reputation gate. The Vanilla use object is added once as a small detector inside the Syntrix one and is saved with the block.

```csharp
Syx.UseRegister("FunctionalBlock/MyTerminal", "MyMod_UseHint", (entityId, action) => OpenWindow(entityId));
Syx.UseUnregister("FunctionalBlock/MyTerminal");
```

- `hintKey` is a text key for the hint shown while aiming at the block (`{0}` is the key); `null` shows "Use".
- The handler runs on the player who pressed F.
- The block needs the use object that Syntrix ships. Since 1.3 you need no own definition of it; add one component to the block's entity container:

```xml
<EntityContainers>
  <Container>
    <Id><TypeId>FunctionalBlock</TypeId><SubtypeId>MyTerminal</SubtypeId></Id>
    <DefaultComponents>
      <Component BuilderType="MyObjectBuilder_UseObjectsComponent" SubtypeId="SyntrixUse" ForceCreate="true" />
    </DefaultComponents>
  </Container>
</EntityContainers>
```

**Reputation (1.4.1):** if the block belongs to a faction with reputation rules (see [[Reputation]]) and that faction does not trade with the player (goods level 0), F and K stay closed and the player sees the notice `Syntrix_Rep_Refused`. Members of the faction and factions without rules are not affected. Your handler is not called then, so you need no check of your own.

`SyntrixUse` is a `UseObjectsComponent` with `LoadFromModel` and `UseObjectTypeOverride` `syntrix`, so it works for every mod. See `Examples/ExampleMod/Data/EntityComponents_SyntrixExample.sbc`.

## Fixed screens (1.3, players)

A mod hands over the content of a block's screen as lines. Syntrix draws it in one board style within 150 m, only when the content changed, and removes the screen settings from the K menu of the blocks it draws on (since 1.5 only those whose content is not empty, so other blocks of the type keep them). Use it for status boards of stations.

```csharp
Syx.ScreenRegister("FunctionalBlock/MyTerminal", 0, entityId =>
{
    return SyntrixApi.ScreenTitle("Danger", "My station")
         + SyntrixApi.ScreenLine('N', "Hangar 1")
         + SyntrixApi.ScreenLine('V', "3 of 5 slots free")
         + SyntrixApi.ScreenLine('H', "Press {F} to open");
});
Syx.ScreenRefresh(entityId);   // draw again at the next pass
```

- `surface` is the screen index of the block (0 = first). The function is called about every 100 frames for each such block within 150 m; `null` or `""` leaves the screen as it is. A `null` function removes the registration.
- Line kinds: `A` alarm bar, `N` name, `S` small, `V` value, `H` hint (bullet), `F` foot (bottom line), `G` gap. `{F}` in a text becomes the key of the use control. `ScreenTitle(symbol, text)` makes the title line with an optional LCD texture subtype as symbol.
- The board scales with the screen width. Since 1.5, a board whose lines do not fit the height is drawn smaller until they fit (e.g. the wide, low screen of the store block); boards that fit stay as they are.
- May be called before Syntrix is ready.

## Admin-only blocks (1.3)

Block types that only admins may build: they show in the G menu and its search only while the local player is admin and, in survival, has creative tools on (Alt+F10). Since 1.5 the server no longer razes such a block built by a player without admin rank; `noticeKey` and `fallback` have no effect.

```csharp
Syx.AdminBlockRegister("FunctionalBlock/MyStation", "MyMod_AdminOnly", "Only admins may build this.");
Syx.AdminBlockUnregister("FunctionalBlock/MyStation");
```

Call it on every machine (server and players). Only the mod that registered a block type can remove the rule.

Block variant groups (1.5): a block that the game reaches as a variant of another block of its group stays hidden for admins too, so the group shows as one entry. Keep `GuiVisible` false and `Public` false in the definition; Syntrix sets both at runtime.

G menu search (1.5): the search skips blocks with `Public` false but ignores `GuiVisible` and categories. So on a player machine Syntrix sets `Public` by the admin rank too; a dedicated server keeps it on, so admins can build. The game checks `Public` on building nowhere. In single player and for the host of a listen server the game always gives rank Owner; that is why creative tools count too. With research on and creative tools off, the game itself hides a category with no researched block, so the NPC category and the search then agree.

### G menu category NPC (1.5)

Syntrix defines the G menu category `NPC` (`Data/BlockCategories_Syntrix.sbc`, Name `SyxNpc`) with `AvailableInSurvival` false: in survival the game shows it to admins only. Put your NPC blocks there and in no other category. The game merges categories with the same Name, and the first one that loads keeps its settings, so repeat `DisplayName` and `AvailableInSurvival` exactly as here:

```xml
<Category xsi:type="MyObjectBuilder_GuiBlockCategoryDefinition">
  <Id>
    <TypeId>GuiBlockCategoryDefinition</TypeId>
    <SubtypeId />
  </Id>
  <DisplayName>NPC</DisplayName>
  <AvailableInSurvival>false</AvailableInSurvival>
  <Name>SyxNpc</Name>
  <ItemIds>
    <string>FunctionalBlock/MyNpcStation</string>
  </ItemIds>
</Category>
```

## Block lights (1.3)

The server sets colour, brightness and blinking of an emissive part of a block, for status lights. Syntrix keeps the state, sends it to every player (also to players who join later) and paints it again within 300 m whenever the game repaints the block (on, off, damage). The state is not saved: set it again after a restart.

```csharp
Syx.LightsSet(door.EntityId, null, Color.Red, 1f, 1.0f);   // part null = "Emissive"; blink period in seconds, 0 = steady
Syx.LightsClear(door.EntityId, null);                      // give the part (null = all set by mods) back to the game
```

On a player, `LightsSet` changes only that player's view.

## Short sounds (1.3)

The server plays a short sound for the players within a radius (1 to 200 m; at most 32 at the same time). Cue names as in `Audio.sbc` without `Arc`/`Real`, e.g. `HudUnable`. Loops belong in a sound block.

```csharp
Syx.SoundPlay(block.EntityId, "HudUnable", 30);               // follows the block
Syx.SoundPlayAt(position, "SoundBlockAlert2", 50);            // at a place
```

On a player the sound plays only there.

## Near players (1.3)

Helpers in the dock file without endpoint:

- `Syx.NotifyNear(position, radius, textKey, fallback, args)`: like `Notify`, to every player whose character is within the radius, each in their language.
- `SyntrixApi.PlayersNear(position, radius)` and `SyntrixApi.PlayersIn(box, bodyRadius)`: players near a place or inside an oriented box.
- `SyntrixControls<T>.Combo(...)` with a function that returns the entries per block, plus `SyntrixControls<T>.CurrentBlock`.
