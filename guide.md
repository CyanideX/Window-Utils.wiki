# WindowUtils - Developer Documentation

How to use WindowUtils in your own CET mod: grid snapping, animations, collapse-safe sizing, styled controls and tooltips.




## Quick Start

```lua
local wu = GetMod("WindowUtils") or ImGui
```

### Recommended: wu.Begin / wu.End

Swap them in for `ImGui.Begin`/`ImGui.End`. Registration, grid snap and collapsed-state tracking all happen inside:

```lua
if wu.Begin("My Window") then
    -- Your UI code
end
wu.End()
```

No `Update()` call, no `RegisterWindow()`. With the `or ImGui` fallback it still works when WindowUtils isn't installed.

### Manual: Update()

If you'd rather keep `ImGui.Begin`/`ImGui.End`, call `wu.Update(name)` yourself. Grab WindowUtils without the fallback for this, since plain ImGui has no `Update`:

```lua
local wu = GetMod("WindowUtils")
```

`Update()` has to run between `ImGui.Begin()` and `ImGui.End()` so it can read the window. It has to run every frame, collapsed or not, or collapsed windows won't snap.

**Call `Update()` after your content, right before `ImGui.End()`.** Shift+drag axis locking makes `Update()` call `SetWindowPos`. Run it before your content and ImGui's layout cursor (set during `Begin`) still points at the old spot, so the content draws there while the frame draws at the new one. After your content, the move just lands on the next frame's `Begin`.

### Option A: Early Return (recommended)

Keeps the usual `if ImGui.Begin() then` shape. Add a collapsed guard at the top and leave your content flat:

```lua
if not ImGui.Begin("My Window") then
    -- Collapsed, still update so it snaps
    if wu then wu.Update("My Window") end
    ImGui.End()
    return
end

-- Your UI code here (no extra nesting)...

if wu then wu.Update("My Window") end
ImGui.End()
```

`Update()` shows up twice, but retrofitting an existing mod is 4 lines at the top.

### Option B: Single Call

One `Update()` call, one more indent level for your content:

```lua
ImGui.Begin("My Window")

if not ImGui.IsWindowCollapsed() then
    -- Your UI code here...
end

if wu then wu.Update("My Window") end
ImGui.End()
```

### AlwaysAutoResize Windows

With `ImGuiWindowFlags.AlwaysAutoResize`, use Option A. With Option B, collapsed frames still run `Begin`/`End` with nothing between them. `AlwaysAutoResize` sees an empty window and shrinks to the minimum, so the window opens back up at that size instead of fitting its content.

`AlwaysAutoResize` also overrides `ImGui.SetWindowSize()`, so WindowUtils can only snap the window's **position**, not its **size**. For grid-aligned sizes, drop the flag and let WindowUtils size the window.




## Grid Snapping

### Update Options

Override settings for one call:

```lua
wu.Update("My Window", {
    gridEnabled = true,                -- grid on/off
    animationEnabled = true,           -- animation on/off
    animationDuration = 0.3,           -- animation length (seconds)
    treatAllDragsAsWindowDrag = false  -- count any drag inside the window as moving it
})
```

### Manual Grid Functions

```lua
-- Nearest grid point
local snapped = wu.SnapToGrid(posX, "My Window")

-- Align constraint values so SnapToGrid lands inside the valid range
local alignedMin = wu.GridAlignMin(value, "My Window")  -- lowest value that snaps up to a grid point
local alignedMax = wu.GridAlignMax(value, "My Window")  -- highest value that snaps down to a grid point
```




## Size Constraints

```lua
-- Pixels
wu.SetConstraints(200, 100, 800, 600, "My Window")

-- Percent of the display
wu.SetConstraintsPct(10, 10, 50, 50, "My Window")
```

Call these before `ImGui.Begin()`. When the window snaps to the grid, the limits are aligned so a snapped size still fits inside them. While a constraint animation runs they're exact, or the size would step a cell at a time.

`SetConstraintsPct` measures minimum width against a 16:9 version of the display width, so minimums don't balloon on ultrawides. Max width uses the real width. See [core](core#setconstraintspctminwpct-minhpct-maxwpct-maxhpct-windowname) for the exact conversion.

### Constraint Animations

Animate between two constraint values, like a panel opening:

```lua
-- Start moving toward a target
wu.AnimateConstraint("My Window", "maxWidth", 800, {
    duration = 0.3,      -- default 0.3
    easing = "easeOut",  -- default "easeOut"
    initialValue = 400
})

-- Every frame, get the current value
local currentMax = wu.UpdateConstraint("maxWidth", 400, 800, isExpanded)

if wu.IsConstraintAnimating("maxWidth") then ... end
if wu.IsAnyConstraintAnimating() then ... end
```

The property name is global, not per window, so give it something your mod owns (`"MyMod_maxWidth"`) if more than one window animates.




## Collapsed Window Sizing

ImGui only reports a collapsed window's title bar. WindowUtils remembers each window's open size and puts it back when the window opens again.

```lua
-- The remembered open size, even while collapsed
local w, h = wu.GetExpandedSize("My Window")

-- Collapsed windows snap to the grid too (on by default). Turn it off for one window:
wu.SetWindowConfig("My Window", { snapCollapsed = false })
```

With `snapCollapsed` on (the default), a collapsed window snaps by its open size, not its narrow title bar, so it lands in the right spot for when it opens. The remembered size gets snapped too, and the window opens at that snapped size.

The remembered size is never the title bar. For a window that's been collapsed since the game started, WindowUtilsNative supplies the open size, straight from ImGui or from CET's `layout.ini` when the live reader is off. Without the plugin, WindowUtils leaves that first open alone. If something else resizes a window while it's collapsed, it gets its remembered size back when it opens.

`Update()` (or `wu.Begin`/`wu.End`) does all of this. There's nothing extra to call.




## Animations

### Easing Functions

`linear`, `easeIn`, `easeOut`, `easeInOut`, `bounce`

```lua
-- Run a 0-1 value through the window's easing function
local eased = wu.ApplyEasing(t, "My Window")

-- Linear interpolation
local value = wu.Lerp(startVal, endVal, t)
```

### Animation State

```lua
if wu.IsAnimating("My Window") then
    -- Mid-snap
end

wu.CompleteAnimation("My Window")   -- jump to the end
wu.ResetWindow("My Window")         -- forget everything about the window
wu.InvalidateGridCache()            -- drop cached grid sizes (e.g. after changing gridUnits)
wu.InvalidateGridCache("My Window") -- just this window
```




## UI Controls

Styled ImGui controls with tooltips, right-click reset and a 12-column grid layout. Most take an `opts` table for the optional bits.

```lua
local c = wu.Controls
```

### Layout

```lua
local width = c.ColWidth(6)              -- half width (6 of 12 columns)
local width = c.ColWidth(4, 8, true)     -- 4 cols, 8px gap, after an icon
local width = c.RemainingWidth()         -- whatever's left
```

### Sliders

```lua
local val, changed = c.SliderFloat(IconGlyphs.Reload, "brightness", value, 0.1, 10.0, {
    format = "%.1f", cols = 8, default = 1.0, tooltip = "Brightness"
})

local val, changed = c.SliderInt(IconGlyphs.Grid, "gridSize", value, 1, 10, {
    default = 2, tooltip = "Grid size"
})
```

### Checkboxes

```lua
local val, changed = c.Checkbox("Show Grid", settings.gridEnabled, {
    icon = IconGlyphs.Grid, default = true, tooltip = "Toggle grid overlay"
})
```

### Combo/Dropdown

The index is zero-based.

```lua
local idx, changed = c.Combo(IconGlyphs.ChevronDown, "easing", currentIndex,
    {"Linear", "Ease Out", "Ease In"}, { default = 1, tooltip = "Easing function" })
```

### Buttons

```lua
local clicked = c.Button("Save", "active", width, height)
local clicked = c.ToggleButton("Feature", isEnabled)
local clicked = c.FullWidthButton("Reset All", "danger")
c.DisabledButton("Unavailable")
-- Styles: "active", "inactive", "success", "danger", "warning", "update", "disabled", "transparent"
```

### Color Picker

```lua
local color, changed = c.ColorEdit4(IconGlyphs.Palette, "gridColor",
    {0.25, 0.95, 0.98, 0.8}, { default = {0.25, 0.95, 0.98, 0.8}, tooltip = "Grid color" })
```

### Input Fields

```lua
local text, changed = c.InputText(icon, "id", currentText, { cols = 8, tooltip = "Name" })
local val, changed  = c.InputFloat(icon, "id", currentValue, { step = 0.1, format = "%.2f" })
local val, changed  = c.InputInt(icon, "id", currentValue, { step = 1, cols = 6 })
```

### Text and Layout

```lua
c.TextMuted("Greyed out info")
c.TextSuccess("Connected!")
c.TextDanger("Error occurred")
c.TextWarning("Experimental feature")

c.Separator(4, 4)                -- spacing before/after
c.SectionHeader("Section", 8, 4) -- labelled separator
```

There's more: drag controls, hold-to-confirm buttons, swatch grids, bound controls. See [`controls`](controls/controls) for all of it.




## Tooltips

Each helper checks `IsItemHovered()` itself, so call it right after the widget.

```lua
local tips = wu.Tooltips
```

### Basic

```lua
ImGui.Button("Click Me")
tips.Show("Description")              -- wraps at the tooltip max width
tips.Show("Description", 25)          -- wrap at 25% of the screen width instead
tips.Show("Description", nil, false)  -- third arg false hides it, handy for a settings toggle
tips.ShowWrapped("Long text...", 300) -- wrap at 300px
```

### Styled

```lua
tips.ShowTitled("Feature Name", "Detailed explanation below")
tips.ShowWithHint("Volume: 50%", "Right-click to reset")
tips.ShowKeybind("Toggle Grid", "Ctrl+G")
tips.ShowHelp("This feature does...")  -- blue [?] in front
```

### Colored

```lua
tips.ShowSuccess("Connected!")
tips.ShowDanger("Will delete data")
tips.ShowWarning("Experimental")
tips.ShowMuted("Less important info")
tips.ShowColored("Custom", 0.5, 0.7, 1.0, 1.0)  -- RGBA
```

### Multi-line

```lua
tips.ShowLines({"Line 1", "Line 2", "Line 3"})
tips.ShowBullets("Options:", {"First", "Second", "Third"})
```




## Styles

Low-level Push/Pop helpers for your own ImGui styling.

```lua
local styles = wu.Styles
```

### Color Presets

```lua
styles.colors.green       -- {0.0, 1.0, 0.7, 1.0}
styles.colors.blue        -- {0.14, 0.27, 0.43, 1.0}
styles.colors.red         -- {1.0, 0.3, 0.3, 1.0}
styles.colors.yellow      -- {1.0, 0.8, 0.0, 0.8}
styles.colors.orange      -- {1.0, 0.6, 0.0, 1.0}
styles.colors.grey        -- {0.3, 0.3, 0.3, 1.0}
styles.colors.transparent -- {0.0, 0.0, 0.0, 0.0}
```

Each color has `Hover` and `Active` versions too (`greenHover`, `greenActive`).

### Button Styles

```lua
-- By name (preferred)
styles.PushButton("active")   -- green with black text
ImGui.Button("Go")
styles.PopButton("active")

-- Names: "active", "inactive", "success", "danger", "warning", "update",
--   "disabled", "statusbar", "label", "labelOutlined", "transparent", "frameless"
```

Each name has its own Push/Pop pair too (`PushButtonDanger()` / `PopButtonDanger()`). See [`styles`](styles) for outlined styles, text styles, drag colors and scrollbars.




## Settings API

Read and change WindowUtils' settings from another mod:

```lua
local api = wu.API
```

### Reading Settings

```lua
local s = api.Get()            -- the live master settings table
print(s.gridEnabled)

local defaults = api.GetDefaults()  -- read-only defaults
print(defaults.gridUnits)
```

`api.Get()` hands you the live table. Writes take effect right away, but call `api.Save()` to keep them. It stays the same table for the whole session.

`api.GetDefaults()` is frozen, so writing to it throws an error. Use it to compare against defaults or to reset a value.

### Changing Settings

```lua
-- Checks each value, applies the good ones, saves
api.Set({
    gridEnabled = true,
    animationDuration = 0.15,
    tooltipsEnabled = false
})
```

`api.Set(table)` checks each value's type (and range for a few keys like `gridUnits`), applies the good ones and handles side effects like clearing the grid cache when `gridUnits` changes. It saves half a second after the last change, so calling it every frame doesn't hammer the disk. Returns `true` if any key was valid. Unknown keys are skipped quietly, bad values with a message when Debug Output is on.

For direct writes to the table, save yourself:

```lua
local s = api.Get()
s.gridVisualizationEnabled = false
api.Save()
```

### Reset and Reload

```lua
api.Reset()                    -- every setting back to default, saved
api.Reload()                   -- read settings.json and windows.json again
```

Both clear the grid cache so the overlay updates straight away. Values read from disk are checked too: a bad one is logged and keeps its current value.

### Settings Window

```lua
api.Toggle()                   -- open or close the settings window
api.Show()
api.Hide()

if api.IsVisible() then
    -- settings window is open
end
```

### Window Registration

`api.RegisterWindow` and `api.UnregisterWindow` do nothing. They're only there so old calls don't break: a window's close button works under Override All Windows without registering anything. See [api](api#window-registration).

### Console Helper

```lua
api.Info()
```

Prints every settings key and its value to the CET console, sorted, with the default next to any key you've changed. A couple of `api.Get()` and `api.Set()` examples go on top.




## Intermod Window State

Any mod can read, hide and restore a window WindowUtils manages (drawn with `wu.Begin` or driven by `wu.Update`), not just its own:

```lua
local api = wu.API

if api.IsManaged("Some Other Mod's Window") then
    local state = api.GetState("Some Other Mod's Window")  -- {x, y, w, h, collapsed}
    local posData = api.HideWindow("Some Other Mod's Window")
    -- later
    api.RestoreWindow("Some Other Mod's Window", posData)
end
```

`GetState` is where WindowUtils last saw the window, with its open size even while collapsed. It's nil until the window has drawn once. `RestoreWindow(name, nil)` puts the window back where it was hidden from, or centres it.

For windows WindowUtils doesn't manage, use [`wu.Windows`](windows). See [api](api#intermod-window-state) for the full reference.




## Override All Windows

Grid snapping for every CET window, not just the ones drawn with `wu.Begin`. Drag any mod's window, let go, and it snaps (and animates, if that's on). Shift-drag axis locking and collapsed-window snapping work on them too.

To turn it on in the WindowUtils settings window:

1. Under Global, turn on **Enable Master Override**.
2. Under General, turn on **Show Experimental Settings**. The first time, a note pops up: hold **I Understand** to confirm.
3. Under Experimental, turn on **Override All Windows**.

It needs WindowUtilsNative, which comes with WindowUtils and needs RED4ext (see [native](native)). Without it the Experimental panel says "Window Plugin Not Installed" and the option isn't there.

### With the live reader

The plugin reads every window straight from ImGui: where it is, its size, whether its mod drew it this frame, and whether you're dragging it. WindowUtils never opens another mod's window. It just moves it by name when you let go. So title bars, menu bars and close buttons stay exactly as the window's mod made them, nothing flickers, and a window its mod closes is let go within a frame or two.

On an idle frame Override All makes one call into the plugin and stops there. Only windows that moved or changed get looked at.

### When the reader is off

After a CET update whose ImGui the plugin doesn't recognise, the reader switches itself off rather than guess, and the Experimental panel says "Live Window Reader Off". Override All then gets positions from CET's `layout.ini`, a few seconds behind, and has to open windows itself to check them. ImGui takes a window's look (its flags, close button and background) from whichever code opens it first each frame, and CET runs mods in a fixed order. So WindowUtils only manages windows whose mod draws before WindowUtils, and leaves the rest alone. Those just don't snap.

### Keeping a window out

- In the **Window Browser** (it shows up next to Override All Windows once that's on), ignore it.
- From code, `wu.API.IgnoreWindow("My Window")`, `wu.Begin(name, { ignored = true })`, or `-wui` anywhere in the window's name. See [api](api#window-ignore) and [begin](begin#window-tags).

Override All also leaves alone windows hidden or locked through [`wu.Windows`](windows), and anything parked at 9000 or more on either axis, since another mod hid it there.

The [Performance window](profiler#system) shows how many windows Override All manages.




## CET Settings

Under Global, the CET section changes a few things about CET itself. All of it needs WindowUtilsNative's live reader, and greys out without it.

- **Docking**: leave CET's docking on, only dock while Shift is held, or turn it off. Off also splits up windows that are already docked.
- **Top Bar**: show CET's bar, hide it until the mouse is at the top edge, or hide it for good. CET 1.39 and newer only.
- **Themed Top Bar**: swaps CET's bar for a WindowUtils one with the same buttons. It follows the Top Bar setting, and with grid snapping on it's sized to whole grid cells.
- **Escape Closes CET**: Escape closes the overlay, unless it's busy cancelling a text field, a popup or a key bind. It presses the overlay key, so mods that use Escape in their own windows will see CET close as well.

From code, set them with `wu.API.Set` or use [`wu.CET`](cet).




## Per-Window Configuration

```lua
wu.SetWindowConfig("Debug Window", {
    gridEnabled = false,
    animationDuration = 0.1
})

-- Drop the overrides
wu.ClearWindowConfig("Debug Window")

-- The value the window actually uses
local gridOn = wu.GetConfig("Debug Window", "gridEnabled")
```

**Priority chain:** Master Override (when it's on) > per-window config > defaults. With Master Override on, the player's settings win for every key, so your per-window config only applies while it's off.

### Global Defaults

Change the defaults for every window without its own config:

```lua
wu.SetDefaults({
    gridUnits = 3,
    animationDuration = 0.15
})
```

Only existing keys change. Unknown ones are ignored.




## Settings Reference

Every key `api.Get()` and `api.Set()` work with.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | boolean | false | Master Override: the player's settings beat every mod's |
| `gridUnits` | number | 2 | Grid size, in 20px units |
| `gridEnabled` | boolean | true | Grid snapping on |
| `snapCollapsed` | boolean | true | Snap collapsed windows when dragged |
| `gridVisualizationEnabled` | boolean | true | Show the grid overlay |
| `gridLineThickness` | number | 3.0 | Grid line thickness in pixels |
| `gridLineColor` | table | {0.25, 0.95, 0.98, 0.8} | Grid line RGBA color |
| `gridShowOnDragOnly` | boolean | true | Only show the grid while dragging |
| `animationEnabled` | boolean | true | Animate the snap |
| `animationDuration` | number | 0.2 | Animation length in seconds |
| `easeFunction` | string | "easeOut" | Easing function name |
| `tooltipsEnabled` | boolean | true | Tooltips in WindowUtils' settings window |
| `tooltipMaxWidthPct` | number | 15 | Tooltip max width, percent of the display width |
| `debugOutput` | boolean | false | Print debug messages to the console |
| `overrideAllWindows` | boolean | false | Grid snap every CET window, see [Override All Windows](#override-all-windows) |
| `docking` | number | 0 | CET's docking: 0 on, 1 only while Shift is held, 2 off, see [CET Settings](#cet-settings) |
| `menuBar` | number | 0 | CET's top bar: 0 shown, 1 auto-hide, 2 hidden |
| `themedTopBar` | boolean | false | Use WindowUtils' bar in place of CET's |
| `escapeClosesCet` | boolean | false | Escape closes the overlay |
| `showGuiWindow` | boolean | true | Show the WindowUtils settings window |
| `windowBrowserOpen` | boolean | false | Window Browser is open |
| `iconBrowserOpen` | boolean | false | Icon Browser is open |
| `profilerOpen` | boolean | false | [Performance window](profiler) is open |
| `gridFeatherEnabled` | boolean | true | Only show the grid around the active window |
| `gridFeatherRadius` | number | 400 | Feather radius in pixels |
| `gridFeatherPadding` | number | 0 | Full-strength area around the window, in pixels |
| `gridFeatherCurve` | number | 5.0 | Feather curve exponent |
| `gridGuidesEnabled` | boolean | false | Highlight alignment lines at window edges |
| `gridGuidesDimming` | number | 0.2 | Grid opacity while guides show (0-1) |
| `gridDimBackground` | boolean | true | Dim the screen behind the grid |
| `gridDimBackgroundOnDragOnly` | boolean | true | Only dim while dragging |
| `gridDimBackgroundOpacity` | number | 0.2 | Background dim opacity (0-1) |
| `blurOnOverlayOpen` | boolean | false | Blur the game while the overlay is open |
| `blurOnDragOnly` | boolean | true | Only blur while dragging |
| `blurIntensity` | number | 0.0028 | Blur strength (the slider goes 0.001-0.02) |
| `fadeInDuration` | number | 0.25 | Dim and blur fade-in, in seconds |
| `fadeOutDuration` | number | 0.05 | Dim and blur fade-out, in seconds |
| `quickExit` | boolean | true | Fade out in 0.05 s when the overlay closes, whatever `fadeOutDuration` says |
| `autoAdjustOnResize` | boolean | false | Re-snap every window when you change Grid Scale in the settings window |
| `tutorialHideWindows` | boolean | false | Hide other windows during tutorials (needs WindowUtilsNative) |
| `tutorialFocusElements` | boolean | false | Draw the tutorial dim over every window, not behind them |
| `tutorialMaxWidthPct` | number | 15 | Tutorial popup max width, percent of the display width |
| `showExperimental` | boolean | false | Experimental panel is open |
| `experimentalDisclaimerShown` | boolean | false | The experimental note has been confirmed |

The three blur keys are saved and settable, but do nothing until `api.IsBlurAvailable()` returns `true`. The player's choice is kept for when it does.

The other `tutorial*` keys set how tutorials look. See [tutorial](tutorial).




## Right-Click Reset

`Checkbox`, `SliderFloat`, `SliderInt`, `Combo` and `ColorEdit4` reset to a default on right-click. Pass the default in opts:

```lua
local value, changed = c.SliderFloat(icon, "id", currentValue, 0, 100, {
    default = 50,  -- right-click resets to 50
    tooltip = "Volume"
})
```

On a right-click, `changed` is `true` and `value` is the default.




## Module Reference

Each module has its own page here with the full API and examples.

| Module | Description |
|--------|-------------|
| [begin](begin) | Drop-in `wu.Begin`/`wu.End` with registration, grid snap and collapse tracking |
| [controls](controls/controls) | Grid layout, styled buttons, sliders, inputs, hold-to-confirm buttons, bound controls |
| [dragdrop](dragdrop) | Drag-and-drop reordering for ImGui lists, with a drop indicator |
| [expand](expand) | Window resizing for toggle panels: size modes, drag-to-resize, anchoring |
| [lists](lists) | Scrollable lists with per-item callbacks, active index, clipper and drag reorder |
| [modal](modal) | Centered popups with percent sizing, button setups and hold-to-confirm |
| [native](native) | WindowUtilsNative's microsecond clock, game frame times and memory |
| [notifications](notifications) | Toasts with level colors, auto-dismiss and fade-out |
| [popout](popout) | Panels that dock inline or float in their own window |
| [profiler](profiler) | What each window and scope costs per frame, and the Performance window |
| [search](search) | Search that dims controls that don't match |
| [splitter](splitter/splitter) | Draggable dividers for two-panel, multi-panel and collapsible layouts |
| [styles](styles) | Push/pop style helpers |
| [tabs](tabs) | Styled tab bars with badges, disabled tabs and picking a tab from code |
| [tooltips](tooltips) | Hover tooltips with styles, keybind hints and multi-line text |
| [utils](utils) | Small helpers the other modules share |
| [windows](windows) | Every CET window WindowUtils can see, and shared hide, lock and place |
| [cet](cet) | Open and close CET's own windows, and its top bar |




## FAQ

### Why does my content float away from the window frame during Shift+drag?

`Update()` runs **before** your content. Shift+drag axis locking makes `Update()` call `ImGui.SetWindowPos()`. ImGui's layout cursor (`DC.CursorStartPos`) was set during `Begin()` and still points at the old position, so your content draws there while the frame draws at the new one.

**Fix:** Move `Update()` after all your content, right before `ImGui.End()`. See the [Quick Start](#quick-start) examples.

### Why does my AlwaysAutoResize window open at minimum size after a collapse?

You're probably using Option B (the `IsWindowCollapsed()` guard). While collapsed, `Begin()`/`End()` run with nothing between them, so `AlwaysAutoResize` shrinks its size target to the minimum, and the window opens back up there.

**Fix:** Use Option A (early return). The `return` on the collapsed path means `AlwaysAutoResize` never sees an empty frame. See [AlwaysAutoResize Windows](#alwaysautoresize-windows).

### Why doesn't WindowUtils snap my window's size?

It probably uses `ImGuiWindowFlags.AlwaysAutoResize`, which overrides every `SetWindowSize()` call each frame, WindowUtils' included. Only the position snaps.

**Fix:** Drop `AlwaysAutoResize` and give the window a starting size with `ImGui.SetNextWindowSize()`. WindowUtils then snaps both position and size.

### Why does Update() need to run every frame, even when collapsed?

A collapsed window can still be dragged, and WindowUtils needs to see that to snap it. Skip `Update()` while collapsed and dragging won't snap, and the remembered open size won't be there when the window opens.
