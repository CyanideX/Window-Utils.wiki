# Toggle Panels

A panel that slides open and shut next to your main content, with a bar to click. It can also grow the window instead of squeezing the content (expand mode), and it remembers whether it was open.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local split = wu.Splitter

-- Toolbar on the left that collapses
local isOpen = split.toggle("tools", {
    { content = drawToolbar },
    { content = drawCanvas },
}, { side = "left", size = 180 })

-- Status bar along the bottom
split.toggle("status", {
    { content = drawStatusBar },
    { content = drawMainArea },
}, { side = "bottom", size = 30, defaultOpen = true })
```

---

## `toggle(id, panels, opts?)`

`panels[1]` is the panel that opens and closes. `panels[2]` fills the rest.

| Parameter | Type | Default | Description | Read |
|-----------|------|---------|-------------|------|
| id | string | - | Unique toggle id | - |
| panels | table | - | `[1]` = toggled panel, `[2]` = main panel. Both are required | every frame |
| opts.side | string | "left" | `"left"`, `"right"`, `"top"` or `"bottom"` | every frame |
| opts.size | number\|string | 200 | Open size, pixels or percent | every frame |
| opts.barWidth | number | ItemSpacing.x | Bar thickness | every frame |
| opts.edgeFlush | boolean | false | Closed bar sits flush with the window edge (right/bottom only) | every frame |
| opts.toggleOnClick | boolean | false | Expand mode only: single click toggles instead of double click | every frame |
| opts.elementId | string\|nil | nil | Tutorial elementId for the bar | every frame |
| opts.expand | boolean | false | Expand mode: the window resizes instead of the content | every frame |
| opts.sizeMode | string | "fixed" | `"fixed"`, `"flex"` or `"auto"` (expand only) | every frame |
| opts.normalConstraintPct | number\|nil | nil | Max window size without the panel, as a % of the display (expand only) | every frame |
| opts.defaultOpen | boolean | true | Open on first use | first call |
| opts.speed | number | 6.0 | Animation speed, higher is faster | first call |
| opts.expandDuration | number\|nil | nil | Animation time in seconds, used when there's no `speed`. 0 snaps | first call |
| opts.animate | boolean | true | Slide instead of snapping | first call |
| opts.barBg | table\|nil | transparent | Idle bar background `{r,g,b,a}` | first call |
| opts.windowName | string\|nil | nil | Same name you pass to `Begin()`. **Required** with `expand = true`, and `persist` needs it to use the window cache | first call |
| opts.persist | string\|boolean\|nil | nil | Explicit saving: `"auto"` (save and restore), `"manual"` (save, don't restore), `true` (same as `"auto"`), or nil/false for the automatic layout cache. Goes with `windowName` | first call |

**Returns:** `boolean`, whether the panel is open

**Alias:** `split.t(...)`

### Option Lifetime

The `Read` column matters. "First call" fields are copied into the toggle's state the first time that `id` shows up, and ignored on every later frame even though you keep passing them. The "every frame" ones can change at runtime.

`windowName` is a half case: saving keeps the first one, expand mode reads it every frame.

To change the animation later, use `setToggleAnimate(id, enabled)`. For the other first-call fields, `splitter.destroy(id)` and the next frame builds the state again.

> **`windowName` is required with `expand = true`.** Expand files its panels by window. Without `windowName` you get `expand.init: '<id>' requires opts.windowName` in the log (once per id) and expand mode does nothing.

`expandEasing` is ignored. The constraints follow the toggle's own animation through `getExpandSizePx`.

> **Saving without extra code:** with no `persist` set, the open state goes into the layout cache, under the window the toggle is drawn in. `wu.Begin` sets that window. With a plain `ImGui.Begin`, call `wu.Update(windowName)` before the content. With `persist` and `windowName` set, that explicit saving is used instead. `persist` without `windowName` falls back to the layout cache, except for `"manual"`, which then saves nothing.

### Panel Fields

| Field | Type | Description |
|-------|------|-------------|
| content | function | Draws the panel. `panels[1].content` is skipped while the panel is thinner than the bar |
| minWidth | number\|string\|function\|nil | On `panels[2]` only: the main panel's minimum, used by `getMinSize`. Defaults to one icon button plus padding |
| minHeight | number\|string\|function\|nil | Same, for `"top"`/`"bottom"` |

### Interaction

- Normal mode: a single click on the bar opens or closes it.
- Expand mode: double-click toggles and dragging resizes. `toggleOnClick = true` makes it a single click, with dragging still there.

```lua
-- Toolbar on the left that collapses
local isOpen = split.toggle("tools", {
    { content = drawToolbar },
    { content = drawCanvas },
}, { side = "left", size = 180 })

-- Status bar along the bottom
split.toggle("status", {
    { content = drawStatusBar },
    { content = drawMainArea },
}, { side = "bottom", size = 30, defaultOpen = true })

-- Expand mode: the window grows when the panel opens
split.toggle("sidebar", {
    { content = drawSidebar },
    { content = drawMain },
}, {
    side = "right",
    size = 250,
    expand = true,
    windowName = "MyWindow",
    sizeMode = "fixed",
    normalConstraintPct = 25,
})
```

> **Expand mode** needs one more call, `wu.Expand.applyWindowSize(windowName)`, at window scope. See [expand](expand) for the size modes, constraints and anchoring.

## State Functions

### `setToggle(id, open)`

Opens or closes the panel from code. In expand mode the window resizes with it. Call it before the toggle has drawn and it's kept for the first draw, where it wins over the saved state and `defaultOpen`.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Toggle id |
| open | boolean | Open or closed |

It saves the same way a click does: to the explicit window cache with `persist` and `windowName`, otherwise to the automatic layout cache. So a state you set from code comes back next session too. With automatic saving, the toggle has to be drawn inside a window, same as for a click.

### `getToggle(id)`

Whether the panel is open. Before the toggle has drawn, you get what `setToggle` asked for, or else what's in the automatic layout cache, so it's safe to call early.

**Returns:** `boolean|nil`, nil if neither the live state nor the cache knows the id

### `setToggleAnimate(id, enabled)`

Turns the slide animation on or off. Works before the first draw too.

### `getToggleAnimate(id)`

Whether the slide animation is on.

**Returns:** `boolean|nil`, nil only before the toggle has drawn

### `getMinSize(id)`

The smallest the content region can get, in pixels along the splitter's direction, with every panel at its minimum. Add window padding and use it with `SetConstraints`.

For a toggle that's the panel's current size, the bar, and the main panel's minimum. For `multi()` it's every core panel's minimum plus the dividers and the edge toggles at full size. Two-panel splits don't report one.

**Returns:** `number|nil`, nil if the splitter hasn't drawn yet

### `getSavedToggle(windowName, panelId)`

The open state saved by the explicit `persist` system, whichever mode. It's updated every time the state is saved, so after the user clicks it gives the new value, not the one from startup. Handy with `"manual"`, where nothing is restored for you.

| Parameter | Type | Description |
|-----------|------|-------------|
| windowName | string | The window name |
| panelId | string | The toggle id |

**Returns:** two values, the saved open state (`boolean|nil`) and the saved panel size (`number|nil`, only for flex and auto expand panels). Both nil when nothing's saved for that window and panel.

```lua
local wasOpen, dragSize = split.getSavedToggle("MyMod", "sidebar")
```

Careful passing it straight into another call: the second value comes along too. Wrap it in parentheses (`(split.getSavedToggle(...))`) if the other function takes more arguments.

### `getExpandConstraint(id)`

The `normalConstraintPct` of an expand-mode toggle. Use it with `getExpandSizePx` to build constraints. Nil if the toggle hasn't drawn yet, isn't in expand mode, or has no `normalConstraintPct`. Dragging doesn't change it.

**Returns:** `number|nil`

### `getExpandSizePx(id)`

The pixels the panel adds to the window right now: the full (grid-aligned) size when open, the live size while it animates or is dragged, 0 when closed. Add it to both the min and max constraints.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Toggle id, the same one passed to `splitter.toggle` with `expand = true` |

**Returns:** `number`, never nil. 0 for a toggle that isn't in expand mode.

Before the toggle has drawn there's no state to read. If you called `registerToggle`, it works the size out from the window cache: how much wider the window was than its base for a left or right panel, how much taller for top or bottom. If you didn't, it returns 0 on the first frame and the constraints pop for a frame.

### `registerToggle(id, windowName, side)`

Tells `getExpandSizePx` which window a toggle lives on, so it can use the cached window size on the first frame. Call it once during init or before `Begin()`. Calling it again is harmless. It doesn't create the toggle or set up expand mode.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Toggle id |
| windowName | string | Window the toggle is in |
| side | string\|nil | The toggle's `side`, so it knows whether to read the cached width or height. Leave it out and it uses whichever one grew, height first. Pass it if the window has panels on two axes |

```lua
split.registerToggle("sidebar", "MyMod", "left")
```

### `destroy(id)`

Clears everything stored for a splitter id: two-panel, multi-panel and toggle state, edge toggles and both `perDirection` halves included. An expand toggle's panel goes too, so the window stops making room for it. Saved layouts stay, and come back if the id draws again. Call it when you're done with splitters you create on the fly, or the state builds up.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Splitter id |

## Examples

### Toolbar + Status Bar

```lua
split.toggle("toolbar", {
    { content = drawToolbar },
    { content = function()
        -- Main content with a status bar along the bottom
        split.toggle("status", {
            { content = drawStatusBar },
            { content = drawMainContent },
        }, { side = "bottom", size = 28 })
    end },
}, { side = "left", size = 200 })
```

### Expand Mode, Window That Grows

```lua
local wu = GetMod("WindowUtils")
local split = wu.Splitter
local expand = wu.Expand

local basePct = split.getExpandConstraint("sidebar")
local panelPx = split.getExpandSizePx("sidebar")
if basePct then
    local dw, dh = GetDisplayResolution()
    local maxW = dw * basePct / 100 + panelPx
    wu.SetConstraints(200, 200, maxW, dh * 0.8, "MyMod")
end

if ImGui.Begin("MyMod") then
    split.toggle("sidebar", {
        { content = drawSidebar },
        { content = drawMain },
    }, {
        side = "right",
        size = 280,
        expand = true,
        windowName = "MyMod",
        sizeMode = "fixed",
        normalConstraintPct = 25,
    })
    expand.applyWindowSize("MyMod")
end
ImGui.End()
```
