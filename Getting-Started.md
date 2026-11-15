# Getting Started

1. Subscribe to Syntrix in the Steam Workshop. In your mod's Workshop page add Syntrix under **Required items** so players and servers get it automatically.
2. Copy `Api/SyntrixApi.cs` from the repository into your script folder, e.g. `Data/Scripts/MyMod/SyntrixApi.cs`. Do not change it; update it by copying a newer one.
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
    }

    void OnReady()
    {
        // register chat commands, net channels, change handlers
    }

    protected override void UnloadData()
    {
        SyntrixControls<IMyDoor>.Unload();   // once per block type you used
        Syx.Unload();
    }
}
```

4. Start a world with your mod and Syntrix, type `/syntrix` in chat: your mod is listed as docked.

The repository's `Examples/ExampleMod` uses every service once.

## Rules of thumb

- Use your mod name as prefix for net channels (`MyMod.sync`), as `modKey` for block settings and in control ids.
- `OnReady` runs once on every machine (server and each player). Register handlers there.
- Everything is safe before `OnReady` or without Syntrix: calls simply do nothing.
