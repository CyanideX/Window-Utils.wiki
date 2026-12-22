# Layout Controls

Rows and columns of child windows, regions that fill the rest of the window, and panels.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls

-- Fixed sidebar, content takes the rest
c.Row("layout", {
    { width = 200, content = drawSidebar },
    { content = drawMainContent },
}, { height = 300 })

-- Scrollable area down to a 30px footer
c.BeginFillChild("scrollArea", { footerHeight = 30 })
-- scrollable content here
c.EndFillChild("scrollArea")

-- Styled panel
c.Panel("info", function()
    ImGui.Text("Panel content")
end, { height = "auto" })
```

---

## `Row(id, defs, opts?)`

A row of child windows across the available width. Cells sit closer together than normal ImGui spacing unless you ask for `normalSpacing`.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique row ID |
| defs | table | - | Array of cell definitions |
| opts.height | number\|nil | 0 | Row height. 0 is ImGui's "rest of the window", so pass a height unless the row is the last thing drawn |
| opts.gap | number\|nil | ItemSpacing.y | Gap between cells |
| opts.normalSpacing | boolean | false | Default the gap to ItemSpacing.x instead |

**Cell fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| content | function | - | Draws the cell |
| name | string\|nil | nil | Gives the cell its own row in the [Performance window](profiler) |
| width | number\|nil | nil | Fixed width in pixels |
| cols | number\|nil | nil | Width from the 12-column grid (`ColWidth`) |
| flex | number\|nil | 1 | Share of the space left over |
| border | boolean | false | Child border |
| flags | number | 0 | Extra ImGui window flags |
| bg | table\|nil | nil | Background `{r,g,b,a}` |

`width` beats `cols`, and `cols` beats `flex`. Empty or nil `defs` draws nothing.

```lua
c.Row("layout", {
    { width = 200, content = drawSidebar },
    { content = drawMainContent },
}, { height = 300 })
```

## `MultiRow(id, rows, defs, opts?)`

Like `Row`, but the height is a number of control rows, and each cell either spans the full height or stacks several controls. Good for a tall button next to a couple of normal ones.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique row ID |
| rows | number | - | How many control rows tall the region is |
| defs | table | - | Array of cell definitions |
| opts.gap | number\|nil | ItemSpacing.y | Gap between cells |
| opts.normalSpacing | boolean | false | Default the gap to ItemSpacing.x instead |

The region is `rows * (frameHeight + ItemSpacing.y)` tall.

**Cell fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| width | number\|nil | nil | Fixed width in pixels |
| cols | number\|nil | nil | Width from the 12-column grid |
| flex | number\|nil | 1 | Share of the space left over |
| span | boolean\|nil | nil | One child at full height, draws `content` |
| rows | table\|nil | nil | Array of functions, each in its own stacked child |
| content | function\|nil | nil | One function at full height |
| name | string\|nil | nil | Gives the cell its own row in the [Performance window](profiler) |
| bg | table\|nil | nil | Background `{r,g,b,a}` |
| border | boolean | false | Child border |
| flags | number | 0 | Extra ImGui window flags |

Which kind of cell you get, first match wins:

1. `span == true`: one full-height child calling `content()`
2. `rows` is a non-empty array: each function gets its own stacked child
3. `content` is set: one full-height child
4. Nothing: an empty child

`span` is checked with `== true`, so `span = 1` doesn't count. If a cell has both `span` and `rows`, `span` wins and `rows` is ignored without a warning.

Stacked rows are `floor((height - (N - 1) * ItemSpacing.y) / N)` tall each, where N is the number of functions and `height` is the space inside the cell. That's the region height, minus the padding if the cell has a border.

Empty or nil `defs` draws nothing. A `rows` that isn't a number of at least 1 draws nothing and logs `[WindowUtils] MultiRow '<id>': invalid rows`, once per id.

### Examples

**Tall button beside two stacked ones:**

```lua
c.MultiRow("demo", 2, {
    { cols = 3, span = true, content = function()
        local _, h = ImGui.GetContentRegionAvail()
        c.Button("Tall", "active", -1, h)
    end },
    { rows = {
        function() c.Button("Top", "inactive", -1) end,
        function() c.Button("Bottom", "inactive", -1) end,
    } },
})
```

**Three stacked rows:**

```lua
c.MultiRow("stack", 3, {
    { rows = {
        function() c.Button("Row 1", "inactive", -1) end,
        function() c.Button("Row 2", "inactive", -1) end,
        function() c.Button("Row 3", "inactive", -1) end,
    } },
})
```

**Mixed flex widths:**

```lua
c.MultiRow("mixed", 2, {
    { flex = 1, span = true, content = function()
        local _, h = ImGui.GetContentRegionAvail()
        c.Button("Span", "active", -1, h)
    end },
    { flex = 2, rows = {
        function() c.Button("A", "inactive", -1) end,
        function() c.Button("B", "inactive", -1) end,
    } },
    { flex = 1, content = function()
        c.Button("Single", "inactive", -1)
    end },
})
```

**Background and border:**

```lua
c.MultiRow("styled", 2, {
    { bg = { 0.2, 0.4, 0.8, 0.15 }, border = true, span = true, content = function()
        local _, h = ImGui.GetContentRegionAvail()
        c.Button("Highlighted", "active", -1, h)
    end },
    { rows = {
        function() c.Button("Normal 1", "inactive", -1) end,
        function() c.Button("Normal 2", "inactive", -1) end,
    } },
})
```

**A grid inside stacked rows.** Each stacked row is the only thing in its child, so a `Row` in there can leave its height at 0:

```lua
c.MultiRow("grid", 3, {
    { rows = {
        function()
            c.Row("r1", {
                { cols = 3, content = function() c.Button("1", "inactive", -1) end },
                { cols = 6, content = function() c.Button("2-wide", "active", -1) end },
                { cols = 3, content = function() c.Button("1", "inactive", -1) end },
            })
        end,
        function()
            c.Row("r2", {
                { content = function() c.Button("Left", "inactive", -1) end },
                { content = function() c.Button("Right", "active", -1) end },
            })
        end,
        function()
            val = c.SliderInt("TuneVariant", "slider", val, 0, 100)
        end,
    } },
})
```

## `Column(id, defs, opts?)`

A column of child windows down the available height. Each slot is flex, a fixed height, or sized to its content.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique column ID |
| defs | table | - | Array of slot definitions |
| opts.gap | number\|nil | ItemSpacing.y x 2 | Gap between slots. 0 is flush |

There's no `normalSpacing` here. Column moves the cursor itself rather than pushing ItemSpacing.

**Slot fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| content | function | - | Draws the slot |
| name | string\|nil | nil | Gives the slot its own row in the [Performance window](profiler) |
| flex | number\|nil | 1 | Share of the height left over |
| height | number\|nil | nil | Fixed height. Adds `NoScrollbar` |
| auto | boolean\|nil | nil | Sized to its content, no child window |
| border | boolean | false | Child border. Ignored on `auto` slots |
| flags | number | 0 | Extra ImGui window flags. Ignored on `auto` slots |
| bg | table\|nil | nil | Background `{r,g,b,a}`. Ignored on `auto` slots |

### auto slots

An `auto` slot calls `content()` straight into the parent, no `BeginChild` around it. So:

- `bg`, `border` and `flags` do nothing. Wrap the content in a `Panel` if you want them.
- Its height comes from last frame's cursor movement. On the first frame it counts as 0, so the flex slots take all the room and it can spill past the bottom for one frame. It settles on the next.
- If it draws nothing it takes no space and no gap, and the slots either side sit one gap apart. Handy for a section that's sometimes empty, like a panel that's been popped out.

Measured heights are kept per column `id` and slot index. When the number of slots changes, only the ones past the new end are dropped, so inserting a slot in the middle hands the old heights to the wrong slots for a frame. Keep the slot count steady where you can.

```lua
c.Column("page", {
    { flex = 1, content = drawTopPanel },
    { flex = 1, content = drawBottomPanel },
    { auto = true, content = function()
        if c.Button("Reset", "inactive") then reset() end
    end },
})
```

## `BeginFillChild(id, opts?)`

A child that takes the rest of the window's height, minus an optional footer.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Child ID. `##` is added if it's missing |
| opts.footerHeight | number | 0 | Space kept free at the bottom. When it's above 0, one ItemSpacing.y is kept too, read at the call, so spacing you've pushed counts |
| opts.border | boolean | false | Child border |
| opts.flags | number | 0 | Extra ImGui window flags. `AlwaysUseWindowPadding` is always on |
| opts.bg | table\|false\|nil | panel blue | Background `{r,g,b,a}`. Leave it out for the standard panel tint, `false` for none |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID, reported by `EndFillChild` |

**Returns:** `boolean` - whether the child is visible (not clipped or collapsed)

The child is `available height - footerHeight - spacing` tall, never less than 1px.

## `EndFillChild(id)`

Closes the child. Pass the same `id` you gave `BeginFillChild` so the right background, scrollbar style and bounds report get closed.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | ID passed to `BeginFillChild` |

### Always call EndFillChild

`BeginFillChild` returns whether the child is visible, not whether it opened. The child and the styles around it are pushed either way, so call `EndFillChild` on every path. Skip it and the ImGui stack is left unbalanced, and the window misrenders or crashes.

```lua
-- Right: End always runs
c.BeginFillChild("scrollArea", { footerHeight = 30 })
-- content
c.EndFillChild("scrollArea")

-- Wrong: a clipped region skips End and breaks the ImGui stack
if c.BeginFillChild("scrollArea") then
    -- content
    c.EndFillChild("scrollArea")
end
```

Use the return value to skip expensive content that's off screen. Skip the content, never the `End`:

```lua
local visible = c.BeginFillChild("scrollArea", { footerHeight = 30 })
if visible then
    drawExpensiveList()
end
c.EndFillChild("scrollArea")
```

`EndFillChild(nil)` still ends the child and pops the scrollbar style, and logs `[WindowUtils] EndFillChild: nil id` once. It can't pop the background colour though, so always pass the id.

A footer under a fill child:

```lua
c.BeginFillChild("scrollArea", { footerHeight = 30, bg = { 0.1, 0.1, 0.1, 0.5 } })
-- scrollable content
c.EndFillChild("scrollArea")
ImGui.Button("Footer Button", c.RemainingWidth(), 30)
```

## `Panel(id, contentFn, opts?)`

A child window with the panel background and window padding always on. Simpler than `BeginFillChild`/`EndFillChild` when the region doesn't need to stretch.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Child ID. `##` is added if it's missing |
| contentFn | function\|nil | nil | Draws the panel content |
| opts.bg | table\|false | panel blue | Background `{r,g,b,a}`, or `false` for none |
| opts.border | boolean | false | Border. Has to be `true`, not just truthy |
| opts.borderOnHover | boolean | false | Border only while hovered |
| opts.width | number | 0 | Width. 0 fills the available width |
| opts.height | number\|"auto" | 0 | Height. 0 fills the rest of the window, `"auto"` uses the content height measured last frame |
| opts.flags | number | 0 | Extra ImGui window flags. `AlwaysUseWindowPadding` is always on |
| opts.resizable | boolean | false | Adds a drag handle under the panel for resizing its height |
| opts.minHeight | number | 50 | Smallest height when resizable |
| opts.maxHeight | number | 2000 | Largest height when resizable |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

`resizable` and `height = "auto"` don't mix. With `resizable` the height comes from the drag, starting at `opts.height` if that's a positive number and 200 otherwise. `minHeight` and `maxHeight` always apply, to the starting height too. The dragged height lasts for the session per panel `id`. It isn't saved.

A `height = "auto"` panel is 100px on its first frame, before it has a measurement.

The background only covers the panel itself. Child windows you open inside it don't inherit it.

```lua
c.Panel("info", function()
    ImGui.Text("Panel content")
end, { height = "auto" })

c.Panel("interactive", function()
    ImGui.Text("Hover me")
end, { borderOnHover = true, height = "auto" })

c.Panel("fixed", drawContent, { width = 300, height = 200 })
```

### `getPanelAutoHeight(id)`

The content height a `height = "auto"` panel measured last frame.

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | The id exactly as you passed it to `Panel` |

**Returns:** `number|nil` - height in pixels, or nil if that panel hasn't drawn yet or doesn't use `height = "auto"`

## `PanelGroup(id, contentFn, opts?)`

A padded panel that scrolls with its parent instead of getting its own scroll area. Inside it, `GetContentRegionAvail()` reports the padded width, so buttons and rows size to the panel. The background and border are drawn behind it with rounded corners.

Use it over `Panel` when the panel should be part of the parent's scroll. Height always fits the content.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique id |
| contentFn | function\|nil | nil | Draws the panel content |
| opts.bg | table\|false | panel blue | Background `{r,g,b,a}`, or `false` for none |
| opts.border | boolean | false | Border. Has to be `true`, not just truthy |
| opts.borderOnHover | boolean | false | Border only while the mouse is over the panel |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

The height comes from last frame's content, so the first frame draws next to nothing (1 px). The inner child has `NoScrollbar` and `NoScrollWithMouse`, so anything taller than it gets clipped, not scrolled. Use `Panel` when the region needs its own scrollbar.

```lua
c.PanelGroup("info", function()
    ImGui.Text("This panel scrolls with its parent")
    ImGui.Text("No nested scroll area")
end)

c.PanelGroup("hover_panel", function()
    ImGui.Text("Hover to see border")
end, { borderOnHover = true })
```
