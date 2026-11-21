# HUD Values (1.5)

Since 1.5.0 Syntrix keeps a shared table of HUD values on the player's machine. Mods that know something about the player's situation write values (environment, hover thrusters, shields, the world clock), mods that show something read them (a HUD mod, an overlay). Writer and reader do not need to know each other, only the key.

- Keys carry the writer's prefix: `Hover.Target`, `Shields.Fraction`.
- Values are `double` (int, float and bool are turned into double) or `string`; `null` removes the key and the display hides it.
- Syntrix keeps the last value of every key, so a display that docks later still sees everything sent before. Send only on change.
- Players only: on a dedicated server all calls do nothing.
- The world clock writes its own values: `Time.Local` (hours, null without local time), `Time.Night` (1/0), `Time.SunHeight` (degrees), `Time.WorldYear`, `Time.WorldDay`, `Time.WorldHour`, `Time.Calendar` (calendar name) and `Time.CalendarDate` (date text), both null outside a calendar's planets.

```csharp
// writer (player's machine)
Syx.HudSet("MyMod.Speed", 12.5);
Syx.HudSet("MyMod.Speed", null);                 // hide it

// reader (player's machine)
double hour = Syx.HudNumber("Time.Local", -1);   // -1 when there is no value
string zone = Syx.HudText("MyMod.Zone");          // null when there is no value
foreach (var key in Syx.HudKeys()) { /* fill the display once after docking */ }
Syx.Subscribe(SyntrixApi.HudEvent, payload =>
{
    var kv = (MyTuple<string, object>)payload;   // key, value (null = removed)
});
```

Endpoints: `Hud.Set`, `Hud.Get`, `Hud.Keys`; event `Syntrix.Hud` (`HudEvent`).
