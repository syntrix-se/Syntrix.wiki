# Accounts and Time (1.5)

## Accounts (server)

Player money and faction accounts for all mods, so two mods never charge the same money twice.

```csharp
long balance = Syx.AccountBalance(identityId);                 // -1 while the player is offline
bool paid    = Syx.AccountCharge(identityId, 500, "MyMod.Repair");   // false: not enough money or offline
Syx.AccountPay(identityId, 200, "MyMod.Reward");
long bank    = Syx.AccountFactionBalance("ABC");
Syx.AccountFactionChange("ABC", -200, "MyMod.Reward");
```

- Charges of the same frame are counted together: two charges can only both pass when the money is enough for both.
- Every change raises `Syntrix.Account.Changed` (`AccountChangedEvent`) on the server with identity, faction tag, delta and reason.
- Prices after reputation: `Syx.RepPrice(identityId, "ABC", price, playerBuys)`, see [[Reputation]].

## World clock

One world date and one local time of day for all mods. The settings are a file in the world storage, `Syntrix-Time.xml`; the server writes the defaults on first start, players get the server's clock and settings.

| Setting | Default | Meaning |
|---|---|---|
| `Factor` | 6 | world time runs this many times faster than real time |
| `ReferenceDate`, `StartYear`, `StartDay`, `StartHour` | | world date at the reference date |
| `YearLength` | 365 | days per world year |
| `RotateSky`, `CoupleSun` | | sky rotation on the player's machine, sun aligned with the world clock |
| `Calendars` | Earth | per planet: name, planet names, kind (`Date` or `Days`), start |

```csharp
DateTime utc  = Syx.TimeUtc;                  // server clock, also on players
double days   = Syx.TimeWorldDays;            // world days since the start
var date      = Syx.TimeWorldDate();          // year, day, hour
string text   = Syx.TimeWorldText();          // formatted in the player's language
var local     = Syx.TimeLocal(position);      // valid, hours 0 to 24, sun height in degrees, night
string clock  = Syx.TimeLocalText(position);  // "--:--" in space
var calendar  = Syx.TimeCalendar(position);   // calendar name and date of the planet, or nulls
bool night    = Syx.TimeIsNight(position);
Syx.Subscribe(SyntrixApi.TimeNewDayEvent, payload => OnNewDay());   // server, once per world day
```

- `Syntrix.Time.Hud` (`TimeHudEvent`) gives HUD mods the values of the player's place (local time, night, sun height, world year, day, hour, calendar and date).
- In game: event controller events "time of day" and "day/night", the slider for the hour in the event controller, programmable block properties `Syx.LocalTime`, `Syx.Night`, `Syx.SunHeight`, `Syx.WorldTime`, `Syx.WorldYear`, `Syx.WorldDay`, `Syx.WorldHour`, `Syx.Calendar`, AutoLCD commands `WorldTime` and `LocalTime`, chat command `/syxtime`.
