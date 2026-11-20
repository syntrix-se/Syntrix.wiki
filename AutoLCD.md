# AutoLCD (1.5)

Since 1.5.0 Syntrix contains AutoLCD: text screens with `[LCD]` in their name are filled without a programmable block. It is operated like **Automatic LCDs 2** by MMaster, so existing screens keep working; it is an own implementation under the MIT license, no code of it was used.

- Runs on the server, within a time budget per tick, in the active Syntrix copy only.
- Built-in commands: inventory, cargo, power, blocks, gas, ship, text, time, reputation; the world clock adds `WorldTime` and `LocalTime`.
- Actions for buttons and timers: `SyxAutoLcd.ScrollUp`, `SyxAutoLcd.ScrollDown`, `SyxAutoLcd.Clear`, `SyxAutoLcd.Boot`.
- Chat command `/syxlcd`.
- Settings: `Syntrix-AutoLcd.xml` in the world storage of Syntrix, written with defaults by the server on first start.
- Screen texts come from `MyTexts_AutoLcd*.resx` of any loaded mod, with English fallbacks in the code.

## Own commands

A mod adds a command through events, no dock file change is needed. Publish on the server, and again when AutoLCD reports ready:

```csharp
Func<IMyTerminalBlock, string[], List<MyTuple<string, string, float>>> lines = (screen, args) =>
    new List<MyTuple<string, string, float>> { new MyTuple<string, string, float>("Stock", "42", 0.42f) };
_syx.Publish("SyxAutoLcd.RegisterCommand", new MyTuple<string, Func<IMyTerminalBlock, string[], List<MyTuple<string, string, float>>>>("MyStock", lines));
_syx.Subscribe("SyxAutoLcd.Ready", payload => { /* publish again */ });
```

Each line is label, value and bar fill from 0 to 1 (negative: no bar). `SyxAutoLcd.RegisterCommandTimed` takes the seconds between two runs as a middle value, for commands that are expensive to compute.

Values for LCDs go through an AutoLCD command, not an own LCD script.
