# Reputation (1.4)

Reputation of players with factions, shared by every mod. **One mod**, the faction mod, defines on the server the scale, the tiers and the factions. **Any mod** may change a value or read it, also on the player's machine. Syntrix gives the start values, keeps every value inside its limits, passes shares on to linked factions, sends the values to the players and shows each change.

The values themselves stay in the game (`MyAPIGateway.Session.Factions`), so the terminal, turrets and vanilla stores see the same reputation.

## Defining (server, faction mod only)

Definitions may be made right after `Syx.Load`; players get them from the server, also when they join later.

```csharp
// scale; also the limits of every faction without own limits (default: -1500 to 1500 like vanilla)
Syx.RepDefineScale(0, 30000);

// tiers: text key of the name, lowest value, trade percent, goods level (0 = no trade)
Syx.RepDefineTiers(new List<MyTuple<string, int, float, int>>
{
    new MyTuple<string, int, float, int>("MyMod_TierHostile",  0,     0f, 0),
    new MyTuple<string, int, float, int>("MyMod_TierNeutral",  12001, 0f, 1),
    new MyTuple<string, int, float, int>("MyMod_TierFriendly", 18001, 5f, 1),
    new MyTuple<string, int, float, int>("MyMod_TierAllied",   24001, 10f, 2),
});

// faction: start value, lowest and highest value, lowest tier that trades (-1 = as the tier says)
Syx.RepDefineFaction("ABC", 15000, 12001, 30000);   // never below neutral
Syx.RepDefineFaction("XYZ", 9000);                  // limits of the scale
Syx.RepDefineFaction("BLK", 9000, int.MinValue, int.MaxValue, 0);   // trades even at the lowest tier

Syx.RepDefineRecovery("XYZ", 50, 12000);   // +50 per online hour, up to 12000
Syx.RepDefineLink("ABC", "XYZ", -0.02f);   // a change at ABC moves XYZ by 2 % the other way
Syx.RepSetBetween("ABC", "XYZ", 3000);     // faction to faction, also on every player's machine

Syx.RepClearDefinitions();   // before defining everything again, e.g. after reloading a settings file
```

- **Start value:** given once per player and faction, the first time the player is seen with that definition. Only these marks are saved (world storage, `Syntrix-Reputation-Start.txt`); `RepResetStart(identity)` gives all start values again.
- **Limits:** every value stays between min and max, also when the game or another mod changes it. The game reports a change before it stores it, so Syntrix corrects it in the next frame.
- **Trade percent:** discount on buying and markup on selling at that tier. The goods level says which goods a tier opens; 0 means no trade. `tradeFrom` lets a faction trade basic goods (0 %) from a lower tier, e.g. an underworld trader.
- **Links:** one step only. The share is taken from the change actually applied and stays inside the limits of the linked faction. A factor of 0 removes the link.
- **Game scale:** the reputation range and the vanilla tiers of the game itself come from its economy definition (`MySessionComponentEconomyDefinition`). A faction mod with an own scale ships that definition with the same range, otherwise the terminal and turrets read the values on the vanilla scale.

## Changing (server, any mod)

```csharp
int applied = Syx.RepChange(identityId, "ABC", -300, "MyMod.BaseCore");                   // linked factions follow
Syx.RepChange(identityId, "ABC", 20, "MyMod.Delivery", SyntrixApi.RepQuiet);              // no notice, no links
Syx.RepChange(identityId, "ABC", 20, "MyMod.Delivery", SyntrixApi.RepPropagate | SyntrixApi.RepQuiet);
Syx.RepSet(identityId, "ABC", 15000, "MyMod.Admin");                                       // no notice of the amount
```

- `RepChange` returns the change actually applied (0 at a limit). The default flag is `RepPropagate`.
- The player sees the amount of a change, summed up over two seconds, unless `RepQuiet`, and always a notice when the tier changes. Both in the player's own language (text keys `Syntrix_Rep_Change`, `Syntrix_Rep_TierUp`, `Syntrix_Rep_TierDown`).
- Use your mod name as prefix of the reason; it is passed on in the event.

## Reading (server and the player's own machine)

```csharp
int value = Syx.RepGet(identityId, "ABC");               // int.MinValue: no such faction or no Syntrix
var info  = Syx.RepInfo(identityId, "ABC");              // value, tier index, trade percent, goods level
int tier  = Syx.RepTierOf(value);                        // -1 without tiers
var t     = Syx.RepTier(tier);                           // text key, lowest, highest value, percent, goods level
int count = Syx.RepTierCount;
var scale = Syx.RepScale;                                // lowest and highest value
var lim   = Syx.RepLimits("ABC");
string[] tags = Syx.RepFactions();                       // sorted, empty without Syntrix
```

The game does not send values set by scripts to the players. Syntrix does, so `RepGet` and `RepInfo` give the right value on the player's machine too, e.g. for a store window or a screen.

## Event

```csharp
Syx.RepOnChanged((identity, tag, oldValue, newValue, reason) => { ... });
// the same as Syx.Subscribe(SyntrixApi.RepChangedEvent, ...) with MyTuple<long, string, int, int, string>
```

Raised on the server and on the player's own machine, for changes by mods, by the game (reason `Game.` plus the game's reason) and by the recovery (reason `Syntrix.Recovery`).

## Use objects (1.4.1)

F and K at blocks with the use object `SyntrixUse` stay closed for a player when the block's faction does not trade with them (goods level 0, `tradeFrom` counts). The player sees `Syntrix_Rep_Refused` ("{0} refuses you access: your reputation is too low."). Members and factions without a definition are not affected. See [[Block Features]].

## Gate and price (1.5)

The same gate works for any block type, also Vanilla blocks without `SyntrixUse` (stores, for example): K and F close for a player below the lowest goods level.

```csharp
Syx.RepGateType("MyObjectBuilder_StoreBlock", 1);   // all machines: every store needs goods level 1
Syx.RepGateBlock(store.EntityId, 2);                // server: this store needs level 2
bool refused = Syx.RepRefuses(store.EntityId, identityId);
long price   = Syx.RepPrice(identityId, "ABC", 500, true);   // player buys: minus the trade percent
```

A block's own level wins over its type's; without either the level is 1.

The Vanilla store window is no terminal, so a mod cannot close it. Stores, vending machines and doors that shall follow the gate get the use object `SyntrixUse`. Syntrix then checks F first and hands the press on to the block's own Vanilla use point, see [[Block Features]].

## Chat command (admins)

```
/syxrep list [player]
/syxrep set [player] <TAG> <value>
/syxrep add [player] <TAG> <amount>
/syxrep reset <player>
```

Without a player, `set` and `add` work on the admin who types it. `reset` gives the player all start values again.
