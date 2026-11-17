# Getting Started

1. Subscribe to Syntrix in the Steam Workshop. In your mod's Workshop page add Syntrix under **Required items** so players and servers get it automatically. Syntrix itself requires **Rich HUD Master** (Workshop 1965654081); it comes along as a dependency.
2. Copy `Api/SyntrixApi.cs` from the repository into your script folder, e.g. `Data/Scripts/MyMod/SyntrixApi.cs`. Do not change it; update it by copying a newer one. For windows, HUD elements or Rich HUD terminal pages also copy `Api/SyntrixUi.cs`, `Api/SyntrixUi.Controls.cs` and `Api/SyntrixUi.Terminal.cs` (always the three together, see [[UI]]).
3. Create one `SyntrixApi` in your session component:

```csharp
[MySessionComponentDescriptor(MyUpdateOrder.NoUpdate)]
public class MySession : MySessionComponentBase
{
    public static readonly SyntrixApi Syx = new SyntrixApi();

    public override void LoadData()
    {
        Syx.Load("MyMod", OnReady);   // the name appears in logs and in /syntrix
        // describe terminal controls here, they are created later
        // registrations (net channels, change handlers, chat commands, events, settings) may come here too
    }

    void OnReady()
    {
        // everything that sends: network, events, notifications
    }

    protected override void UnloadData()
    {
        SyntrixControls<IMyDoor>.Unload();   // once per block type you used
        Syx.Unload();
    }
}
```

4. Start a world with your mod and Syntrix, type `/syntrix` in chat: your mod is listed as docked.

The repository's `Examples/ExampleMod` uses every service once, including a window with a drop-down, a tree and a progress bar, and a Rich HUD terminal page.

## Rules of thumb

- Use your mod name as prefix for net channels (`MyMod.sync`), event names (`MyMod.alarm`), as `modKey` for block settings and in control ids.
- Registrations may be made right after `Load`: the dock file keeps them and hands them over when Syntrix is ready. Sending only works after `OnReady`.
- `OnReady` runs once on every machine (server and each player).
- Everything is safe before `OnReady` or without Syntrix: calls simply do nothing.
