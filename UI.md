# UI service

Windows, controls, HUD overlays, 3D HUD elements, custom drawing and Rich HUD terminal pages for your mod, drawn by the Rich HUD Framework. Space Engineers mods cannot use classes of another mod, so Syntrix carries the Rich HUD client, creates the real elements and hands your mod **handles**. Three dock files wrap the handles in typed classes; copy them together next to `SyntrixApi.cs`:

- `Api/SyntrixUi.cs`: the service, base elements, constants (`UiKind`, `UiProp`, `UiEvent`, `UiAlign`, `UiDim`, `UiSizing`, `UiText`, `UiScreen`)
- `Api/SyntrixUi.Controls.cs`: Rich HUD controls, HUD spaces and shapes
- `Api/SyntrixUi.Terminal.cs`: Rich HUD terminal pages and controls

Needs **Rich HUD Master** (Workshop 1965654081) in the world; it is a dependency of Syntrix. Players only: on a dedicated server the service is off (`State == -1`) and every call does nothing.

## Setup

```csharp
readonly SyntrixApi _syx = new SyntrixApi();
SyntrixUi _ui;

public override void LoadData()
{
    _syx.Load("MyMod");
    _ui = new SyntrixUi(_syx);
    _ui.Load(Build, onLost: null, onUnavailable: () => { /* tell the player, e.g. in your own language */ });
    _ui.Bind("OpenWindow", "F7", () => { if (_window != null) _window.Toggle(); });
    _ui.BindPage("My Mod");
}

protected override void UnloadData()
{
    _ui.Unload();
    _syx.Unload();
}
```

- `onReady` (`Build` above) runs when Rich HUD is ready. Build all elements there, terminal pages too. If Rich HUD restarts, all elements are lost: `onLost` runs, then `onReady` again.
- `Unload` removes all elements of the mod and saves its key binds.
- Without Syntrix or Rich HUD every factory returns an element with `Handle == 0`; all calls on it are ignored, nothing throws.

## Base elements (`SyntrixUi.cs`)

| Factory | Rich HUD element | Use |
|---|---|---|
| `Window(title)` | window | header, body, drag, resize; starts hidden, `Open`/`Close`/`Toggle` |
| `Panel(parent)` | background + border + mouse input | rows, cards, tabs, custom buttons; `HighlightColor` under the cursor |
| `Label(parent, text)` | label | markup text, wrapping, links (`OnLink`) |
| `LabelBox(parent, text)` | label box | text on a coloured background (badges) |
| `Button(parent, text)` | label box button | text button with highlight and optional border |
| `TextField(parent)` | text field | one line entry, placeholder, filter, `OnTextChanged`, `OnSubmit` |
| `Box(parent, texture)` | textured box | colour or image (transparent material), atlas regions |
| `Border(parent)` | border box | frame line |
| `ScrollBox(parent, vertical)` | scroll box | lists; children become entries, hidden children leave the list |
| `Chain(parent, vertical)` | chain | stacks that size themselves |
| `Empty(parent)` | empty element | anchor, spacer, group |
| `ClickArea(parent)` | mouse input | invisible click zone |
| `CheckBox(parent)`, `Slider(parent)` | check box, slider box | values with `OnChanged` |

## Controls (`SyntrixUi.Controls.cs`)

| Factory | Rich HUD element | Use |
|---|---|---|
| `TextBox(parent, text)` | text box | multi-line editor: selection, clipboard keys, caret, `EnableEditing`, `Wrap`, `CharFilter`, `Select`, `OnTextChanged` |
| `Dropdown(parent)` | drop-down | entries with key and text; `OnSelected(key)` |
| `ListBox(parent)` | list box | scrolling list of entries; `OnSelected(key)` |
| `TreeList(parent, header)` | tree list | collapsible list of entries; `OnSelected`, `OnToggled`, `IsOpen` |
| `TreeBox(parent, header)` | tree box | collapsible node; its children (labels, label buttons, text boxes, tree lists, tree boxes) are the entries, so trees nest; `OnSelected(childHandle)`, `OnToggled` |
| `ColorPicker(parent, name, hsv)` | colour picker RGB / HSV | `Value` (colour), `Hsv` (hue 0..360, saturation and value 0..100), `OnChanged(color)` |
| `OnOffButton(parent)` | on/off button | two buttons; `OnText`, `OffText`, `OnChanged(bool)` |
| `NamedCheckBox(parent, name)` | named check box | check box with a name |
| `NamedOnOffButton(parent, name)` | named on/off button | on/off with a name |
| `NamedSlider(parent, name)` | named slider box | slider with name and `ValueText` |
| `ScrollBar(parent)` | scroll bar | own scrolling content; `VisiblePercent` |
| `SliderBar(parent)` | slider bar | bare bar, e.g. a progress bar (`SliderVisible = false`, `InputEnabled = false`) |
| `IconButton(parent, texture)` | button | clickable image with highlight |
| `LabelButton(parent, text)` | label button | clickable text |
| `BorderedButton(parent, text)` | bordered button | button in the Rich HUD terminal style |
| `DoubleLabelBox(parent, left, right)` | double label box | two texts on one background |
| `RadialSelection(parent)` | radial selection box | pie menu; its children are the slots; `HighlightIndex`, `SelectedIndex`, `UseGestureInput` |
| `CamSpace(parent)`, `WorldSpace(parent)`, `ScaledSpace(parent)` | HUD space nodes | 3D HUD, see below |
| `Line(parent)`, `Polygon(parent, sides)`, `Ring(parent, innerRadius)`, `Mesh(parent)` | billboards | custom drawing, see below |

List entries (drop-down, list box, tree list, terminal drop-down and list): `Add(key, text)`, `Insert(index, key, text)`, `RemoveAt`, `ClearItems`, `SetItemText`, `SetItemEnabled` (hidden when false), `KeyAt`, `IndexOf(key)`, `ItemCount`, `SelectedIndex`, `SelectedKey`.

## Terminal pages (`SyntrixUi.Terminal.cs`)

Pages in the Rich HUD terminal (F2). All pages of all mods are under the terminal entry "Syntrix"; give your mod its own `TerminalCategory`.

```csharp
var category = _ui.TerminalCategory("My Mod");
var page = category.ControlPage("Options");
var tile = page.Category("Window", "Settings of the window").Tile();
var open = tile.CheckBox("Open the window");
open.OnChanged(on => _window.Visible = on);
var width = tile.Slider("Width", 400f, 900f);
width.OnChanged(v => { _window.Width = v; width.ValueText = ((int)v).ToString(); });
var help = category.TextPage("Help");
help.SubHeader = "What it does";
help.Body = "Text with [b]markup[/b].";
```

- Structure: category -> control page -> control category (row with header and sub-header) -> tile (column) -> controls. Text pages have a header (`Text`), `SubHeader` and `Body`.
- Controls of a tile: `Button` (`OnPressed`), `CheckBox`, `OnOffButton` (`Value`, `OnChanged(bool)`), `ColorPicker` (`Value`, `OnChanged(color)`), `DragBox` (`Value` screen position, `BoxSize`, `AlignToEdge`), `Dropdown` and `List` (entries as above, `OnSelected(key)`), `Label`, `Slider` (`Min`, `Max`, `Value`, `Percent`, `ValueText`), `TextField` (`Value`, `CharFilter`, `OnChanged(text)`). Every control has `Text` (name), `Tooltip` and `Enabled`.
- `page.Open()` or `ui.OpenTerminal(page)` opens the terminal on that page; `ui.OpenTerminal()`, `CloseTerminal()`, `ToggleTerminal()`, `IsTerminalOpen`.
- Rich HUD cannot remove terminal members or move them: `Remove()` and `Visible = false` disable them.
- `ui.BindPage(title)` adds the rebind page for the mod's key binds.

## Parents and layout

Parents: another element, `null`/`ui.Root` (scaled UI units) or `ui.PixelRoot` (screen pixels, for HUD overlays sized with `ui.ScreenSize`). Children of a window go into its body; `window.Header` and `window.Body` are the fixed parts. Children of a scroll box, chain, tree box or radial selection are its entries; for an overlay on a scroll box (e.g. "list is empty") use `scrollBox.Background` as parent.

Layout: `ParentAlign` (`UiAlign` flags, e.g. `InnerTopLeft`), `Offset` (y points up), `Size`, `DimAlign` (`UiDim`: take the parent's width, height or size), `Padding`, `ZOffset`, `Masking`. `window.OnResized` and `panel.OnResized` tell you when to lay out again. `label.WrapToParent(margin, max)` wraps at the parent's width and follows resizing. `ui.MeasureText(markup, wrapWidth, styleFrom)` gives the size of a text before you place it.

Every property is also reachable as `element.Set(UiProp.X, value)` / `Get…(UiProp.X)`, including the ones without a typed wrapper (e.g. `UiProp.HighlightPadding`, `UiProp.MemberPadding`, `UiProp.BarFocusColor`). A property an element does not have is ignored.

## HUD spaces (3D)

A HUD space draws its children in another plane; the children use the units of that plane.

- `WorldSpace(parent)`: plane at a world matrix. Call `space.SetMatrix(matrix)` (e.g. every frame in `Draw` with a block's `WorldMatrix`, moved to its front face); the plane faces along `Backward`. Use it for labels on blocks, markers at world positions and holo displays.
- `CamSpace(parent)`: plane in front of the camera, turned with `RotationAxis` and `RotationAngle`, moved with `TransformOffset`, scaled with `PlaneScale`; `IsScreenSpace`, `UseResScaling`.
- `ScaledSpace(parent)`: the parent's plane with its own `PlaneScale`.
- `IsInFront`, `IsFacingCamera` and `CursorInPlane` tell where the space is; `ui.CursorWorldPosition` is the cursor in the world.

## Custom drawing

`Line`, `Polygon`, `Ring` and `Mesh` draw billboards in the element's HUD space with `Color` and an optional `Texture`:

```csharp
var graph = _ui.Line(panel);
graph.Thickness = 2f;
graph.Color = new Color(47, 209, 197);
graph.SetPoints(new[] { new Vector2(-100, -20), new Vector2(0, 30), new Vector2(100, 0) });

var dot = _ui.Polygon(panel, 24);     // circle filling the element's size
dot.Size = new Vector2(12, 12);
var gauge = _ui.Ring(panel, 0.8f);    // ring, inner radius 80 %
var tri = _ui.Mesh(panel);            // triangles: points plus three indices each
tri.SetPoints(new[] { new Vector2(0, 20), new Vector2(-20, -10), new Vector2(20, -10) }, new[] { 0, 1, 2 });
```

Points are relative to the element's centre. `Closed` connects the last point of a line with the first; `Sides` and `InnerRadius` shape polygons and rings.

## Events

| Event | Elements | Argument |
|---|---|---|
| `OnClick`, `OnRightClick`, `OnCursorEnter`, `OnCursorExit` | panels, buttons, click areas, check boxes and all clickable controls | none |
| `OnLink` | labels | link target |
| `OnTextChanged`, `OnSubmit` | text fields, text boxes | text |
| `OnChanged` | check boxes, sliders, on/off buttons, colour pickers, scroll and slider bars, terminal controls | new value |
| `OnSelected` | drop-downs, lists, tree lists, tree boxes, terminal drop-downs and lists | key (tree box: child handle) |
| `OnToggled` | tree lists, tree boxes | none (read `IsOpen`) |
| `OnPressed` | terminal buttons | none |
| `OnResized`, `OnClosed` | windows, panels | none |

Events are queued and run outside of Rich HUD's own update, so a handler may remove or rebuild any element. One handler per element and event; setting another replaces it. The radial selection raises no events: read `HighlightIndex` (e.g. when a bind is released) and set `SelectedIndex`.

## Text markup

| Tag | Effect |
|---|---|
| `[b]…[/b]`, `[i]…[/i]`, `[u]…[/u]` | bold, italic, underline (if the font has the style) |
| `[color=#RRGGBB]…[/color]` | colour, also `#RRGGBBAA` or a name (white, black, gray, red, green, blue, yellow, cyan, orange, magenta) |
| `[size=1.3]…[/size]` | text size, 1 = normal |
| `[font=BitstreamVeraSans]…[/font]` | Rich HUD font |
| `[align=center]…[/align]` | left, center, right |
| `[link=target]…[/link]` | clickable in labels; `OnLink` gets `target`; shown in `LinkColor` |
| `[[` | a literal `[` (`SyntrixUi.Escape(text)` does this for player text) |

Closing a tag also closes tags opened after it. Unknown tags stay as text. The base format comes from the element: `TextColor`, `FontSize`, `Font`, `FontStyle`, `TextAlign`. `PlainText` sets text without markup. Markup works in labels, buttons, list entries, tree headers, on/off texts, tooltips and terminal text pages; terminal control names are plain text.

## Tooltips

`element.Tooltip = "markup"` on every element with mouse input and on terminal controls; `element.TooltipColor` sets its background (transparent = Rich HUD default).

## Windows and input

While a window with `Modal` (default) is open, Syntrix shows the cursor and keeps mouse and camera from the game; `LockView` (default) also keeps the view still in seats; `HideHud` hides the game HUD and restores it on closing. Escape closes the focused window (`CloseOnEscape`). A text field or text box takes typing after a click into it; while typing no key reaches the game and key binds do not fire. `ui.ShowCursor(true)` shows the cursor without a window.

## Key binds

`ui.Bind(name, "F11", action)` or `"Control+F1"` (up to three keys, Rich HUD control names). `ui.BindPage(title)` adds a rebind page for the mod's binds to the Rich HUD terminal; call it after the binds. Syntrix saves the player's choice per mod in its local storage. `ui.BindKeys(name)` returns the current keys for help texts.

## Service values

- `ui.ScreenSize`, `ui.ResScale`, `ui.CursorPosition`, `ui.CursorWorldPosition`
- `ui.ScreenInfo(UiScreen.X)`: `Width`, `Height`, `AspectRatio`, `Fov`, `FovScale`, `BackgroundOpacity`, `ResScale`, `InputMode`, `CursorVisible`, `CursorCaptured`
- `ui.Clipboard`: the Rich HUD clipboard as plain text, read and write

## HUD overlays and performance

HUD elements without a window (compass, markers) are made on `ui.PixelRoot` and moved in your own `Draw` every frame. `Offset`, `Size`, `Visible`, `SetMatrix` and the other number, bool, vector and colour properties do not allocate; set texts and points only when they change.

## Limits

These come from Rich HUD or the ModAPI and cannot be offered:

- All terminal pages of all mods are under the one terminal entry "Syntrix"; terminal members cannot be removed or moved, only disabled.
- Tree box entries must be text elements (labels, label buttons, text boxes, tree lists, tree boxes).
- The radial selection raises no events.
- No own subclasses of Rich HUD elements: custom drawing goes through `Line`, `Polygon`, `Ring` and `Mesh`.
- No access to single characters of a text; use links instead.

## Endpoints

`Ui.State`, `Ui.Events`, `Ui.Release`, `Ui.Create`, `Ui.Remove`, `Ui.Clear`, `Ui.SetParent`, `Ui.Part`, `Ui.Listen`, `Ui.SetBool|Int|Float|Vector|Color|Text|Vector3`, `Ui.GetBool|Int|Float|Vector|Color|Text|Vector3`, `Ui.SetMatrix`, `Ui.SetPoints`, `Ui.ItemInsert`, `Ui.ItemRemove`, `Ui.ItemText`, `Ui.ItemEnabled`, `Ui.ItemKey`, `Ui.ItemFind`, `Ui.Focus`, `Ui.Measure`, `Ui.Screen`, `Ui.ScreenInfo`, `Ui.ResScale`, `Ui.CursorPos`, `Ui.CursorWorld`, `Ui.Cursor`, `Ui.Clipboard`, `Ui.SetClipboard`, `Ui.Terminal`, `Ui.TerminalOpen`, `Ui.Bind`, `Ui.BindKeys`, `Ui.BindPage`. Kinds, properties and events are fixed numbers in `UiKind`, `UiProp` and `UiEvent`; they never change meaning.
