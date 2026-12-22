# Lists

A scrollable list that calls your function once per row. It tracks which row is hovered, can dim everything but one row, scrolls to a row on request, and does drag-to-reorder, selectable cards, content between rows and skipping off-screen rows.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local lists = wu.Lists

local items = { "Alpha", "Beta", "Gamma" }
local state = {}

lists.render(items, function(item, index, state)
    ImGui.Text(item)
end, state)
```

Keep `state` around between frames. It's where the list keeps hover, drag and height data.

## API Reference

### `render(items, renderer, state, opts?)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| items | table\|nil | - | Array of items. nil or empty shows the placeholder |
| renderer | function | - | `function(item, index, state)`, called for each drawn row |
| state | table | - | Your state table, the same one every frame |
| opts | table\|nil | `{}` | Options, see below |

**Returns:** nothing. You get results through `state` and the `onReorder`, `onActiveChange` and `onSelect` callbacks.

If `renderer` or `state` is nil it prints a warning to the CET console, once per list id, and draws nothing.

### opts Table

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| id | string | `"##list"` | ImGui child ID |
| height | number\|`"fill"` | `"fill"` | Fixed height in pixels, or `"fill"` for the rest of the window |
| footerHeight | number | 0 | Space to leave below the list. Fill mode only |
| bg | table\|false\|nil | see below | Background `{r,g,b,a}` |
| placeholder | string | `"No items"` | Shown when the list is empty |
| dimAlpha | number | 0.4 | Alpha for every row except `state.focusIndex` |
| itemHeight | number\|nil | nil | Row height for ImGui's list clipper. nil means no clipper |
| showCount | boolean | false | Show the item count above the list |
| countFormat | string | `"%d items"` | Format for the count |
| reorderable | boolean | false | Add a drag grip to each row for reordering |
| onReorder | function\|nil | nil | `function(fromIndex, toIndex)`, called after the move |
| dragHandle | string | `"DragHorizontalVariant"` | IconGlyphs name for the grip, or `"dots"` for a drawn six-dot grip as wide as the font |
| handleColor | {r,g,b,a} | `{0.5, 0.5, 0.5, 1}` | Grip colour |
| unhighlightDelay | number | 0.3 | Seconds before `activeIndex` clears after the mouse leaves |
| onActiveChange | function\|nil | nil | `function(index\|nil)`, called when `activeIndex` changes |
| hoverDim | boolean | true | Grey out the other rows while one is hovered. `false` turns that off, `activeIndex` still works |
| selectable | boolean | false | Draw each row as a framed card and highlight `state.selectedIndex` |
| onSelect | function\|nil | nil | `function(index)`, called when a row is clicked. Selectable lists only |
| cardColors | table\|nil | nil | `{ bg, border, hoverBorder, selectedBg, selectedBorder }`, each `{r,g,b,a}`. Missing keys keep the default |
| cardPadding | number\|{x, y}\|nil | nil | Space between a card's edge and its row. See [Selectable rows](#selectable-rows) |
| cardRounding | number\|nil | theme frame rounding | Card corner radius |
| virtualize | boolean | false | Skip the renderer for rows out of view. See [Virtualize](#virtualize) |
| between | function\|nil | nil | `function(index, state, contentX)`, drawn between rows. See [Content between rows](#content-between-rows) |
| betweenHeight | number | 65% of the frame height | Minimum height of each gap when `between` is set |
| betweenIndent | boolean | false | Start the gap content where the row's content starts, past the grip |

**`bg` default:** in `"fill"` mode, nil gives the standard panel background and `false` gives none. With a fixed height there's no default, so nil and `false` are both transparent. Pass a colour if you want the same look in both.

**`itemHeight` doesn't mix with `reorderable` or `between`.** The clipper only lays out the rows in view and assumes they're all `itemHeight` tall. Reorder needs a rect for every row, and gaps break the fixed height. With either one set, `itemHeight` is ignored and a message goes to the CET console once. Use `virtualize` instead, it works with both.

### Selectable rows

With `selectable = true` each row gets a card behind it, and the row in `state.selectedIndex` is drawn green.

- Clicking the row's text or empty space calls `onSelect(index)`. The list doesn't set `selectedIndex` for you, so store it in `onSelect`.
- Buttons and other controls in the row keep their own clicks and don't select. If the whole row should select, give those buttons the same handler.
- Clicks during a drag-reorder never select.
- The card is drawn before the row, so it uses last frame's row height. A row that changes height catches up a frame later.
- Without `cardPadding` the cards grow into the row spacing, up to 3 px (scaled). With it, the list widens its own window padding to match, so you don't have to.

### Virtualize

`virtualize = true` skips your renderer for rows that are out of view and reserves their last measured height instead. It's for long lists with rows of different heights, where `itemHeight` won't do.

- The first frame draws every row to learn the heights.
- The dragged row and the `scrollTarget` row always draw, because ImGui drops an active item that isn't drawn.
- A row and the gap after it are skipped or drawn together.
- Your renderer only runs for visible rows, so don't rely on it running for every item each frame.

If you set both `itemHeight` and `virtualize`, the clipper wins.

### Content between rows

`between` draws something in the gap after every row except the last: the time between two waypoints, a divider, an "insert here" button. It gets the index of the row above, the list's state, and the screen x where the row's content starts.

```lua
local times = { "1.9 s", "2.2 s", "3.3 s" }
local picked = nil

lists.render(waypoints, drawWaypoint, state, {
    selectable = true,
    reorderable = true,
    betweenIndent = true,
    between = function(i)
        local h = ImGui.GetFontSize() + wu.Controls.Scaled(4)
        if wu.Controls.Button(times[i] .. "##stretch", picked == i and "active" or "inactive", 0, h) then
            picked = i
        end
    end,
    onSelect = function(i) state.selectedIndex = i end,
})
```

- It sits outside the row and the card, with its own ID scope, so its buttons never clash with the row's.
- It's never part of a row. Clicking it doesn't select, and reordering leaves it where it is: the gap after row 2 stays after whichever row is second.
- Shorter content is padded to `betweenHeight`, and an empty callback still leaves the gap, so every gap is the same height unless something in it is taller.
- It starts at the list's left edge. `betweenIndent = true` moves it past the grip. To line something up under part of the row, use `contentX` instead of working out the grip's width.
- Size things in it from the font (`ImGui.GetFontSize()`), not fixed pixels. An 18 px button clips its label at big UI scales.
- Build labels and button defs once, outside the callback. The example builds its label every frame to stay short.

### State Table

Create a plain table once and pass it every frame. The list only changes its fields, never the table itself, and it doesn't touch fields it doesn't know, so you can keep your own data on it.

**You set, the list reads:**

| Field | Type | Description |
|-------|------|-------------|
| focusIndex | number\|nil | Row to keep at full alpha while the rest dim to `dimAlpha`. Clamped into range, never set by the list |
| scrollTarget | number\|nil | Row to scroll into view. Cleared once the scroll happens, or right away if it's out of range |
| selectedIndex | number\|nil | Row drawn as selected on a `selectable` list. Cleared if it's out of range |

`focusIndex`, `selectedIndex` and `scrollTarget` are only checked on a list with items. An empty list leaves them alone.

With `itemHeight`, every row is the same height, so the list knows where the target sits and scrolls straight there, even when the clipper isn't drawing it.

**The list sets, you read:**

| Field | Type | Description |
|-------|------|-------------|
| hoveredIndex | number\|nil | Row under the mouse this frame. nil on an empty list |
| activeIndex | number\|nil | Highlighted row, from hover or a mouse press inside it. Clears `unhighlightDelay` seconds after the mouse leaves |
| _hoverExitTime | number\|nil | Unhighlight timer. Leave it alone |
| _dragdrop | table\|nil | Drag state, made when `reorderable` is on. Leave it alone |
| _rowHeights | table\|nil | Last height of each row, for cards and `virtualize`. Leave it alone |
| _betweenHeights | table\|nil | The same for the gaps. Leave it alone |

You can write `activeIndex` yourself, but the next hover update overwrites it, so treat it as read-only.

### Active Index Tracking

Hovering any part of a row, grip included, sets `activeIndex` straight away. When the mouse leaves, a timer starts (0.3 s by default). Coming back to a row, or pressing inside one, resets it.

While a row is active, the others get `styles.PushDragDisabled()` so the active one stands out. Set `hoverDim = false` to turn that off. Lists that show their own selection usually want it off, since a greyed-out selected row looks unselected.

Hover is worked out from the row's rect, not `IsItemHovered()`, so it still works while a drag or button inside the row holds ImGui's hover.

If your renderer pushes its own colours, skip them on inactive rows so the disabled look shows through:

```lua
local isDisabled = state.activeIndex ~= nil and state.activeIndex ~= index
if not isDisabled then styles.PushDragColor(color) end
ImGui.DragFloat(...)
if not isDisabled then styles.PopDragColor() end
```

### Renderer Callback

```lua
function renderer(item, index, state)
    -- item: the value from items, index: 1-based, state: your state table
end
```

A row can remove itself from `items` in its renderer. The row after it is skipped for that frame.

The list wraps each call in `PushID(index)` and a group, so you don't need your own IDs per row. On a `reorderable` list the grip is drawn before your callback, on the same line.

### Label-to-Value Display

`controls.DragFloatRow` and `controls.DragIntRow` with `label` set on their drags show the label when idle and the number on hover. They work the same in a list row:

- Hold Ctrl to show every value at once.
- Hold Shift to drag slower for fine changes.

## Examples

### Basic List

```lua
local items = { "One", "Two", "Three" }
local state = {}

lists.render(items, function(item, index, state)
    ImGui.Text(index .. ". " .. item)
end, state)
```

### Focus Tracking with Dimming

```lua
local items = { "Alpha", "Beta", "Gamma" }
local state = {}

lists.render(items, function(item, index, state)
    if ImGui.Selectable(item, state.focusIndex == index, 0, 0, 0) then
        state.focusIndex = index
    end
end, state, { dimAlpha = 0.3 })
```

### Hover Highlighting with Disabled Styling

```lua
local styles = wu.Styles
local items = { {x=0, y=0, z=0}, {x=1, y=2, z=3} }
local state = {}

lists.render(items, function(item, index, state)
    local isDisabled = state.activeIndex ~= nil and state.activeIndex ~= index

    if not isDisabled then styles.PushDragColor(styles.dragColors.x) end
    ImGui.SetNextItemWidth(100)
    local nx, xC = ImGui.DragFloat("##x", item.x, 0.1, -999, 999, "%.2f")
    if not isDisabled then styles.PopDragColor() end
    if xC then item.x = nx end
end, state, {
    onActiveChange = function(idx)
        -- e.g. highlight the matching 3D marker
    end,
})
```

### Auto-Scroll

```lua
local items = {}
for i = 1, 100 do items[i] = "Item " .. i end
local state = {}

if ImGui.Button("Scroll to #50") then
    state.scrollTarget = 50
end

lists.render(items, function(item, index, state)
    ImGui.Text(item)
end, state)
```

### Clipper for Large Lists

```lua
local items = {}
for i = 1, 1000 do items[i] = "Row " .. i end
local state = {}

lists.render(items, function(item, index, state)
    ImGui.Text(item)
end, state, { itemHeight = 24 })
```

`itemHeight` has to match the real row height, since the clipper uses it to decide which rows exist.

### Drag-Drop Reorder

```lua
local items = { "First", "Second", "Third" }
local state = {}

lists.render(items, function(item, index, state)
    ImGui.Text(item)
end, state, {
    reorderable = true,
    onReorder = function(from, to)
        print("Moved from " .. from .. " to " .. to)
    end,
})
```

The list moves the entry in `items` itself before calling `onReorder`, so use the callback to save, not to move it again.

### Empty State

```lua
lists.render({}, function() end, {}, {
    placeholder = "No saved positions. Click 'Add' to create one.",
})
```

An empty list clears `activeIndex` (calling `onActiveChange(nil)` if it was set) and draws the placeholder. `showCount` is skipped, so you never see "0 items".
