# API

`wu.API` lets other mods open WindowUtils' settings window, read and change its settings, and query or hide windows WindowUtils manages.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local api = wu.API

-- Toggle the settings window
api.Toggle()

-- Read and change settings
local s = api.Get()
print(s.gridEnabled)

api.Set({ gridEnabled = false, animationDuration = 0.3 })
```

## Settings Window Control

| Function | Description |
|----------|-------------|
| `api.Toggle()` | Open or close the settings window |
| `api.Show()` | Open the settings window |
| `api.Hide()` | Close the settings window |
| `api.IsVisible()` | Whether the settings window is open |

**Returns:** `api.IsVisible()` returns `boolean`

All three switches save `showGuiWindow` to disk. The window only draws while the CET overlay is open.

```lua
-- A button in your mod that opens WindowUtils' settings
local WindowUtils = GetMod("WindowUtils")
if WindowUtils then
    if ImGui.Button("Window Utils Settings") then
        WindowUtils.API.Toggle()
    end
end
```

## Settings Access

### `api.Get()`

The live settings table. Writes to it take effect straight away but aren't saved, so call `api.Save()` after.

**Returns:** `table` - live settings table

```lua
local s = api.Get()
s.tooltipsEnabled = false
api.Save()
```

It's the same table for the whole session, also after `api.Reset()` and `api.Reload()`, so you can keep it.

### `api.GetDefaults()`

The default settings, read-only. Writing to it throws an error.

**Returns:** `table` - frozen defaults table

```lua
local defaults = api.GetDefaults()
print(defaults.gridUnits)
```

### `api.Set(settingsTable)`

Sets several settings at once. Each value has to be the same type as the setting, and a few get extra checks (`gridUnits` and `animationDuration` above 0, `easeFunction` a known name, colours the right number of values). Bad values are skipped with a debug message, and keys WindowUtils doesn't have are skipped quietly. It saves to disk half a second after the last change, so a mod that calls it every frame doesn't write every frame.

Changes act the way they do from the settings window. A new `gridUnits` resizes the grid straight away.

| Parameter | Type | Description |
|-----------|------|-------------|
| settingsTable | table | Settings to change |

**Returns:** `boolean` - true if any value was valid, even if nothing changed

```lua
api.Set({
    gridEnabled = true,
    animationDuration = 0.15,
    tooltipsEnabled = false,
})
```

### `api.IsBlurAvailable()`

Whether background blur can run. Blur is waiting on XUtils 2, so this is false until that's out. `blurOnOverlayOpen`, `blurOnDragOnly` and `blurIntensity` can still be read, set and saved, they just do nothing yet. Check this before showing your own blur toggle.

**Returns:** `boolean`

```lua
if api.IsBlurAvailable() then
    api.Set({ blurOnOverlayOpen = true })
end
```

### `api.Save()`

Writes the settings to disk now.

**Returns:** `boolean` - success

### `api.Reset()`

Puts every setting back to its default, applies them and saves. Per-window ignore and lock flags aren't touched.

### `api.Reload()`

Reads `settings.json` and `windows.json` again. Values in the file replace what's in memory. A value that fails the same checks as `api.Set` is skipped with a debug message and the in-memory one stays.

## Window Registration

You don't need these. Both do nothing and are only kept so existing calls don't break. Override All Windows never opens another mod's window, so its close button works without registering.

### `api.RegisterWindow(windowName, options)`

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name |
| options | table\|nil | Ignored |

**Returns:** `boolean` - `true`, or `false` if `windowName` isn't a non-empty string or `options` isn't a table

### `api.UnregisterWindow(windowName)`

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name |

**Returns:** `boolean` - `true`, or `false` if `windowName` isn't a non-empty string

## Window Ignore

Keep windows out of [Override All Windows](guide#override-all-windows). An ignored window is never snapped, animated or touched in any way, and tutorials won't hide it either. Use this for chrome that has to stay put, like a taskbar.

### `api.IgnoreWindow(windowName, ignored?)`

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name, full title or `###id` |
| ignored | boolean\|nil | `true` to ignore, `false` to unignore. Leave it out for `true` |

**Returns:** `boolean` - `false` if `windowName` isn't a non-empty string, otherwise `true`

Ignoring a window also locks it in the window browser, and unignoring unlocks it. It's saved to `data/windows.json` and only written when something changed.

Call it before the window's first `wu.Begin`. A window `wu.Begin` has already taken on stays managed for the session. For your own windows the [`ignored` option or `-wui` tag](begin#opts-table) does the same thing.

```lua
local wu = GetMod("WindowUtils")
if wu and wu.API then
    wu.API.IgnoreWindow("##MyModTaskbar", true)
    wu.API.IgnoreWindow("##MyModPopup", true)
end

-- Unignore later
wu.API.IgnoreWindow("##MyModTaskbar", false)
```

## Window Overrides

### `api.SetCloseButton(windowName, value?)` / `api.SetProbeSkip(windowName, enabled?)`

Both do nothing and are only there so older mods that call them don't break. Override All Windows reads windows straight from ImGui and never opens them, so there's no close button or flicker to work around.

**Returns:** `boolean` - `true`, or `false` if `windowName` isn't a non-empty string. Nothing is saved.

## Drag-End Callback

Runs your function when a managed window is dropped somewhere new or resized. With grid snapping on, it runs once the snap target is worked out and before the snap animation starts, so you get where the window ends up.

Any number of mods can listen. Each call is wrapped in `pcall`, so one broken listener can't take down the others or WindowUtils.

### `api.OnDragEnd(fn)`

| Parameter | Type | Description |
|-----------|------|-------------|
| fn | function | Called with the drag's details |

**Returns:** `boolean` - `true`, or `false` if `fn` isn't a function

### Callback Signature

```lua
function(windowName, preDrag, postDrag)
```

| Argument | Type | Description |
|----------|------|-------------|
| windowName | string | The window's name, `###id` for a `Title###id` window |
| preDrag | table | Where it was when the drag started: `{ x, y, w, h, collapsed }` |
| postDrag | table | Where it ends up: `{ x, y, w, h, collapsed }` |

**Geometry fields:**
- `x`, `y` - position in pixels
- `w`, `h` - the size the window has when open. A collapsed window reports its open size too, never its title bar. With grid snapping on, `postDrag`'s size is the snapped size it opens to
- `collapsed` - `true` when the window was dragged while collapsed

If you save these rects to put a window back later, keep `collapsed` with them, or a window that was dragged collapsed comes back open.

Things to know:
- With grid snapping off you get the raw release position.
- It doesn't fire when the window is grabbed and let go in the same spot.
- Registering the same function twice makes it run twice. There's no way to unregister.

### Example

```lua
local wu = GetMod("WindowUtils")

wu.API.OnDragEnd(function(windowName, preDrag, postDrag)
    print(windowName .. " moved from " .. preDrag.x .. "," .. preDrag.y
        .. " to " .. postDrag.x .. "," .. postDrag.y)
    print("Size: " .. postDrag.w .. "x" .. postDrag.h)
end)
```

## Intermod: Window State

Query and hide windows WindowUtils manages: ones drawn with `wu.Begin` or run through `wu.Update()`. For any other mod's windows, use [`wu.Windows`](windows). All of these take the full title or `###id`.

### `api.IsManaged(windowName)`

Whether WindowUtils has taken the window on this session, through `wu.Begin` or `wu.Update()`.

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name |

**Returns:** `boolean`

### `api.IsWindowAnimating(windowName)`

Whether WindowUtils is snapping or animating the window right now, so you can tell that apart from the player dragging it.

**Returns:** `boolean`

### `api.GetState(windowName)`

Where WindowUtils last saw the window. That's the window's own last `wu.Begin` or `Update`, so if your mod draws first you get last frame's spot. It never opens or touches the window, so calling it every frame is fine.

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name |

**Returns:** `table|nil` - `{ x, y, w, h, collapsed }`, or nil if the window isn't managed or hasn't been drawn yet

| Field | Type | Description |
|-------|------|-------------|
| x | number | X position |
| y | number | Y position |
| w | number | Open width, also while collapsed |
| h | number | Open height, also while collapsed |
| collapsed | boolean | Whether it's collapsed |

```lua
local state = api.GetState("My Window")
if state then
    print(state.x, state.y, state.w, state.h, state.collapsed)
end
```

### `api.HideWindow(windowName)`

Parks a managed window at 10000, 10000 and collapses it on its next frame. It goes through the same hide list as [`wu.Windows.Hide`](windows#windowshidename-owner-rect), with `"API"` as the owner, so it stays hidden while another mod still hides it.

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name |

**Returns:** `table|nil` - where it was, from `GetState`, or nil if it isn't managed or hasn't been drawn yet

```lua
local posData = api.HideWindow("My Window")
-- Later:
api.RestoreWindow("My Window", posData)
```

### `api.RestoreWindow(windowName, posData)`

Drops the `"API"` hide and puts the window back at `posData`. With `posData` nil it goes back where it was hidden from. If neither is usable it's centred.

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name |
| posData | table\|nil | What `HideWindow` returned, or nil |

**Returns:** `boolean` - `false` if the window isn't managed, otherwise `true`

Things to know:
- A position at 9000 or more on either axis counts as hidden, so it goes back where it was hidden from, or gets centred if nobody knows where that was.
- Centring uses `posData`'s size, else the window's own, else 400x300, cut down to fit the screen.
- The window gets focus once it's back. If another owner still hides it, nothing moves, and it still returns `true`.
- On a window nobody hid, `RestoreWindow(name)` centres it.

## Search and Modal

The search and modal modules, also reachable from here.

| Field | Description |
|-------|-------------|
| `api.Search` | Search module (see [search](search)) |
| `api.Modal` | Modal module (see [modal](modal)) |

```lua
local search = api.Search
local modal = api.Modal
```

## Console Helpers

### `api.Info()`

Prints every setting and its value to the CET console, sorted by name. A setting that's not at its default shows the default next to it. It also prints a one-line `Get` and `Set` example.

```lua
-- In the CET console:
GetMod("WindowUtils").API.Info()
```
