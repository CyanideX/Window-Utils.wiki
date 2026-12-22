# DragDrop

Drag-to-reorder for ImGui lists. Items stay where they are while you drag, and a line shows where the item will land.

## Minimal Implementation

```lua
local wu = GetMod("WindowUtils")
local dd = wu.DragDrop

local items = { "First", "Second", "Third" }

dd.list("myList", items, function(item, index)
    ImGui.Button(item, ImGui.GetContentRegionAvail(), 0)
end)
```

## Basics

### `list(id, items, renderFn, onReorder?, opts?)`

Draws a reorderable list. It keeps the drag state and reorders `items` for you.

```lua
dd.list("myList", items, function(item, index)
    ImGui.Button(item.name, ImGui.GetContentRegionAvail(), 0)
end, function(from, to)
    print("Moved " .. from .. " to " .. to)
end)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| id | string | Unique list id |
| items | table | Array that gets reordered in place on drop |
| renderFn | function | `function(item, index)`, draws one item |
| onReorder | function\|nil | `function(fromIndex, toIndex)`, called after a reorder |
| opts | table\|nil | Options (see below) |

Returns nothing. Draws nothing when `items` is nil or empty. All opts are read every frame. `renderFn` can remove its own item, for a delete button say. The next row then waits a frame to draw.

The item being dragged is drawn faded (see `dragAlpha`).

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| direction | string | "vertical" | `"horizontal"` or `"vertical"` |
| color | table | {0.0, 1.0, 0.7, 1.0} | Indicator colour `{r,g,b,a}` |
| thickness | number | 8 | Indicator thickness in pixels |
| rounding | number | 16 | Corner rounding in pixels. Above 0 the indicator is a rounded bar |
| spacing | number | ItemSpacing.y (horizontal) / 4 (vertical) | Horizontal: the gap between items. Both: how far past the first or last item the indicator sits |
| padding | number | 0 | How far the indicator sticks out past the items, in pixels |
| dragAlpha | number | 0.4 | Opacity of the item being dragged (0 hides it, 1 doesn't fade it) |
| showHandle | boolean | false | Draw a drag handle before each item |
| handleIcon | string | "DragVertical" | IconGlyphs name for the handle. Anything that isn't one is used as the glyph itself |
| handleColor | table | {0.5, 0.5, 0.5, 1.0} | Handle colour `{r,g,b,a}` |

### With Drag Handle

```lua
dd.list("handleList", items, function(item, index)
    ImGui.Button(item.name, ImGui.GetContentRegionAvail(), 0)
end, onReorder, {
    showHandle = true,
    handleColor = { 0.2, 0.8, 0.5, 0.7 },
    color = { 0.0, 1.0, 0.7, 1.0 },
    thickness = 3,
    rounding = 2,
})
```

With a handle, the drag starts from the handle, so `renderFn` can draw anything.

### Horizontal Layout

```lua
local controls = wu.Controls

dd.list("buttons", items, function(item, index)
    controls.Button("  " .. item .. "  ", "inactive")
end, onReorder, {
    direction = "horizontal",
})
```

The list puts `SameLine()` between items itself. Don't add one in `renderFn`.

## Advanced Usage

For when you want to run the drag yourself.

### Manual Control Flow

```lua
local state = dd.createState()
local items = { "Alpha", "Beta", "Gamma" }

-- Each frame:
dd.beginFrame(state)

for i = 1, #items do
    ImGui.BeginGroup()
    ImGui.Button(items[i])
    dd.checkDragSource(state, i)
    ImGui.EndGroup()
    dd.collectRect(state, i)
end

dd.update(state, items, {
    direction = "vertical",
    color = { 1.0, 0.5, 0.0, 1.0 },
    thickness = 3,
    rounding = 4,
    onReorder = function(from, to)
        print("Reordered!")
    end,
})
```

### `createState()`

A new drag state.

### `beginFrame(state)`

Clears last frame's item positions. Call it every frame, before drawing the items. If the list stops being drawn mid-drag (the overlay closed, the tab changed), this drops the drag instead of letting it land wherever the mouse is when the list comes back.

### `collectRect(state, index)`

Records where the last ImGui item (or group) is on screen. Call it after each item. It doesn't start drags, `checkDragSource` does that.

Call it for every index from 1 to your item count, every frame, without gaps. `update` goes through every index up to the highest one it's seen, so a skipped index means a stale position, or an error if that index was never recorded. That rules out clipping or skipping items in a reorderable list.

### `collectRectFrom(state, index, minX, minY, sizeX, sizeY)`

Same as `collectRect`, for when you already have the item's screen position and size.

### `checkDragSource(state, index)`

Starts a drag if the last ImGui item is held and being dragged. Call it right after the item that should start the drag (a Button, InvisibleButton and so on), before anything else is drawn. In the example that's inside the group, since after `EndGroup` the last item is the group.

### `update(state, items, opts?)`

Works out where the item would land, draws the indicator, and reorders `items` in place when the mouse is released. It returns straight away when nothing is being dragged, so calling it every frame is fine.

If the drop would leave the item where it started (just above or just below itself), no indicator is drawn and releasing there does nothing, `onReorder` included. A drag also ends quietly if `items` got too short for the item being dragged.

**Returns:** `boolean`, true on the frame a reorder happened.

Takes the same options as `list()`, plus:

| Option | Type | Description |
|--------|------|-------------|
| onReorder | function\|nil | Called after a reorder, in place of `list()`'s separate argument |

### `isDragging(state)`

True while a drag is on, and for a frame after it ends. Use it to ignore the click that ends a drag.

**Returns:** `boolean`

### `reorderArray(array, fromIndex, toIndex)`

Moves one element of an array to another index, in place. Returns nothing. Does nothing when either index is out of range or they're the same.

### `destroy(id)`

Drops the stored state for a `list()` id. Call it when you remove lists you create on the fly.

## Other Information

The indicator is drawn on the foreground draw list, so it shows on top of everything. With `rounding` above 0 it's a rounded bar instead of a plain line.

Without a handle, the drag is picked up from the last item `renderFn` draws, so make that something that stays active while held, like a Button or InvisibleButton. If your item is made of other widgets, use `showHandle = true`.
