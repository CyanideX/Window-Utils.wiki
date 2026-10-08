# Popout

Detachable panels that can dock inline or float in a separate window. Two visual styles: "panel" (default panel background) and "inline" (no background, blends with parent).

The module never auto-renders toggle buttons. Use `toggleButton()` inside your content callback or anywhere else in your UI to let users dock/undock.

Floating windows for detached popouts are rendered centrally by WindowUtils each frame, not at the call site. This means detached popouts persist even when their `popout()` call is inactive (e.g., the tab was switched away). No special handling is needed by the consumer.

Popout ids are shared by every mod, so prefix them with your mod's name (`echo_details`, not `details`).

If `content` throws, the popout catches it, prints it once to the CET console (`[WindowUtils] Popout '<id>' content error: ...`) and keeps drawing. An error in a floating panel no longer stops the rest of WindowUtils' frame. A different error prints again; a repeat of the same one doesn't.

Splitters and toggles inside a popout save their layout under the window that called `popout()`, docked or floating.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local pop = wu.Popout

-- Panel-style: styled background, placeholder with dock button when detached
pop.popout("my_panel", {
    title = "My Panel",
    style = "panel",
    content = function()
        ImGui.Text("Panel content")
        wu.Controls.ButtonRow({ pop.toggleButton("my_panel") })
    end,
})

-- Inline-style: no background, no auto buttons
pop.popout("my_inline", {
    title = "Transport",
    style = "inline",
    content = function()
        wu.Controls.ButtonRow({ pop.toggleButton("my_inline") })
        ImGui.Text("Inline content")
    end,
})
```

## Functions

### `popout(id, opts)`

Main rendering function. Call once per frame where the docked content should appear. When detached, the floating window is rendered automatically by WindowUtils at the top level (via `drawAll()`), so it persists even if this call site becomes inactive.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique popout identifier |
| opts.content | function | nil | Callback that renders the panel content |
| opts.title | string | id | Title text shown centered in the floating window |
| opts.style | string | "panel" | `"panel"` or `"inline"` |
| opts.defaultDocked | boolean | true | Initial dock state on first use |
| opts.size | table | {width=300, height=200} | Floating window size `{width, height}` in pixels |
| opts.widthPercent | number | nil | Width as display percentage (overrides size.width, also sets min width) |
| opts.fitHeight | boolean | false | Auto-size height to content, rounded up to the next grid cell when the window snaps to the grid |
| opts.minSize | table\|nil | nil | Minimum floating window size `{width, height}` |
| opts.maxSize | table\|nil | nil | Maximum floating window size `{width, height}` |
| opts.flags | number\|nil | nil | Extra ImGui window flags for the floating window |
| opts.icon | string\|nil | nil | Glyph for the placeholder dock button (panel style only) |
| opts.bg | table\|false\|nil | nil | Background: nil = style default, false = none, table = custom RGBA |
| opts.placeholder | function\|nil | nil | Content rendered in the placeholder when detached |
| opts.hideWhenDetached | boolean | false | Skip placeholder entirely when detached |
| opts.showTitle | boolean | true | Show centered title in the floating window |
| opts.sideHandle | boolean | false | Show vertical grab handle on the left side of the floating window. Same as `handle = "side"` |
| opts.handle | string\|nil | nil | `"bar"`: a slim full-height bar down the left edge of the floating window. `"side"`: the grip from `sideHandle` |
| opts.dockButton | boolean | false | A dock button inside the floating window, at the right end of the title row (or on its own row without a title) |
| opts.persist | boolean | false | Remember docked or floating between sessions. See [Saving docked or floating](#saving-docked-or-floating) |
| opts.onDockChange | function\|nil | nil | `function(docked)` called once whenever the panel docks or floats, whatever caused it |
| opts.hideWithOwner | boolean | false | Stop drawing the floating window when nothing has called `popout()` for this id for a frame |

**Returns:** `boolean` - current docked state (`true` = docked, `false` = detached). Same value as `isDocked(id)`, convenient when you are already calling `popout()`.

**Option lifetime:** `style`, `title`, `defaultDocked`, `size`, `icon` and `persist` are read only on the first call for a given `id` and are ignored afterwards. Everything else (`content`, `bg`, `placeholder`, `widthPercent`, `fitHeight`, `minSize`, `maxSize`, `flags`, `showTitle`, `hideWhenDetached`, `sideHandle`, `handle`, `dockButton`, `onDockChange`, `hideWithOwner`) is re-read every frame. An invalid `style` falls back to `"panel"`.

The floating window is drawn from the opts captured on the most recent `popout()` call, so a detached popout whose call site stops running keeps rendering with its last known opts, unless `hideWithOwner` is set.

### Saving docked or floating

With `persist = true`, the popout saves whether it's docked in the same layout cache file as the window that calls `popout()`, next to that window's splitter sizes (see [Begin](begin)). The next session starts the way the user left it. The rules:

- A `setDocked` or `toggle` before the first `popout()` call still wins, so you can force a state.
- Without a saved state, `defaultDocked` applies as before.
- It's saved when it changes, not every frame, and written to disk with the rest of the window's layout.
- Draw the popout inside a `wu.Begin` window (or one that calls `wu.Update`) so it knows which file to use. Use the window's `cacheKey` if its title can change.

### Floating extras

- **`handle = "bar"`** draws a 5 px bar down the left side of the floating window, content starting just right of it. It isn't a control: pressing it is pressing the window, so dragging it moves the window the way ImGui always does. It lights up and shows a move cursor on hover.
- **`dockButton = true`** puts a small dock button in the floating window so the user can re-dock from there. If your panel already has its own header with a dock button (`toggleButton(id)` in a `ButtonRow`), you don't need it.
- **`hideWithOwner = true`** hides the floating window while the part of your UI that calls `popout()` isn't drawing, for example when the user switches to another tab or collapses the window. It comes back when the call does, still floating. There's one frame of slack, since mods draw in load order.
- **The look options combine freely**, saved or not: `showTitle = false` (no title row), `bg = false` (no panel background), `flags = ImGuiWindowFlags.NoBackground` (a see-through floating window), `fitHeight`, `handle` and `dockButton`. Without a title the dock button gets a row of its own at the top right. All of them are read every frame, so you can switch them while the panel floats.
- **`onDockChange(docked)`** fires once per change: the placeholder's dock button, the floating dock button, `toggle`, `setDocked`, all the same. A change made inside the floating window is reported in the same frame. Errors in it are caught and printed, like errors in `content`.

**Background behavior:**
- `"panel"` style: default panel background in docked, placeholder, and floating states
- `"inline"` style: no background in any state
- `bg = false` disables background on any style; `bg = {r, g, b, a}` enables a custom one

**Placeholder behavior when detached:**
- `"panel"` style: styled panel with a dock button and optional `placeholder` callback (SameLine)
- `"inline"` style: only `placeholder` callback if provided, no auto button
- `hideWhenDetached = true`: skips placeholder entirely

**fitHeight behavior:**
- Auto-sizes the floating window height to content. With grid snapping on for the window it rounds up to the next grid cell; with it off the height is exact
- Width is user-resizable (drag to resize); `widthPercent` sets the initial and minimum width
- Height is locked to the fit: once measured, the window's size constraints pin its height, so dragging the bottom edge does nothing. Turning `fitHeight` off frees it again
- The panel always fills the window, and the height is worked out from where your content ends, so nothing changes shape while it's measured: no flicker when the window is moved, snapped or resized
- Follows the content as it grows or shrinks, including text that rewraps when the width changes
- Content that sizes itself to the available height (a `"fill"` list, say) has no height of its own to fit. The window stops growing rather than chasing it, so give such content a fixed height inside a fitted popout

### `toggle(id)`

Flip the dock state. Called before the first `popout()` for this id, the change is kept and applied on that first call, where it wins over `defaultDocked`.

### `drawAll()`

Renders floating windows for all detached popouts. Called automatically by WindowUtils once per frame at the top level. Consumers do not need to call this.

### `setDocked(id, docked)`

Set the dock state programmatically. Called before the first `popout()` for this id, the state is kept and applied on that first call, where it wins over `defaultDocked`. So you can restore a saved state at startup with `setDocked` before anything draws. Dock state is only saved between sessions with `persist = true`; otherwise each session starts at `defaultDocked` unless you set it.

### `isDocked(id)`

Query the current dock state.

**Returns:** `boolean` - `true` when docked, `false` when detached. For an id that hasn't rendered yet it returns what `setDocked`/`toggle` asked for, or `true` (matching the `defaultDocked` default).

### `getIcon(id)`

Returns `IconGlyphs.OpenInNew` when docked or when the id is unknown, `IconGlyphs.DockWindow` when detached.

### `toggleButton(id, opts?)`

Returns a `controls.ButtonRow`-compatible button definition wired to `toggle(id)`. The icon updates with the dock state.

The `opts` parameter is accepted but not used.

**Returns:** `table` - `{ type = "button", icon, tooltip, onClick }`

The tooltip is derived from `isDocked()`, so it flips with the dock state alongside the icon.

The same table comes back for an id on every call, with its icon and tooltip updated, so calling it every frame allocates nothing. Fields you add to it stay on it.

### `destroy(id)`

Remove internal state for a popout ID. Call when dynamically created popouts are no longer needed.

## Examples

### Panel with Placeholder

```lua
pop.popout("settings", {
    title = "Settings",
    style = "panel",
    content = function()
        ImGui.Text("Settings content")
        controls.ButtonRow({ pop.toggleButton("settings") })
    end,
    placeholder = function()
        controls.TextMuted("Settings panel is floating.")
    end,
})
```

### Hidden When Detached

```lua
pop.popout("tools", {
    title = "Tools",
    style = "panel",
    hideWhenDetached = true,
    content = function()
        ImGui.Text("Tool content")
        controls.ButtonRow({ pop.toggleButton("tools") })
    end,
})
```

### Fit Height with Display Width Percent

Auto-sizes height to content (to the grid when snapping is on). Width starts at 25% of display and is user-resizable (25% is also the minimum).

```lua
pop.popout("compact", {
    title = "Compact Panel",
    style = "panel",
    widthPercent = 25,
    fitHeight = true,
    content = function()
        ImGui.Text("Height fits content, snapped to grid.")
        controls.ButtonRow({ pop.toggleButton("compact") })
    end,
})
```

### Size Constraints

```lua
pop.popout("constrained", {
    title = "Constrained",
    style = "panel",
    size = { width = 300, height = 200 },
    minSize = { width = 200, height = 150 },
    maxSize = { width = 500, height = 400 },
    content = function()
        ImGui.Text("Resizable within constraints")
        controls.ButtonRow({ pop.toggleButton("constrained") })
    end,
})
```

### Inline Style

```lua
pop.popout("transport", {
    title = "Transport",
    style = "inline",
    content = function()
        controls.ButtonRow({ pop.toggleButton("transport") })
        ImGui.Text("Transport controls")
    end,
})
```

### Inline with Custom Background

```lua
pop.popout("transport", {
    title = "Transport",
    style = "inline",
    bg = { 0.65, 0.7, 1.0, 0.045 },
    content = function()
        controls.ButtonRow({ pop.toggleButton("transport") })
        ImGui.Text("Transport controls with background")
    end,
})
```

### Panel Without Background

```lua
pop.popout("raw", {
    title = "Raw Panel",
    style = "panel",
    bg = false,
    content = function()
        ImGui.Text("No background")
        controls.ButtonRow({ pop.toggleButton("raw") })
    end,
})
```

### Toggle from Anywhere

```lua
-- Button in a toolbar that controls a popout defined elsewhere
controls.ButtonRow({
    pop.toggleButton("detail_panel"),
    { label = "  Save  ", style = "active", onClick = save },
})

-- The popout itself, rendered in a different part of the layout
pop.popout("detail_panel", {
    title = "Details",
    style = "panel",
    content = function()
        ImGui.Text("Detail content")
    end,
})
```

### Integration with Splitter

```lua
split.toggle("sidebar", {
    { content = function()
        pop.popout("props", {
            title = "Properties",
            style = "panel",
            content = function()
                ImGui.Text("Property editor")
                controls.ButtonRow({ pop.toggleButton("props") })
            end,
        })
    end },
    { content = drawMain },
}, { side = "right", size = 280 })
```

### Programmatic Control

```lua
pop.setDocked("my_panel", false)

local isDocked = pop.popout("my_panel", {
    title = "My Panel",
    content = function()
        ImGui.Text("Panel content")
    end,
})

-- pop.isDocked("my_panel") reports the same state anywhere else in your UI
if isDocked then
    ImGui.Text("Panel is docked")
end

if wu.Controls.Button("  Toggle  ") then
    pop.toggle("my_panel")
end
```

### Titleless Floating Window

```lua
pop.popout("compact", {
    title = "Compact",
    style = "panel",
    showTitle = false,
    content = function()
        ImGui.Text("No title, content starts immediately.")
        controls.ButtonRow({ pop.toggleButton("compact") })
    end,
})
```

### Side Handle

Vertical grip bar on the left, content beside it.

```lua
pop.popout("tools", {
    title = "Tools",
    style = "panel",
    sideHandle = true,
    content = function()
        ImGui.Text("Drag the handle to move.")
        controls.ButtonRow({ pop.toggleButton("tools") })
    end,
})
```

### Side Handle + No Title

Compact floating panel with just a grip and content.

```lua
pop.popout("transport", {
    title = "Transport",
    style = "panel",
    sideHandle = true,
    showTitle = false,
    content = function()
        controls.ButtonRow({ pop.toggleButton("transport") })
        ImGui.Text("Minimal floating panel.")
    end,
})
```

### Saved Panel with a Bar Handle

Remembers docked or floating, has a slim bar to drag and its own dock button, hides with the tab that owns it, and tells you when it moves. Build the opts table once and pass the same one every frame.

```lua
local DETAILS = {
    title = "Details",
    persist = true,
    handle = "bar",
    dockButton = true,
    hideWithOwner = true,
    onDockChange = function(docked) settings.detailsFloating = not docked end,
    content = drawDetails,
}

-- Inside your wu.Begin window
pop.popout("mymod_details", DETAILS)
```
