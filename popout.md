# Popout

Panels the user can pull out of your window into a floating one, and dock back. Two looks: `"panel"` (the normal panel background) and `"inline"` (no background, blends into the window around it).

Popout never draws its own toggle button. Put `toggleButton()` in your content, or anywhere else in your UI, so users can dock and undock.

WindowUtils draws the floating windows itself each frame, not at your call site. So a floating popout stays up even when its `popout()` call stops running, say because the user switched tabs. You don't have to do anything for that. Floating windows only draw while the CET overlay is open, like the rest of WindowUtils' UI.

Popout ids are shared by every mod, so prefix them with your mod's name (`echo_details`, not `details`).

If `content` throws, the popout catches it, prints it once to the CET console (`[WindowUtils] Popout '<id>' content error: ...`) and keeps drawing. A broken floating panel doesn't take the rest of WindowUtils' frame down with it. A different error prints again, the same one doesn't.

Splitters and toggles inside a popout save their layout under the window that called `popout()`, docked or floating.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local pop = wu.Popout

-- Panel style: panel background, and a placeholder with a dock button while it floats
pop.popout("my_panel", {
    title = "My Panel",
    style = "panel",
    content = function()
        ImGui.Text("Panel content")
        wu.Controls.ButtonRow({ pop.toggleButton("my_panel") })
    end,
})

-- Inline style: no background, no automatic buttons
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

Call it every frame where the docked content should go. Docked, it draws the content right there. Floating, it draws the placeholder there, and WindowUtils draws the floating window on its own (see `drawAll()`).

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique popout id |
| opts.content | function | nil | Draws the panel content |
| opts.title | string | id | Title shown centred in the floating window |
| opts.style | string | "panel" | `"panel"` or `"inline"` |
| opts.defaultDocked | boolean | true | Docked on first use |
| opts.size | table | {width=300, height=200} | Floating window size `{width, height}` in pixels, first time only |
| opts.widthPercent | number | nil | Width as a % of the screen. Replaces `size.width` and is also the minimum width |
| opts.fitHeight | boolean | false | Floating window height follows the content |
| opts.minSize | table\|nil | nil | Smallest floating window size `{width, height}` |
| opts.maxSize | table\|nil | nil | Biggest floating window size `{width, height}` |
| opts.flags | number\|nil | nil | Extra ImGui window flags for the floating window. `NoTitleBar` and `NoScrollbar` are always on, passing them again is fine |
| opts.icon | string\|nil | nil | Glyph for the placeholder's dock button (panel style only) |
| opts.bg | table\|false\|nil | nil | Background: nil for the style's default, false for none, a table for your own RGBA |
| opts.placeholder | function\|nil | nil | Drawn in the placeholder while the panel floats |
| opts.hideWhenDetached | boolean | false | No placeholder at all while it floats |
| opts.showTitle | boolean | true | Show the title in the floating window |
| opts.sideHandle | boolean | false | A grip down the left side of the floating window. Same as `handle = "side"` |
| opts.handle | string\|nil | nil | `"bar"`: a slim full-height bar down the left edge. `"side"`: the `sideHandle` grip |
| opts.dockButton | boolean | false | A dock button in the floating window, at the right end of the title row (or on its own row with no title) |
| opts.persist | boolean | false | Remember docked or floating between sessions. See [Saving docked or floating](#saving-docked-or-floating) |
| opts.onDockChange | function\|nil | nil | `function(docked)`, called once each time the panel docks or floats, whatever caused it |
| opts.hideWithOwner | boolean | false | Hide the floating window while nothing calls `popout()` for this id |

**Returns:** `boolean`, `true` when docked. Same as `isDocked(id)`, handy since you're calling `popout()` anyway.

**Option lifetime:** `style`, `title`, `defaultDocked`, `size`, `icon` and `persist` are only read on the first call for an `id`. Everything else is read every frame. A `style` that isn't `"panel"` or `"inline"` becomes `"panel"`.

The floating window uses the opts from the last `popout()` call. A floating popout whose call site stops running keeps drawing with those, unless `hideWithOwner` is set.

The floating window is called `<title>###popout_<id>`, so in WindowUtils' window settings it goes by `###popout_<id>`.

### Saving docked or floating

With `persist = true`, the popout saves whether it's docked into the same layout cache file as the window that calls `popout()`, next to that window's splitter sizes (see [Begin](begin)). Next session it starts the way the user left it.

- A `setDocked` or `toggle` before the first `popout()` call still wins, so you can force a state.
- With nothing saved, `defaultDocked` applies.
- It saves when the state changes, not every frame, and goes to disk with the rest of the window's layout.
- Draw the popout inside a `wu.Begin` window, or one that calls `wu.Update`, so it knows which file to use. Give the window a `cacheKey` if its title can change.

### Floating extras

- **`handle = "bar"`** draws a 5 px bar down the left side of the floating window, with the content just to the right of it. It isn't a control. Pressing it is pressing the window, so dragging it moves the window the way ImGui always does. It lights up and shows a move cursor on hover.
- **`dockButton = true`** puts a small dock button in the floating window so the user can dock from there. Skip it if your panel already has a `toggleButton(id)` in a `ButtonRow`.
- **`hideWithOwner = true`** hides the floating window while the part of your UI that calls `popout()` isn't drawing, like when the user switches tabs or collapses your window. It comes back, still floating, when the call does. There's a frame of slack, since mods draw in load order.
- **The look options mix freely**, saved or not: `showTitle = false` (no title row), `bg = false` (no panel background), `flags = ImGuiWindowFlags.NoBackground` (see-through floating window), `fitHeight`, `handle` and `dockButton`. With no title, the dock button gets its own row at the top right. All of them are read every frame, so you can switch them while the panel floats.
- **`onDockChange(docked)`** fires once per change, whatever caused it: the placeholder's dock button, the floating dock button, `toggle` or `setDocked`. A change made inside the floating window is reported the same frame. Errors in it are caught and printed, like errors in `content`.

**Background:**
- `"panel"` style: panel background docked, in the placeholder, and floating
- `"inline"` style: no background anywhere
- `bg = false` turns the background off on either style, `bg = {r, g, b, a}` gives it your own

**Placeholder while floating:**
- `"panel"` style: a panel with a dock button, then your `placeholder` callback on the same line if you gave one
- `"inline"` style: just your `placeholder` callback, no button
- `hideWhenDetached = true`: nothing at all

**fitHeight:**
- The floating window's height follows the content. If the window snaps to the grid, it rounds up to the next grid cell, otherwise it's exact
- Width stays resizable. `widthPercent` sets the starting and minimum width
- The height is locked to the fit. The window's size constraints pin it, so dragging the bottom edge does nothing. Turn `fitHeight` off and it's free again
- The panel always fills the window and the height is worked out from where your content ends, so nothing changes shape while it measures. No flicker when the window moves, snaps or resizes
- It follows content that grows or shrinks, text that rewraps at a new width included
- Content that sizes itself to the space it's given (a `"fill"` list, say) has no height of its own to fit. The window stops growing instead of chasing it, so give that kind of content a fixed height inside a fitted popout

`widthPercent` is a share of the screen width, capped at a 16:9 width on ultrawide screens.

### `toggle(id)`

Docks a floating panel or floats a docked one. Called before the first `popout()` for this id, it's held and applied on that first call, where it beats `defaultDocked` and any saved state.

### `drawAll()`

Draws the floating window of every popout that's floating. WindowUtils calls it once a frame. You don't need to.

### `setDocked(id, docked)`

Docks or floats the panel from code. Called before the first `popout()` for this id, it's held and applied on that first call, where it beats `defaultDocked` and any saved state. So you can restore your own saved state at startup before anything draws. Without `persist = true` the dock state isn't saved, and each session starts at `defaultDocked` unless you set it.

### `isDocked(id)`

**Returns:** `boolean`, `true` when docked. For an id that hasn't drawn yet, it's whatever `setDocked`/`toggle` asked for, or `true` (the `defaultDocked` default).

### `getIcon(id)`

`IconGlyphs.OpenInNew` when docked or for an unknown id, `IconGlyphs.DockWindow` when floating. Without IconGlyphs it's `[+]` and `[x]`.

### `toggleButton(id, opts?)`

A button definition for `controls.ButtonRow` that calls `toggle(id)`. Its icon and tooltip ("Detach panel" or "Dock panel") follow the dock state.

`opts` is accepted but not used.

**Returns:** `table`, `{ type = "button", icon, tooltip, onClick }`

You get the same table back for an id on every call, with the icon and tooltip updated, so calling it every frame allocates nothing. Fields you add to it stay on it.

### `destroy(id)`

Drops everything stored for a popout id. Call it when you're done with popouts you create on the fly.

## Examples

These use:

```lua
local wu = GetMod("WindowUtils")
local pop, controls, split = wu.Popout, wu.Controls, wu.Splitter
```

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

Height follows the content (to the grid when snapping is on). Width starts at 25% of the screen, which is also the minimum, and can be dragged wider.

```lua
pop.popout("compact", {
    title = "Compact Panel",
    style = "panel",
    widthPercent = 25,
    fitHeight = true,
    content = function()
        ImGui.Text("Height fits the content.")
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
        ImGui.Text("Resizable within limits")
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
-- A toolbar button for a popout drawn somewhere else
controls.ButtonRow({
    pop.toggleButton("detail_panel"),
    { label = "  Save  ", style = "active", onClick = save },
})

-- The popout itself, in another part of the layout
pop.popout("detail_panel", {
    title = "Details",
    style = "panel",
    content = function()
        ImGui.Text("Detail content")
    end,
})
```

### Inside a Splitter Toggle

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

-- pop.isDocked("my_panel") gives the same answer anywhere else in your UI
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
        ImGui.Text("No title, content starts at the top.")
        controls.ButtonRow({ pop.toggleButton("compact") })
    end,
})
```

### Side Handle

A grip down the left, content beside it.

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

Just a grip and the content.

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
