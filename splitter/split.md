# Two-Panel Splits

Two panels side by side or stacked, with a bar to drag between them. Double-click the bar to collapse one side.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local split = wu.Splitter

-- Sidebar on the left, content on the right
split.horizontal("sidebar", function()
    for i, item in ipairs(menuItems) do
        if ImGui.Selectable(item.label, selected == i) then
            selected = i
        end
    end
end, function()
    menuItems[selected].draw()
end, { defaultPct = 0.25, minPct = 0.15, maxPct = 0.4 })
```

---

## `horizontal(id, leftFn, rightFn, opts?)`

Left and right panels with a bar between them.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique splitter id |
| leftFn | function\|nil | - | Draws the left panel |
| rightFn | function\|nil | - | Draws the right panel |
| opts.defaultPct | number | 0.5 | Starting position (0-1) |
| opts.minPct | number | 0.1 | Smallest the left panel can get |
| opts.maxPct | number | 0.9 | Biggest the left panel can get |
| opts.grabWidth | number | ItemSpacing.x | Bar width in pixels |
| opts.perDirection | boolean | false | Keep a separate position for when the same id is drawn by `vertical` |

**Returns:** `number`, the current split fraction (0-1)

**Alias:** `split.h(...)`

With `perDirection`, a layout that switches between `horizontal` and `vertical` under one id comes back to whatever position the user left in each. `getSplitPct`, `setSplitPct` and `reset` by that id act on whichever direction drew last, and `splitter.destroy(id)` clears both.

## `vertical(id, topFn, bottomFn, opts?)`

Top and bottom panels with a bar between them.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique splitter id |
| topFn | function\|nil | - | Draws the top panel |
| bottomFn | function\|nil | - | Draws the bottom panel |
| opts.defaultPct | number | 0.5 | Starting position (0-1) |
| opts.minPct | number | 0.1 | Smallest the top panel can get |
| opts.maxPct | number | 0.9 | Biggest the top panel can get |
| opts.grabWidth | number | ItemSpacing.x | Bar height in pixels |
| opts.perDirection | boolean | false | Keep a separate position for when the same id is drawn by `horizontal` |

**Returns:** `number`, the current split fraction (0-1)

**Alias:** `split.v(...)`

## Option Lifetime

`defaultPct`, `minPct` and `maxPct` are only read on the first call for an `id`. Passing different values later does nothing. `grabWidth` and `perDirection` are read every frame.

To move the bar from code, use `setSplitPct(id, pct)`. To change `minPct` or `maxPct`, call `splitter.destroy(id)` and the next frame builds the state again with the new opts.

Two more things to know:

- Two-panel splits don't take an `elementId`, so tutorials can't point at their bars. Multi-splitter dividers and toggle bars can.
- Two-panel splits aren't saved. The position starts at `defaultPct` every session. If you need it saved, use a two-panel `multi()`.

## State Functions

### `getSplitPct(id)`

The current split fraction.

**Returns:** `number|nil`, 0-1, or nil if the splitter hasn't drawn yet

### `setSplitPct(id, pct)`

Moves the bar. The value is clamped to the splitter's `minPct` and `maxPct`, and a collapsed bar stops being collapsed. Call it before the first draw and the splitter starts there.

### `reset(id)`

Puts the bar back at `defaultPct` and cancels any collapse.

## Examples

### Sidebar + Content

```lua
split.horizontal("sidebar", function()
    for i, item in ipairs(menuItems) do
        if ImGui.Selectable(item.label, selected == i) then
            selected = i
        end
    end
end, function()
    menuItems[selected].draw()
end, { defaultPct = 0.25, minPct = 0.15, maxPct = 0.4 })
```

### Nested Splitters

```lua
-- Stacked outer split with a side-by-side split in the top half
split.vertical("outer", function()
    split.horizontal("inner", function()
        ImGui.Text("Top-Left")
    end, function()
        ImGui.Text("Top-Right")
    end)
end, function()
    ImGui.Text("Bottom")
end, { defaultPct = 0.6 })
```
