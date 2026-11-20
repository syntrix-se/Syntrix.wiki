# Window service (1.2 and newer)

Windows and screen overlays for your mod, in the Vanilla style, built on the game's own `MyModScreen` (Esc closes, pause in single player, cursor, close button). Space Engineers mods cannot use classes of another mod, so Syntrix creates the real elements and hands your mod **handles**; the optional dock file `Api/SyntrixGui.cs` wraps them in typed classes. Copy it next to `SyntrixApi.cs`.

**Rich HUD is gone since 1.2.** Syntrix no longer ships the Rich HUD client and no longer needs Rich HUD Master; the dock files `SyntrixUi*.cs` do not exist any more. The old `Ui.*` endpoints (API 2) stay registered, do nothing and write one log line per session. Mods that want Rich HUD itself (HUD spaces, terminal pages, 3D elements) find the old service as source in the module [`syntrix-se/Syntrix.RichHud`](https://github.com/syntrix-se/Syntrix.RichHud).

Players only: on a dedicated server the service is off (`State == -1`, `IsAvailable == false`) and every call does nothing. The game allows four mod windows at the same time.

## Setup

```csharp
readonly SyntrixApi _syx = new SyntrixApi();
SyntrixGui _gui;

public override void LoadData()
{
    _syx.Load("MyMod");
    _gui = new SyntrixGui(_syx);          // after Load
}

void OpenWindow()
{
    if (!_gui.IsAvailable)                // Syntrix 1.2 or newer, player only
        return;
    var window = _gui.Window("My window");     // Vanilla terminal size by default
    var root = window.AddStack(false, 10f);    // vertical stack, spacing 10
    root.FillWidth = root.FillHeight = true;
    var text = root.AddLabel("Hello [color=#5AC8DC]world[/color], see [link=help]help[/link].");
    text.Link += target => MyAPIGateway.Utilities.ShowMessage("MyMod", target);
    var list = root.AddList();
    list.ItemAdd("plate", "Steel plate", "MyObjectBuilder_Component/SteelPlate");
    list.Selected += (index, key) => MyAPIGateway.Utilities.ShowMessage("MyMod", key);
    root.AddButton("Close", () => window.Close());
    window.Open();
}

protected override void UnloadData()
{
    _gui.Release();    // before _syx.Unload()
    _syx.Unload();
}
```

- Events (`Click`, `Changed`, `Selected` ...) are queued and run after the input pass, so a handler may rebuild the window.
- `_gui.AvailabilityChanged` fires when the service becomes available or not.
- Without Syntrix every element is invalid (`IsValid == false`) and all calls are ignored; nothing throws.

## Elements

Every element is added to a parent with an `Add...` method; all have position and size (`Size`, `Offset`, `Anchor`, `FillWidth`, `FillHeight`, `Padding`), colours, `Tooltip`, `Visible` and `Enabled`.

| Element | Factory | Use |
|---|---|---|
| Window | `_gui.Window(title)` | header, close button, Esc, optional pause; `Open()`, `Close()`, `Title`, `WindowSize`, `Pause` |
| Overlay | `_gui.Overlay()` | drawing on the screen without a window; layer below or above the HUD, hidden with the HUD and in menus unless `ShowInMenus` |
| Panel | `AddPanel(style)` | background and border (`GuiStyleId`: Default, Dark, Border, List, None, Toggle) |
| Stack | `AddStack(horizontal, spacing)` | rows or columns |
| Scroll area | `AddScroll()` | scrolls its content; `ScrollTo`, `ScrollToEnd` |
| Label | `AddLabel(text)` | wrapping text with markup and links |
| Button | `AddButton(text, onClick)` | text and optional icon, `Checked` for toggles |
| Image | `AddImage(material)` | a material |
| Text field | `AddTextField(text)` | one or more lines, `Placeholder`, `MaxLength`, `Submitted` |
| List | `AddList()` | icons (materials or definition ids), columns, second text, badge |
| Tree | `AddTree()` | items with a parent key, `Expanded` |
| Table | `AddTable()` | `SetHeader`, `SetWidths` (relative), `AddRow`, markup and links in cells |
| Check box, slider, progress bar | `AddCheckBox`, `AddSlider(min, max, value)`, `AddProgressBar()` | |
| Tabs, drop-down | `AddTabs()`, `AddDropdown()` | items with key and text |
| Drawing area | `AddCanvas(draw)` | own drawing and mouse events for special cases |

List-like elements take items with `ItemAdd(key, text, icons, parentKey)`; `Selected` gives the index and key, `SelectedKey` and `Selection` read it.

`_gui.Confirm(title, text, yes, no, answer)` shows a confirmation window. `_gui.Measure(text)`, `ScreenSize`, `Scale`, `Cursor` and `WindowCount` help with layout. The materials `SyxGui_GridLarge` and `SyxGui_GridSmall` are the grid size symbols of the G menu, for icons in lists of grids.

## Text markup

`[b]`, `[i]`, `[u]`, `[color=#RRGGBB]`, `[size=1.2]`, `[font=Name]`, `[align=center]`, `[link=target]`, each closed with `[/tag]`; `[[` is a literal `[`. Use `SyntrixGui.Escape(text)` for user text and `SyntrixGui.Hex(color)` for colours.

## Everything else

Every property without a typed wrapper is reachable with `SetBool`/`GetBool`, `SetInt`, `SetFloat`, `SetVector`, `SetColor` and `SetText` and the numbers of `GuiProp`; element kinds are `GuiKind`, events `GuiEvent`. These numbers never change meaning (see [[Docking and Versions]]).

The repository's `Examples/ExampleMod` builds a window with a formatted label, list, text field, drop-down, tree, table, progress bar, buttons and a confirmation.
