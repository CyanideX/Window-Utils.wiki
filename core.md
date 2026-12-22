# Core

Window state, grid snapping, snap animations and size constraints.

## Quick Start

The easy way is `wu.Begin`/`wu.End`. Grid snapping, animations and collapse tracking come with them:

```lua
local wu = GetMod("WindowUtils") or ImGui

wu.SetConstraints(200, 150, 600, 800, "MyWindow")
ImGui.SetNextWindowPos(100, 100, ImGuiCond.FirstUseEver)
if wu.Begin("MyWindow") then
    ImGui.Text("Hello from a managed window!")
end
wu.End()
```

If you need manual control (per-call `Update()` options, or retrofitting an existing mod), see the [Developer Guide](guide#quick-start). The rules: call `Update()` after your content and before `End()`, and call it every frame, collapsed or not.

```lua
wu.SetConstraints(200, 150, 600, 800, "MyWindow")
ImGui.SetNextWindowPos(100, 100, ImGuiCond.FirstUseEver)
if ImGui.Begin("MyWindow") then
    ImGui.Text("Content here")
end
wu.Update("MyWindow")
ImGui.End()
```

`Update`, the state queries and the per-window config functions treat `"Title###id"` and `"###id"` as the same window. See [Window Names and Stable IDs](begin#window-names-and-stable-ids).

## Window Management

### `Update(windowName, opts?)`

Runs one frame of the window's drag detection, grid snapping, animation and open-size tracking.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| windowName | string | - | Window name, the same one passed to `ImGui.Begin()` |
| opts.gridEnabled | boolean | config | Grid snapping on or off for this call |
| opts.animationEnabled | boolean | config | Snap animation on or off for this call |
| opts.animationDuration | number | config | Animation length in seconds for this call |
| opts.treatAllDragsAsWindowDrag | boolean | false | Count every drag as a window drag (for settings windows with live preview) |

`opts.animationDuration` falls back to config when it's `false` or `nil`. The easing function and `snapCollapsed` always come from config.

**Returns:** nothing. Don't branch on the result.

Call it inside `Begin()`/`End()`, outside any child windows.

### `SnapToGrid(position, windowName?)`

Snaps a value to the nearest grid line.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| position | number | - | Value to snap |
| windowName | string\|nil | nil | Window whose grid size to use. nil uses the global one |

**Returns:** `number` - snapped value

### `GridAlignMin(value, windowName?)`

Lines up a minimum size so `SnapToGrid` always rounds into the allowed range. For building constraints by hand.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| value | number | - | Raw minimum in pixels |
| windowName | string\|nil | nil | Window whose grid size to use |

**Returns:** `number` - aligned minimum

A value of 0 or less comes back negative, and `ImGui.SetNextWindowSizeConstraints` reads a negative as "keep the current size". If you build constraints yourself, pass 0 straight through instead of aligning it, or use `SetConstraints`, which deals with this and the other edge cases.

### `GridAlignMax(value, windowName?)`

Lines up a maximum size so `SnapToGrid` always rounds into the allowed range.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| value | number | - | Raw maximum in pixels |
| windowName | string\|nil | nil | Window whose grid size to use |

**Returns:** `number` - aligned maximum

## Constraints

### `SetConstraints(minW, minH, maxW, maxH, windowName?)`

Sets the window's size limits for the next `Begin`, lined up with the grid so snapping never fights them. Call it before `ImGui.Begin()`.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| minW | number\|nil | 0 | Minimum width in pixels. 0 or nil means no minimum |
| minH | number\|nil | 0 | Minimum height in pixels. 0 or nil means no minimum |
| maxW | number\|nil | none | Maximum width in pixels. nil means no maximum |
| maxH | number\|nil | none | Maximum height in pixels. nil means no maximum |
| windowName | string\|nil | nil | Window whose grid settings to use |

How the values are handled:

- **With grid snapping on**, each range is widened by just under half a grid cell either way, so a size that snaps to the nearest cell still lands between your minimum and maximum.
- **With grid snapping off** (for that window, or globally), the limits are used exactly as given.
- **A minimum and maximum that are equal** pin that size. If the pinned size falls between grid cells, it's kept exact rather than widened, so the window doesn't flicker between two sizes.
- **A minimum above the maximum** is lowered to the maximum.
- **A negative value** keeps ImGui's meaning, "keep this axis at its current size". 0 never turns into one.
- **During a constraint animation** the limits are used exactly as given, so the size moves smoothly. That needs `windowName`.

```lua
wu.SetConstraints(200, 150, 600, 800, "MyWindow")
if ImGui.Begin("MyWindow") then
    ImGui.Text("Content here")
end
wu.Update("MyWindow")
ImGui.End()
```

With a window name, the first call of the session also puts back the size WindowUtils cached for the window. ImGui's `.ini` saves whatever size the window had last, expand panels open and all, so a window with no auto-restoring expand panels would otherwise come back too big.

### `SetConstraintsPct(minWPct, minHPct, maxWPct, maxHPct, windowName?)`

Same as `SetConstraints`, in percent of the screen.

Heights are a percentage of the screen height. Maximum width is a percentage of the screen width. Minimum width is a percentage of the width a 16:9 screen of that height would have, so minimums stay sane on ultrawides. A minimum width that works out bigger than the maximum is cut down to the maximum.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| minWPct | number | - | Minimum width, 0-100 |
| minHPct | number | - | Minimum height, 0-100 |
| maxWPct | number | - | Maximum width, 0-100 |
| maxHPct | number | - | Maximum height, 0-100 |
| windowName | string\|nil | nil | Window whose grid settings to use |

```lua
-- Between 10% and 40% of the screen width, 10% and 80% of its height
wu.SetConstraintsPct(10, 10, 40, 80, "MyWindow")
```

## State Queries

### `IsAnimating(windowName)`

Whether the window is playing a snap animation.

**Returns:** `boolean`

### `GetExpandedSize(windowName)`

The window's last known open size. For a window that's been collapsed since the game started, it's the size the window opens to, read from ImGui through WindowUtilsNative or from `layout.ini` without it.

**Returns:** `number|nil, number|nil` - width, height, or nil if WindowUtils has never tracked the window

### `CompleteAnimation(windowName)`

Finishes the window's snap animation right away, jumping to where it was heading. Does nothing if it isn't animating. Works from inside any window.

### `ResetWindow(windowName)`

Forgets everything WindowUtils tracks for the window, its constraint animations included.

### `InvalidateGridCache(windowName?)`

Clears cached grid sizes. `SetWindowConfig` and `ClearWindowConfig` do this for you, and so does `API.Set` when `gridUnits` changes. Pass nil to clear the lot, say after changing the global grid settings yourself.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| windowName | string\|nil | nil | One window, or nil for all |

## Constraint Animations

Smooth changes to a window's size limits. The expand system uses these, and you can drive your own.

Property keys are shared by every mod, so give yours a name nobody else will pick, like `"mymod_maxW"`.

### `AnimateConstraint(windowName, property, target, opts?)`

Starts animating a property towards `target`. It finishes any snap animation on the window first, so the two don't fight.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| windowName | string | - | Window the animation belongs to |
| property | string | - | Your key for the value, like `"mymod_maxW"` |
| target | number | - | Value to animate to |
| opts.duration | number | 0.3 | Length in seconds |
| opts.easing | string | "easeOut" | Easing function name |
| opts.initialValue | number\|nil | nil | Starting value. When nil it starts from the current value, or from the target if the property has never animated, so the first call snaps instead of animating |

While a window has a constraint animation running, grid snapping and snap animations are off for it, or it'd jitter. When it finishes, the window gets one grid snap to line it back up.

```lua
-- Animate max width from where it is to 500px over 0.4s
wu.AnimateConstraint("MyWindow", "mymod_maxW", 500, { duration = 0.4, easing = "easeInOut" })
```

### `UpdateConstraint(property, normal, expanded, isExpanded)`

Call it every frame to get the animated value.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| property | string | - | Your key for the value |
| normal | number | - | Value when not expanded |
| expanded | number | - | Value when expanded |
| isExpanded | boolean | - | Picks the starting value the first time, before anything has animated |

**Returns:** `number` - the value for this frame

```lua
local maxW = wu.UpdateConstraint("mymod_maxW", 300, 600, isExpanded)
wu.SetConstraints(200, 150, maxW, 800, "MyWindow")
```

### `IsConstraintAnimating(property)`

Whether that property is animating.

| Parameter | Type | Description |
|-----------|------|-------------|
| property | string | Your key for the value |

**Returns:** `boolean`

### `IsAnyConstraintAnimating()`

Whether any constraint animation is running, in any window.

**Returns:** `boolean`

### `IsWindowConstraintAnimating(windowName)`

Whether the window has a constraint animation running.

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name |

**Returns:** `boolean`

## Configuration

### `SetDefaults(config)`

Changes the defaults every window falls back to. Keys you leave out stay as they are, and keys that aren't [configuration keys](#configuration-keys) or other WindowUtils settings are ignored. Values get the same checks as [`api.Set`](api#apisetsettingstable), and a bad one is skipped. Windows already open pick up the change. These defaults are shared by every mod, so think twice before changing them from yours.

| Parameter | Type | Description |
|-----------|------|-------------|
| config | table | Defaults to change |

```lua
wu.SetDefaults({
    gridUnits = 3,
    animationDuration = 0.3,
    easeFunction = "easeInOut",
})
```

### `SetWindowConfig(windowName, config)`

Sets settings for one window. They're merged into what it already has.

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name |
| config | table | Settings to merge |

```lua
wu.SetWindowConfig("MyWindow", {
    gridUnits = 1,
    animationEnabled = false,
})
```

### `ClearWindowConfig(windowName)`

Drops all of the window's own settings, so it goes back to the defaults.

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name |

### `GetConfig(windowName, key)`

The value a window actually uses for a setting.

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | Window name |
| key | string | Setting name |

**Returns:** `any` - the value in effect

## Utilities

### `Lerp(a, b, t)`

Linear interpolation between two values.

| Parameter | Type | Description |
|-----------|------|-------------|
| a | number | Start value |
| b | number | End value |
| t | number | Factor (0-1) |

**Returns:** `number` - interpolated value

### `ApplyEasing(t, windowName?)`

Runs a 0-1 factor through the window's easing function.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| t | number | - | Factor (0-1) |
| windowName | string\|nil | nil | Window whose easing to use |

**Returns:** `number` - eased value

Easing functions: `linear`, `easeIn`, `easeOut`, `easeInOut`, `bounce`. An unknown name gets `easeInOut`.

## How It Works

**Grid snapping:** Windows snap when you let go of a drag. The grid is `gridUnits * 20` pixels, so the default of 2 gives a 40px grid. Position and size both snap. Hold Shift while dragging to lock to one axis.

**Which setting wins:** With **Enable Master Override** on in the settings window, the player's settings win. Otherwise a window's own config (`SetWindowConfig`) wins, then the defaults (`SetDefaults`). WindowUtils' own settings window always uses the player's settings.

**Constraint animations:** While one runs, grid snapping and snap animations are off for that window so it doesn't jitter. When it's done, one grid snap lines it back up.

## Configuration Keys

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| gridUnits | number | 2 | Grid size multiplier (grid = gridUnits * 20px) |
| gridEnabled | boolean | true | Grid snapping on |
| snapCollapsed | boolean | true | Snap collapsed windows too |
| animationEnabled | boolean | true | Snap animations on |
| animationDuration | number | 0.2 | Snap animation length in seconds |
| easeFunction | string | "easeOut" | Easing function name |

## Examples

### Basic Managed Window

```lua
local wu = GetMod("WindowUtils") or ImGui

wu.SetConstraints(200, 150, 600, 800, "MyMod")
ImGui.SetNextWindowPos(100, 100, ImGuiCond.FirstUseEver)
if wu.Begin("MyMod") then
    ImGui.Text("Content here")
end
wu.End()
```

### Per-Window Grid Override

```lua
wu.SetWindowConfig("DetailPanel", { gridUnits = 1 })
wu.SetConstraints(100, 100, 400, 600, "DetailPanel")
if wu.Begin("DetailPanel") then
    -- content
end
wu.End()
```

### Percentage-Based Constraints

```lua
wu.SetConstraintsPct(10, 10, 40, 80, "MyMod")
if wu.Begin("MyMod") then
    -- content
end
wu.End()
```

### Constraint Animation (Manual)

```lua
local wasExpanded = false

-- In onDraw. Start an animation only when the state flips
if shouldExpand ~= wasExpanded then
    wasExpanded = shouldExpand
    wu.AnimateConstraint("MyWindow", "mymod_maxW", shouldExpand and 800 or 400, { duration = 0.3 })
end

local maxW = wu.UpdateConstraint("mymod_maxW", 400, 800, shouldExpand)
wu.SetConstraints(200, 150, maxW, 600, "MyWindow")

if ImGui.Begin("MyWindow") then
    ImGui.Text("Content here")
end
wu.Update("MyWindow")
ImGui.End()
```
