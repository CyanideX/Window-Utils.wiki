# Expand

Makes a window grow and shrink with a toggle panel. Open the panel and the window gets bigger by the panel's size, close it and the window shrinks back, so the main content never gets squeezed. There are three size modes, the bar can be dragged to resize, and left/top panels keep the window's far edge still.

When the window snaps to the grid, panel sizes round up to whole grid cells. That stops the window creeping a few pixels every time you open and close it.

## How It Fits Together

Expand works on two levels, because only the window itself can be resized:

1. **Content level.** `splitter.toggle()` with `expand = true` calls `expand.init()`, `expand.cacheBase()` and `expand.afterRender()` for you. They run inside child windows and only store state. They never call `SetWindowSize` or `SetWindowPos`.
2. **Window level.** `expand.applyWindowSize(windowName)` does the actual resizing. Call it inside your `Begin()`/`End()`, outside any child, where `GetWindowSize()` gives the real window size.

So in practice it's toggle opts plus one `applyWindowSize` call. You only call the other `expand.*` functions for auto mode or odd cases.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local split = wu.Splitter
local expand = wu.Expand

-- Before Begin(): constraints that include the panel
local basePct = split.getExpandConstraint("sidebar")
local panelPx = split.getExpandSizePx("sidebar")
if basePct then
    local dw, dh = GetDisplayResolution()
    local maxW = dw * basePct / 100 + panelPx
    wu.SetConstraints(200, 200, maxW, dh * 0.8, "MyWindow")
end

ImGui.SetNextWindowPos(100, 100, ImGuiCond.FirstUseEver)
if ImGui.Begin("MyWindow") then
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

    -- Window level: this is what resizes the window
    expand.applyWindowSize("MyWindow")
end
ImGui.End()
```

## Size Modes

All three modes grow the window when the panel opens and shrink it when it closes. They differ in what a drag on the bar does.

### Fixed (default)

The panel stays at its size. Dragging the bar resizes the window, so the main area gets bigger or smaller.

```lua
split.toggle("panel", panels, {
    expand = true,
    windowName = "MyWindow",
    sizeMode = "fixed",  -- default
    size = 250,
})
```

### Flex

Dragging the bar moves space between the panel and the main area, and the window stays put. If the user resizes the window by its edge, the panel keeps the same share of it.

```lua
split.toggle("panel", panels, {
    expand = true,
    windowName = "MyWindow",
    sizeMode = "flex",
    size = 250,
})
```

### Auto

The panel is as big as its content. You measure the content each frame and report it with `expand.setMeasuredSize()`, and the window follows. Dragging the bar works like fixed mode: the window and main area change, the panel stays at the measured size.

```lua
split.toggle("panel", panels, {
    expand = true,
    windowName = "MyWindow",
    sizeMode = "auto",
    size = 200,  -- used until the first measurement
})

-- Inside the panel's content callback, after drawing:
expand.setMeasuredSize("panel", ImGui.GetCursorPosY())
```

## Toggle Options (expand mode)

Pass these to `splitter.toggle()`:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| expand | boolean | false | Turn expand mode on |
| windowName | string | - | Same name you pass to `Begin()`. Required |
| sizeMode | string | "fixed" | `"fixed"`, `"flex"` or `"auto"` |
| size | number\|string | 200 | Panel size, pixels or `"25%"` |
| side | string | "left" | `"left"`, `"right"`, `"top"` or `"bottom"` |
| normalConstraintPct | number\|nil | nil | Max window size without the panel, as a % of the display |

`windowName` is required because expand files its panels by window. Leave it out and you get `expand.init: '<id>' requires opts.windowName` in the log (once per id) and expand mode does nothing.

`size`, `side`, `sizeMode` and `normalConstraintPct` can change at runtime. Switching `sizeMode` throws away any drag or measured size and resizes the window once to settle. A new `side` moves the panel, and the window hands the space back on one axis and grows on the other if it has to. `windowName` can change too, but expand logs a warning, since it usually means two mods picked the same panel id. See [toggle](toggle) for the rest of the toggle options.

With the toggle's `persist` option set, the open state is saved, and in flex and auto mode the panel's size with it. A fixed panel is always `size`, so changing it in an update works for everyone.

## Constraint Sizing

If you set size constraints on the window, the max has to grow with the panel or the window can't get bigger. With `normalConstraintPct` set you get two values to build them from:

- `splitter.getExpandConstraint(id)` gives back `normalConstraintPct`, the max without the panel.
- `splitter.getExpandSizePx(id)` gives the pixels the panel adds right now: 0 when closed, the live size while it animates or the bar is dragged, the full (grid-aligned) size when open.

Add the panel's pixels to both min and max:

```lua
local basePct = split.getExpandConstraint("panel")
local panelPx = split.getExpandSizePx("panel")
if basePct then
    local dw, dh = GetDisplayResolution()
    local maxH = dh * basePct / 100 + panelPx
    local minH = 200 + panelPx
    wu.SetConstraints(200, minH, dw * 0.5, maxH, "MyWindow")
end
```

`getExpandSizePx` follows the toggle's own animation, so the constraints open smoothly with the panel. No separate constraint animation needed.

On the very first frame the toggle hasn't drawn yet, so `getExpandSizePx` returns 0 and the window can pop for a frame. `split.registerToggle(id, windowName, side)` before `Begin()` lets it fall back to the window cache. See [toggle](toggle) for what that covers.

## Expand API

All of these are on `wu.Expand`. `splitter.toggle()` calls most of them for you.

### Content-Level Functions

Safe inside child windows. They only store state.

#### `init(id, opts)`

Registers a panel, or updates it. Safe to call every frame, and `splitter.toggle()` does.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id, the same one you give `splitter.toggle` |
| opts | table | See below |

**opts fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| windowName | string | - | Same name you pass to `Begin()`. Required |
| side | string | "right" | `"left"`, `"right"`, `"top"` or `"bottom"` |
| size | number | 200 | Panel size in pixels |
| sizeMode | string | "fixed" | `"fixed"`, `"flex"` or `"auto"` |
| normalConstraintPct | number\|nil | nil | Max window size without the panel, as a % of the display |
| restoredDragSize | number\|nil | nil | Starting drag size, ignored in fixed mode. The toggle passes in the saved one. First call only |

A missing or empty `windowName` logs `expand.init: '<id>' requires opts.windowName` once and returns without registering anything. On later calls `size`, `side` and `sizeMode` are refreshed, and `normalConstraintPct` when you pass one. A different `windowName` moves the panel to that window and logs a one-time warning.

#### `onToggle(id, isOpen)`

Tells expand the panel just opened or closed, so `applyWindowSize` resizes the window on the next frame.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id |
| isOpen | boolean | The new state, after the toggle |

#### `cacheBase(id, totalAvail, panelSize)`

Remembers how much room the content has without the panel. It only takes a new value once the panel has been closed for two frames, because `SetWindowSize` takes a frame to land and anything earlier is wrong.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id |
| totalAvail | number | Content region available, from `GetContentRegionAvail` |
| panelSize | number | Current animated panel size (0 when closed) |

#### `getBaseAvail(id)`

The content room without the panel, as cached by `cacheBase`.

**Returns:** `number|nil`

#### `getTargetSize(id)`

The size the panel should be when fully open, rounded up to whole grid cells when the window snaps to the grid.

- Auto mode: the measured size the window was last resized for. It runs a frame behind `setMeasuredSize` on purpose, otherwise the panel jitters. Before the first resize it's the raw measurement.
- Flex: the size the user dragged it to (this session or a saved one), otherwise the configured size.
- Fixed: the configured size.

**Returns:** `number|nil`. Nil for an unknown id, or in auto mode before anything was measured.

#### `setMeasuredSize(id, size)`

Reports the content size for auto mode. Call it inside the panel's content callback, after drawing.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id |
| size | number | Measured content size in pixels |

#### `applyDrag(id, delta, dirMul)`

Feeds a bar drag in. Fixed and auto modes resize the window, flex mode resizes the panel.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id |
| delta | number | Total drag distance so far in pixels, from `GetMouseDragDelta` |
| dirMul | number | `1` for right/bottom panels, `-1` for left/top |

#### `commitDrag(id)`

Ends a drag. Fixed and auto modes fold the drag into the window's base size. Flex mode just clears the drag start.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id |

#### `afterRender(id, panelSize, isAnimating, isDragging)`

Stores this frame's panel state for `applyWindowSize`. Call it after the panel content has drawn.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id |
| panelSize | number | Current animated panel size |
| isAnimating | boolean | Whether the panel is mid-animation |
| isDragging | boolean | Whether the user is dragging the bar |

### Window-Level Functions

#### `applyWindowSize(windowName)`

Resizes the window for every expand panel on it. **Call it at window scope**: inside `Begin()`/`End()`, outside any child window.

It adds up the panels, keeps track of the window's size without them, notices when the user resizes the window by hand, and moves the window for left/top panels so their far edge stays put. Does nothing for a window with no expand panels.

### Constraint and Control Functions

#### `getConstraint(id)`

The `normalConstraintPct` the panel was given, or nil if it has none.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id |

**Returns:** `number|nil`, max window size without the panel as a % of the display

#### `getConstraintSizePx(id, isOpen)`

The pixels the panel adds to the window right now: the live size while dragging or animating, the grid-aligned full size when open, 0 when closed or for an unknown id.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id |
| isOpen | boolean | Whether the panel is open |

**Returns:** `number`, pixels to add to the min and max constraints

#### `setOpen(id, isOpen)`

Same as `onToggle`. It doesn't open or close anything, because the open state belongs to the splitter toggle. It only tells expand to resize for that state.

To open or close a panel from code, call `splitter.setToggle(id, open)`. That flips the toggle and tells expand for you.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id |
| isOpen | boolean | State to resize the window for |

#### `destroy(id)`

Drops the panel's state and takes it off its window. When the last panel on a window goes, the window's stored base size goes too. `splitter.destroy(id)` calls this for you.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Panel id |

## Interaction

### Toggling

Double-click the bar to open or close the panel. Pass `toggleOnClick = true` to `splitter.toggle` for a single click instead. Dragging still works, and starting a drag cancels the click.

Without `toggleOnClick` the bar shows a grip icon. With it, the bar shows an arrow until you drag.

### Drag to Resize

The bar only drags while the panel is open and done animating. Otherwise it shows a hand cursor and drags are ignored. While it can drag, it shows a resize cursor.

- **Fixed and auto:** the window grows or shrinks.
- **Flex:** space moves between the panel and the main area inside the window.

A drag sticks when you close and reopen the panel.

### Position Anchoring

For `left` and `top` panels, the window's right or bottom edge stays still while the panel animates or is dragged. Otherwise the window would grow away from the panel and the content would jump.

## Examples

### Fixed Mode, Settings Sidebar

```lua
local wu = GetMod("WindowUtils")
local split = wu.Splitter
local expand = wu.Expand

-- Before Begin
local basePct = split.getExpandConstraint("settings")
local panelPx = split.getExpandSizePx("settings")
if basePct then
    local dw, dh = GetDisplayResolution()
    local maxW = dw * basePct / 100 + panelPx
    wu.SetConstraints(200, 200, maxW, dh * 0.8, "MyMod")
end

if ImGui.Begin("MyMod") then
    split.toggle("settings", {
        { content = function()
            ImGui.Text("Settings go here")
        end },
        { content = function()
            ImGui.Text("Main content")
        end },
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

### Flex Mode, Resizable Inspector

```lua
split.toggle("inspector", {
    { content = drawInspector },
    { content = drawViewport },
}, {
    side = "right",
    size = 300,
    expand = true,
    windowName = "Editor",
    sizeMode = "flex",
})

expand.applyWindowSize("Editor")
```

### Auto Mode, Panel That Fits Its Content

```lua
split.toggle("details", {
    { content = function()
        for _, item in ipairs(items) do
            ImGui.Text(item.name)
        end
        expand.setMeasuredSize("details", ImGui.GetCursorPosY())
    end },
    { content = drawMain },
}, {
    side = "bottom",
    size = 100,  -- until the first measurement
    expand = true,
    windowName = "MyApp",
    sizeMode = "auto",
})

expand.applyWindowSize("MyApp")
```

### Two Expand Panels on One Window

```lua
-- Left sidebar and bottom details both grow the same window
split.toggle("sidebar", {
    { content = drawSidebar },
    { content = function()
        split.toggle("details", {
            { content = drawDetails },
            { content = drawMain },
        }, {
            side = "bottom",
            size = 150,
            expand = true,
            windowName = "App",
            sizeMode = "fixed",
        })
    end },
}, {
    side = "left",
    size = 220,
    expand = true,
    windowName = "App",
    sizeMode = "fixed",
})

-- One call covers both
expand.applyWindowSize("App")
```

### Vertical Expand

```lua
split.toggle("bottomPanel", {
    { content = drawConsole },
    { content = drawEditor },
}, {
    side = "bottom",
    size = 200,
    expand = true,
    windowName = "IDE",
    sizeMode = "fixed",
})

expand.applyWindowSize("IDE")
```
