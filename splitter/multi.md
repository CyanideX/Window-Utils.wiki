# Multi-Panel Splits

Any number of panels with a draggable divider between each pair. Panels can be weighted, sized in pixels or percent, and the first and last can collapse as edge toggles. Divider positions are saved between sessions.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local split = wu.Splitter

-- File tree, editor (twice the share of the rest), properties
split.multi("ide", {
    { width = 200, minWidth = 150, maxWidth = 350, content = drawFileTree },
    { flex = 2, content = drawEditor },
    { flex = 1, minWidth = 180, content = drawProperties },
})
```

---

## `multi(id, panels, opts?)`

Draws the panels with a divider between each pair. Dragging a divider only moves the two panels next to it.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique splitter id |
| panels | table | - | Array of panel definitions (see below) |
| opts.direction | string | "horizontal" | `"horizontal"` or `"vertical"` |
| opts.grabWidth | number | ItemSpacing.x | Divider width in pixels |
| opts.minPct | number | 0.05 | Fallback minimum panel fraction |
| opts.defaultPcts | table\|nil | nil | Starting fraction for each panel |
| opts.perDirection | boolean | false | Keep a separate layout for horizontal and vertical under this id. See [One splitter, two directions](#one-splitter-two-directions) |

**Returns:** nothing. Use `getMultiBreakpoints(id)` if you need the layout.

`multi()` draws nothing when `panels` is nil or has fewer than 2 entries, when every panel is an edge toggle, or when there's no room left for the core panels.

**Alias:** `split.m(...)`

## Option Lifetime

`direction`, `grabWidth` and `perDirection` are read every frame, so you can flip a layout between horizontal and vertical at runtime.

`minPct` and `defaultPcts` are only read when the state is created, so changing them later does nothing.

The state gets thrown away and rebuilt when the number of **core** panels changes, which picks up new `minPct` and `defaultPcts`. Adding or removing an edge toggle counts, since it changes the core count. `splitter.destroy(id)` forces a rebuild.

## One Splitter, Two Directions

Flip `direction` on the same id and you keep one set of dividers, so a layout the user sized side by side comes back stacked at the same fractions. That rarely suits both. With `perDirection = true` the id keeps one layout per direction, and both are saved:

```lua
local BESIDE = { direction = "horizontal", perDirection = true, defaultPcts = { 0.4, 0.6 } }
local BELOW = { direction = "vertical", perDirection = true, defaultPcts = { 0.3, 0.7 } }

split.multi("mymod_details", { { content = drawList }, { content = drawDetails } },
    detailsBelow and BELOW or BESIDE)
```

Underneath, each direction is its own splitter (`mymod_details:h` and `mymod_details:v`), which is also why each gets its own `defaultPcts`. Asking by the plain id (`getMultiBreakpoints`, `resetMulti`, `getMinSize`) answers for whichever direction drew last, and `splitter.destroy(id)` clears both. The two-panel `horizontal` and `vertical` take `perDirection` too.

## Panel Definition Fields

| Field | Type | Default | Description | Read |
|-------|------|---------|-------------|------|
| content | function | - | Draws the panel | every frame |
| width | number\|string\|nil | nil | Starting width, pixels or `"25%"` (horizontal) | first call |
| height | number\|string\|nil | nil | Starting height, pixels or `"25%"` (vertical) | first call |
| flex | number | 1 | Share of the leftover space | first call |
| minWidth | number\|string\|function\|nil | auto | Minimum width: pixels, percent, or a function returning one | every frame |
| minHeight | number\|string\|function\|nil | auto | Minimum height: pixels, percent, or a function returning one | every frame |
| maxWidth | number\|string\|function\|nil | nil | Maximum width: pixels, percent, or a function returning one | every frame |
| maxHeight | number\|string\|function\|nil | nil | Maximum height: pixels, percent, or a function returning one | every frame |
| autoMin | boolean | true | Give the panel a minimum of one icon button when it has none | every frame |
| buttonRowIds | table\|nil | nil | Ids of `controls.ButtonRow`s in this panel. Their measured widths raise the panel's minimum | every frame |
| anchored | boolean | false | Keep the panel's pixel size when the window resizes | first call |
| elementId | string\|nil | nil | Tutorial elementId for the divider after this panel | first call |

Panels with a `width`/`height` get their share first, and whatever's left is split between the rest by `flex` weight. Percentages are of the space the panels share.

Sizes are worked out against that real space on the first frame the splitter draws, so `width = 200` starts the panel at 200 pixels however wide the window is. The same goes for `maxWidth`/`maxHeight` and pixel minimums. If the sized panels don't fill the space, the last panel takes what's left. A saved layout still wins over all of this. The sizes then only decide where a reset puts the dividers.

`width`, `height` and `flex` only set where the dividers start. After that the user's divider positions, or the saved ones, own the layout. `content`, the min and max fields, `autoMin` and `buttonRowIds` are read from whatever list you pass each frame.

With `autoMin` on (the default) and no explicit min, a panel can't get smaller than one icon button plus window padding, so it can't be dragged down to nothing. `opts.minPct` is only the minimum for a panel with `autoMin = false` and no min of its own. In a side-by-side layout, if a `controls.Panel` inside shows a scrollbar, its width is added to the minimum.

Minimums and maximums hold all the time, not just while a divider is dragged. Widen the window and a panel stops at its maximum, with the extra room going to the other panels. When they pull against each other:

- A minimum beats a maximum.
- If every panel is at its maximum, the last one takes what's left.
- If the window is too small for all the minimums, the panels share the room by how much each one needs. Put `getMinSize(id)` in your window constraints and it never gets that far.

The user's own divider positions aren't changed by any of this, so they come back once there's room.

An `anchored` panel keeps its pixel size when the window resizes, and the other panels take up the difference. Dragging a divider still works, and wherever the user leaves it becomes the new size to keep. If every panel is anchored, they all scale like normal panels. If the unanchored panels would drop below their minimum, the anchored ones give up some room.

## Automatic Persistence

Divider positions are saved and restored with no extra code. They're written when the user lets go of a divider and when a layout is reset.

Each splitter saves under the window it's drawn in, which also names its cache file. `wu.Begin` sets that window for everything inside it, and its `cacheKey` option names the file yourself (see [Begin](begin)). With a plain `ImGui.Begin`, call `wu.Update(windowName)` at the top of the window, before the content. If you call it at the end, your splitters save under whichever window ran before yours. A splitter drawn outside any window isn't saved.

A saved position found in another window's file still restores, and moves to this window's file.

If the saved layout has a different number of dividers than the current one, it's ignored. So adding or removing a core panel in a new version of your mod starts fresh instead of applying old positions to the wrong dividers.

To wipe a user's saved layout, delete its file in `WindowUtils/data/cache/`.

## Edge Toggle Panels

The first and/or last panel can be a **toggle panel**: a sidebar that slides in and out, with a bar you click. Set `toggle = true` on it.

| Field | Type | Default | Description | Read |
|-------|------|---------|-------------|------|
| toggle | boolean | false | Makes this panel an edge toggle | every frame |
| content | function | - | Draws the panel | every frame |
| size | number\|string | 0 | Open size, pixels or percent | every frame |
| barWidth | number | ItemSpacing.x | Bar thickness | every frame |
| defaultOpen | boolean | true | Open on first use | first call |
| speed | number | 6.0 | Animation speed, higher is faster | first call |
| expandDuration | number\|nil | nil | Animation time in seconds, if you'd rather give that than `speed` | first call |
| animate | boolean | true | Slide instead of snapping | first call |
| barBg | table\|nil | transparent | Idle bar background `{r,g,b,a}` | first call |
| persist | string\|boolean\|nil | nil | Explicit saving, same values as `splitter.toggle`. Goes with `windowName` | first call |
| windowName | string\|nil | nil | Window name for explicit saving | first call |
| elementId | string\|nil | nil | Tutorial elementId for the toggle bar | first call |

Edge toggles are built the same way as `splitter.toggle`, so the "first call" fields are taken once and ignored after that. Their state ids are `<id>_tgl_lead` and `<id>_tgl_trail`. Pass those to `splitter.getToggle`, `splitter.setToggle` and the other toggle state functions.

Without a `size` the panel is 0 pixels and only the bar shows. In a window too narrow for an open one, it gets squeezed so the core panels don't vanish.

An edge toggle bar always opens and closes on a single click. `toggleOnClick` does nothing here, and edge toggles can't use expand mode.

Only the first and last panel can be toggles. `toggle = true` on a panel in the middle is ignored, and it's a normal panel.

```lua
-- Collapsible sidebar, main content, collapsible inspector
split.multi("app", {
    { toggle = true, size = 220, content = drawSidebar },                         -- left edge toggle
    { content = drawMainContent },                                                -- core
    { toggle = true, size = 280, defaultOpen = false, content = drawInspector },  -- right edge toggle
})
```

## `resetMulti(id)`

Puts the dividers back where they started on the first call, before any saved layout was applied, and saves that. Does nothing if the id hasn't drawn yet.

## `getMultiBreakpoints(id)`

The divider positions. Before the splitter draws for the first time, you get the saved ones from disk, so it's safe to call early.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Multi-splitter id |

**Returns:** `table|nil`, the divider fractions, or nil if there's nothing live or saved

There's one entry per divider, so `#result` is the core panel count minus one. Each entry is a running fraction (0-1) from the leading edge of the core area.

> **Don't write to it.** This is the live table, not a copy, and the layout cache holds the same one. Writing to it breaks the running layout and whatever gets saved. Copy it if you want to keep or change it:
>
> ```lua
> local bps = {}
> for i, v in ipairs(split.getMultiBreakpoints("ide") or {}) do bps[i] = v end
> ```

## Examples

### 3-Panel IDE Layout

```lua
split.multi("ide", {
    { width = 200, minWidth = 120, content = function()
        ImGui.Text("File Tree")
    end },
    { flex = 2, content = function()
        ImGui.Text("Editor")
    end },
    { flex = 1, minWidth = 150, content = function()
        ImGui.Text("Properties")
    end },
})
```

### Edge Toggles Around a Multi-Panel Core

```lua
split.multi("fullApp", {
    { toggle = true, size = 240, content = drawNavigation },
    { flex = 2, content = drawWorkspace },
    { flex = 1, minWidth = 200, content = drawDetails },
    { toggle = true, size = 300, defaultOpen = false, content = drawHelp },
})
```

### Anchored Panels (Fixed on Resize)

```lua
-- Sidebar and details keep their width, main content takes the resize
split.multi("my_layout", {
    { content = drawSidebar, width = 200, minWidth = 120, anchored = true },
    { content = drawMain, flex = 1 },
    { content = drawDetails, width = 150, minWidth = 100, anchored = true },
}, { direction = "horizontal" })
```

Resize the window and the sidebar and details keep their pixel width, while the main panel grows or shrinks to fill the rest. Once the main panel hits its minimum, the anchored ones start giving up room.
