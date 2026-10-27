# Splitter

Draggable dividers for two-panel layouts, layouts with any number of panels, and panels that collapse out of the way.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local split = wu.Splitter

-- Two panels side by side
split.horizontal("myPanels", function()
    ImGui.Text("Left side")
end, function()
    ImGui.Text("Right side")
end, { defaultPct = 0.3 })

-- Three panels with weighted sizes
split.multi("layout", {
    { width = 200, content = drawSidebar },
    { content = drawMain },
    { width = "25%", content = drawProps },
}, { direction = "horizontal" })

-- A panel that collapses
split.toggle("toolbar", {
    { content = drawToolbar },
    { content = drawCanvas },
}, { side = "left", size = 200 })
```

## Sub-File Index

| File | Contents |
|------|----------|
| [split](split) | Two-panel splits: horizontal, vertical, getSplitPct, setSplitPct, reset |
| [multi](multi) | Multi-panel: multi, panel fields, edge toggles, saving, resetMulti, getMultiBreakpoints |
| [toggle](toggle) | Toggle panels: toggle, its opts, state functions, getMinSize, getExpandConstraint, getExpandSizePx, getSavedToggle, registerToggle, destroy |

> **Most options are read once.** For `horizontal`, `vertical`, `multi` and `toggle`, most `opts` fields are taken when the state for an `id` is first created and ignored after that. A few are read every frame. Each page has an "Option Lifetime" section saying which is which. Check it before you try to drive a splitter by changing its opts at runtime.

## Aliases

| Full Name | Alias |
|-----------|-------|
| `splitter.horizontal(...)` | `splitter.h(...)` |
| `splitter.vertical(...)` | `splitter.v(...)` |
| `splitter.multi(...)` | `splitter.m(...)` |
| `splitter.toggle(...)` | `splitter.t(...)` |

## Interaction

### Grab Bar

The divider shows what it's doing through colour and cursor:
- **Idle:** no background, grey icon
- **Hover:** soft blue background, white icon, resize cursor
- **Dragging:** green background, white icon, resize cursor

The icon is `IconGlyphs.DragVertical` on side-by-side splits and `IconGlyphs.DragHorizontal` on stacked ones. Without IconGlyphs it falls back to `||` and `==`.

### Double-Click Collapse

Double-click a two-panel grab bar to collapse it:
- At 50% or less, it slides to `minPct`
- Above 50%, it slides to `maxPct`
- Double-click again to go back to where it was

Starting a drag cancels the collapse. Multi-panel dividers don't collapse. Use an edge toggle for that.

### Modifier Keys

| Key | Effect |
|-----|--------|
| Ctrl + drag | Snap the divider to 5% steps |
| Shift + drag | Scale the panels on both sides along with it (multi only) |

### Context Menu (Multi-Splitter)

Right-click a multi-splitter divider:
- **Reset Column** or **Reset Row:** puts this splitter's dividers back to their defaults
- **Reset All:** resets every multi-splitter that saves to the same cache file as this one, which normally means this window. Other windows keep theirs
