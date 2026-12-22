# Drag Controls

Drags use `ImGui.DragFloat`/`ImGui.DragInt` instead of a slider: drag left or right and the value moves at the speed you set. Hold Shift to slow it down for fine changes.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls
local styles = wu.Styles

-- One float drag
settings.speed = c.DragFloat(
    IconGlyphs.Speedometer, "speed", settings.speed,
    0.0, 10.0, { speed = 0.05, default = 1.0, tooltip = "Drag speed" }
)

-- Three coloured drags on one line
local values, changed = c.DragFloatRow(nil, "pos", {
    { value = pos.x, color = styles.dragColors.x, label = "X", min = -2000, max = 2000 },
    { value = pos.y, color = styles.dragColors.y, label = "Y", min = -2000, max = 2000 },
    { value = pos.z, color = styles.dragColors.z, label = "Z", min = -2000, max = 2000 },
}, { speed = 0.1, state = posRowState })
if changed then pos.x, pos.y, pos.z = values[1], values[2], values[3] end
```

---

## `DragFloat(icon, id, value, min, max, opts?)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| icon | string\|nil | - | Icon glyph or `IconGlyphs` key. nil for none |
| id | string | - | Unique ID |
| value | number | - | Current value |
| min | number | - | Minimum |
| max | number | - | Maximum |
| opts.speed | number | (max-min)/200 | Drag speed |
| opts.format | string | "%.2f" | Display format |
| opts.cols | number\|nil | nil | Width from the 12-column grid. nil fills the rest |
| opts.default | number\|nil | nil | Right-click resets to this |
| opts.tooltip | string\|nil | nil | Tooltip. On the icon if there is one, on the drag if not |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |
| opts.precisionMultiplier | number | 0.1 | How much Shift slows it down. Lower is slower |
| opts.noPrecision | boolean | false | Turn the Shift slow-down off |

**Returns:** `number, boolean` - new value, whether it changed

ImGui already makes Shift drag 10x faster. The drags undo that and apply `precisionMultiplier` instead, so with Shift held the speed is `speed * precisionMultiplier`.

Called directly, the tooltip always shows. Through [bind](bind), it follows the bind's tooltip setting unless `alwaysShowTooltip` is set.

## `DragInt(icon, id, value, min, max, opts?)`

Same as `DragFloat` for whole numbers. Format defaults to `"%d"` and speed to `0.5`.

```lua
settings.quality = c.DragInt(
    IconGlyphs.Counter, "quality", settings.quality,
    1, 100, { tooltip = "Quality level" }
)
```

## `DragFloatRow(icon, id, drags, opts?)`

Several drags, and optionally buttons, text and time-of-day drags, on one line. Each drag can have its own colour, width and label.

| Parameter | Type | Description |
|-----------|------|-------------|
| icon | string\|nil | Icon in front of the row. nil for none |
| id | string | Base ImGui ID. Each element adds its index |
| drags | table | Array of element definitions |
| opts | table\|nil | Row options |

**opts fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| cols | number\|nil | nil | Row width from the 12-column grid |
| speed | number\|nil | (max-min)/200 | Drag speed for every drag |
| min | number\|nil | nil | Minimum for every drag |
| max | number\|nil | nil | Maximum for every drag |
| precisionMultiplier | number\|nil | 0.1 | How much Shift slows it down |
| noPrecision | boolean\|nil | false | Turn the Shift slow-down off |
| tooltip | string\|nil | nil | Tooltip on the row's icon. Always shows |
| spacing | number\|nil | ItemSpacing.x | Gap between elements |
| suppressCtrlReveal | boolean\|nil | false | Stop Ctrl showing the values of every labelled element |
| mode | string\|nil | "absolute" | `"absolute"` (value in, value out) or `"delta"` (0 in, change out) |
| onChange | function\|nil | nil | `(index, newValue, key)` when a drag changes. `index` counts drag and time elements only |
| onReset | function\|nil | nil | `(index, key)` on right-click in delta mode |
| disabled | boolean\|string\|nil | nil | `true`, `"dimmed"` or `"dimmedColor"`, see [Disabled styles](#disabled-styles) |
| state | table\|nil | nil | A table you keep for this row. Turns on hover reveal, delta tracking and `onRelease`, and stops per-frame allocation |
| id | string\|nil | nil | [Bind](bind) rows only: tells apart two bound rows whose first key is the same |

With no `speed` anywhere, a drag moves at `(max-min)/200`. If either end is open (no `min` or no `max`) there's no range to go by, so it moves at 0.1 instead.

**Returns:** `table, boolean` - one value per drag or time element (buttons and text skipped), whether any changed

### Drag_Definition fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| type | string\|nil | nil | Leave it out (or `"drag"`) for the row's own type. `"int"` makes this one a `DragInt` |
| value | number | 0 | Current value. Ignored in delta mode |
| min | number\|nil | opts.min | Minimum. With neither set, no limit |
| max | number\|nil | opts.max | Maximum. With neither set, no limit |
| color | string\|table\|nil | nil | Base colour: a `styles.colors` name or `{r,g,b,a}`, see [Color theming](#color-theming) |
| format | string\|nil | "%.2f" | Display format. `"%d"` for `type = "int"` and in `DragIntRow` |
| label | string\|nil | nil | Shown instead of the value until you hover, drag or hold Ctrl |
| tooltip | string\|nil | nil | Hover tooltip |
| default | number\|nil | nil | Right-click resets to this. In delta mode right-click calls `onReset` instead, but `default` still has to be set |
| speed | number\|nil | opts.speed | Drag speed for this one |
| key | any\|nil | nil | Handed back to `onChange`/`onReset`. Bound rows set it to the data key |
| width | number\|nil | nil | Fixed width in pixels |
| widthPercent | number\|nil | nil | Width as a percentage of the screen width (5 is 5%) |
| widthFrom | string\|nil | nil | Width of a `groupId`, from the last time it drew. Skipped until that group has drawn once |
| fitText | string\|nil | nil | Width of this sample text plus padding, like `"0:00.0"`. Lines a column up across rows whatever each row shows |
| fitLabel | boolean\|nil | nil | Width of `label` plus padding. Ignored without a `label` |
| weight | number\|nil | 1 | Share of the width left over. Ignored when any width field above is set |
| disabled | boolean\|string\|nil | nil | Overrides `opts.disabled` for this one |
| onChange | function\|nil | nil | `(newValue, key)`. Used instead of `opts.onChange` |
| onReset | function\|nil | nil | `(key)`. Used instead of `opts.onReset` |
| groupId | string\|nil | nil | Adds this element's width to a group, read back with `widthFrom` or `getButtonGroupWidth` |
| progressFrom | string\|nil | nil | Turns into a progress bar while that hold button is held |
| progressStyle | string\|nil | "danger" | Style for that bar |
| mode | string\|nil | nil | `"delta"` for just this one |
| elementId | string\|nil | nil | Tutorial/bounds target ID |

The first width field that's set wins, in this order: `width`, `widthFrom`, `widthPercent`, `fitText`, `fitLabel`, then `weight`.

Neighbouring elements with the same `progressFrom` merge into one bar across their combined width. A button ends the run.

`label` is used as the display format, so a `%` in it needs to be `%%`.

### Button_Definition fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| type | string | required | `"button"` |
| icon | string\|nil | nil | Icon glyph or `IconGlyphs` key. Shown instead of `label` |
| label | string\|nil | nil | Button text |
| hoverLabel | string\|nil | nil | Text shown while hovered or with Ctrl. Hover needs `opts.state` |
| style | string | "inactive" | Button style. `"transparent"` also skips the row's disabled look, so invisible spacers stay invisible |
| tooltip | string\|nil | nil | Hover tooltip |
| onClick | function\|nil | nil | `(index)`, where `index` is the element's place in `drags`. On a hold button it fires when the hold completes |
| holdDuration | number\|nil | nil | Makes it a [HoldButton](holdbuttons) with this hold time |
| progressDisplay | string\|nil | nil | Passed to HoldButton (`"overlay"` there by default) |
| progressFrom | string\|nil | nil | Shows that hold button's progress instead of this button |
| progressStyle | string\|nil | "danger" | Style for that bar |
| width | number\|nil | auto | Fixed width. By default it fits the icon or label |
| widthPercent | number\|nil | nil | Width as a percentage of the screen width |
| widthFrom | string\|nil | nil | Width of a `groupId`, from the last time it drew. Skipped until that group has drawn once |
| fitText | string\|nil | nil | Width of this sample text plus padding |
| fitLabel | boolean\|nil | nil | Width of `label` plus padding |
| color | string\|table\|nil | nil | Text colour: a `styles.colors` name (`"greyText"`, `"green"`) or `{r,g,b,a}`. Plain buttons only, not hold or disabled ones |
| weight | number\|nil | nil | Share of the width left over, instead of fitting the text |
| groupId | string\|nil | nil | Adds this element's width to a group |
| disabled | boolean\|string\|nil | nil | Disables it. Falls back to `opts.disabled` |
| id | string\|nil | nil | Hold button ID |
| elementId | string\|nil | nil | Tutorial/bounds target ID |

A disabled button is still drawn as a button in the faded style, so it lights up on hover, but `onClick` is never called.

### Time_Definition fields (`type = "time"`)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| type | string | required | `"time"` |
| value | number | 0 | Seconds since midnight (0-86399) |
| default | number\|nil | nil | Right-click resets to this, in seconds |
| tooltip | string\|nil | nil | Hover tooltip |
| onChange | function\|nil | nil | `(newSeconds, key)`. Used instead of `opts.onChange` |
| onRelease | function\|nil | nil | `(seconds)`. Needs `opts.state`. Fires once when a drag ends, and once when a double-click edit is committed or left |
| key | any\|nil | nil | Handed back to `onChange` |
| color | string\|table\|nil | nil | Base colour, same as a drag |
| disabled | boolean\|string\|nil | nil | Falls back to `opts.disabled` |
| weight | number\|nil | 1 | Share of the width left over |
| width | number\|nil | nil | Fixed width in pixels |
| widthPercent | number\|nil | nil | Width as a percentage of the screen width |
| widthFrom | string\|nil | nil | Width of a `groupId`, from the last time it drew. Skipped until that group has drawn once |
| groupId | string\|nil | nil | Adds this element's width to a group |
| elementId | string\|nil | nil | Tutorial/bounds target ID |

Shows "h:MM AM/PM". Dragging moves it a minute at a time and wraps round midnight. Double-click to type a time, same formats as [TimeDrag](#timedragicon-id-value-opts). `format`, `label`, `min`, `max`, `speed` and `mode` don't apply.

### Text_Definition fields (`type = "text"`)

For text that's only there to be read, like a list row's name, time and value columns. A text cell is drawn straight onto the window instead of being a button, about 2 calls into ImGui where a transparent button takes 11. A row of nothing but text cells is one placeholder item with the text drawn over it. Over a list of 50 rows that's the difference between cheap and costly.

A text cell takes no clicks and has no hover, so a click lands on whatever is under the row. In a `selectable` list that selects the row. Give the cell a `tooltip` and it becomes its own item so the tooltip can show.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| type | string | required | `"text"` |
| label | string\|nil | nil | The text. nil or `""` draws nothing, which makes a spacer |
| color | string\|table\|nil | the style's text colour | `styles.colors` name (`"greyText"`) or `{r,g,b,a}` |
| align | string\|nil | `"left"` | `"left"`, `"center"` or `"right"`. Left and right sit in by the frame padding, centre lands where a button puts its label |
| bg | string\|table\|nil | nil | Fills the cell behind the text, for a tag |
| rounding | number\|nil | the style's frame rounding | Corner rounding of `bg` |
| tooltip | string\|nil | nil | Hover tooltip. Makes the cell an item |
| width, widthPercent, widthFrom, fitText, fitLabel, weight | | | Sized like a button |
| elementId | string\|nil | nil | Tutorial/bounds target ID. Makes the cell an item |

Text too long for its cell is cut short with "...". A cell is as tall as a control, with the text centred in it, so a row of cells lines up with a row of buttons.

```lua
local ROW = {
    { type = "text", label = "4", color = "greyText", fitText = "00", align = "right" },
    { type = "text", label = "Neon turn", fitLabel = true },
    { type = "text", weight = 1 },
    { type = "text", label = "0:07.4", color = "greyText", fitText = "0:00.0", align = "right" },
}
c.DragFloatRow(nil, "wp_row_4", ROW)
```

### Element types

No `type` (or `"drag"`) is a drag, `"int"` a whole-number drag, `"time"` a time-of-day drag, `"button"` a button and `"text"` a text cell. They go left to right on one line. Fixed widths, and buttons and text without a `weight`, come off the available width first. What's left is split by `weight`, and the last weighted element takes the rounding leftovers so the row ends flush.

### Return values

`values` has one entry per drag or time element, in order, buttons and text skipped.

With `opts.state` (or a bound row) you get the same `values` table back every frame, filled in place. Copy out what you need rather than holding on to it.

Without a state table you get a new `values` table each frame, and lose hover reveal, delta tracking and `onRelease`. A row with no drags or time elements, like a row of buttons or text, has nothing to return and hands back one shared empty table instead.

For a row drawn every frame, like a list row, pass `opts.state`. The row then allocates nothing, hold buttons included. Make one state table per row, once, outside your draw function.

### Color theming

A drag's `color` sets its border, and its hover and active backgrounds, all from one `{r,g,b,a}` or `styles.colors` name. The resting background is the same faded blue for every colour. Drags without a `color` get the standard outlined style.

### Disabled styles

- `disabled = true`: faded, and ImGui-disabled so it can't be dragged
- `"dimmed"`: faded at rest, the normal outlined style on hover. Still works
- `"dimmedColor"`: faded at rest, its `color` on hover. Still works. Needs `color`

Set it per element or for the whole row in `opts`.

### Label-to-value

A drag with a `label` shows the label at rest and the number while you hover or drag it. Hover needs a state table: bound rows have one already, unbound rows need `opts.state`.

Holding Ctrl shows the numbers on every labelled element in the row at once, and swaps in `hoverLabel` on buttons. Ctrl does nothing while any ImGui item is active, and `opts.suppressCtrlReveal = true` turns it off for a row.

Elements with `disabled = true` always show their label.

### Examples

```lua
-- posRowState is made once, outside onDraw, so hover reveal works
local values, changed = c.DragFloatRow(nil, "pos", {
    { value = pos.x, color = styles.dragColors.x, label = "X", min = -2000, max = 2000 },
    { value = pos.y, color = styles.dragColors.y, label = "Y", min = -2000, max = 2000 },
    { value = pos.z, color = styles.dragColors.z, label = "Z", min = -2000, max = 2000 },
}, { speed = 0.1, state = posRowState })

-- Buttons in front of the drags
local values, changed = c.DragFloatRow(nil, "posRow", {
    { type = "button", icon = "Upload", tooltip = "Load", onClick = function() loadPos() end },
    { type = "button", icon = "Refresh", tooltip = "Update", holdDuration = 1.0, onClick = function() updatePos() end },
    { value = pos.x, color = styles.dragColors.x, label = "X", min = -2000, max = 2000 },
    { value = pos.y, color = styles.dragColors.y, label = "Y", min = -2000, max = 2000 },
    { value = pos.z, color = styles.dragColors.z, label = "Z", min = -2000, max = 2000 },
}, { speed = 0.1, state = posButtonsState })

-- Delta mode: the drags sit at 0 and onChange gets how far they moved
c.DragFloatRow(nil, "posRelative", {
    { value = 0, color = styles.dragColors.x, label = "X", min = -10000, max = 10000 },
    { value = 0, color = styles.dragColors.y, label = "Y", min = -10000, max = 10000 },
    { value = 0, color = styles.dragColors.z, label = "Z", min = -10000, max = 10000 },
}, {
    mode = "delta",
    speed = 0.1,
    state = relRowState,
    onChange = function(index, delta)
        local axis = ({ right, forward, up })[index]
        pos.x = pos.x + delta * axis.x
        pos.y = pos.y + delta * axis.y
        pos.z = pos.z + delta * axis.z
    end,
})

-- Three drags share the width, FOV gets a fixed 80px
c.DragFloatRow(nil, "camera", {
    { value = cam.yaw,  label = "Yaw",  min = -180, max = 180 },
    { value = cam.tilt, label = "Tilt", min = -90,  max = 90 },
    { value = cam.roll, label = "Roll", min = -360, max = 360 },
    { value = cam.fov,  label = "FOV",  width = 80, min = 20, max = 130 },
}, { speed = 0.5, state = camRowState })
```

## `DragIntRow(icon, id, drags, opts?)`

`DragFloatRow` with `ImGui.DragInt`. Format defaults to `"%d"` and speed to `0.5`.

```lua
local values, changed = c.DragIntRow("TuneVariant", "stats", {
    { value = stats.quality, label = "Quality" },
    { value = stats.priority, label = "Priority", width = 60 },
    { value = stats.count, label = "Count", width = 60 },
}, { min = 0, max = 100, state = statsRowState })
```

## `TimeDrag(icon, id, value, opts?)`

A time-of-day drag on its own. The value is seconds since midnight (0-86399), shown as "h:MM AM/PM". Dragging moves it a minute at a time and wraps round midnight. Double-click to type a time.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| icon | string\|nil | - | Icon glyph or `IconGlyphs` key. nil for none |
| id | string | - | Unique ID |
| value | number | - | Seconds since midnight |
| opts.cols | number\|nil | nil | Width from the 12-column grid. nil fills the rest |
| opts.default | number\|nil | nil | Right-click resets to this, in seconds |
| opts.tooltip | string\|nil | nil | Tooltip on the icon. Needs `icon` |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `number, boolean` - new value in seconds, whether it changed

Typing takes `"1:45 PM"`, `"1:45pm"`, `"1:45p"`, `"13:45"`, `"1345"`, `"945"` and `"9:45"`. Enter commits, Escape or clicking away cancels. Raw seconds don't work: three or more digits are read as HHMM, so `"43200"` is hour 432 and gets rejected. Double-click is the only way in, Ctrl+click does nothing here.

`TimeDrag` and `type = "time"` row elements share one table for the typing state, keyed by ImGui ID, so keep their IDs apart. `TimeSlider` has its own.

```lua
settings.timeOfDay = c.TimeDrag(
    IconGlyphs.ClockOutline, "gameTime", settings.timeOfDay,
    { default = 43200, tooltip = "Game time" }
)
```

## Preset Colors: `styles.dragColors`

Colours for X, Y and Z, in `modules/styles.lua`.

```lua
styles.dragColors = {
    x = { 0.8, 0.3, 0.3, 1.0 },   -- red
    y = { 0.3, 0.7, 0.3, 1.0 },   -- green
    z = { 0.3, 0.5, 0.9, 1.0 },   -- blue
}
```

Any `{r,g,b,a}` table works wherever a colour goes.

### `styles.PushDragColor(color)` / `styles.PopDragColor()`

Pushes the coloured drag style: faded blue background, `color` for the border and the hover and active backgrounds. `color` is `{r,g,b,a}` (alpha defaults to 1) or a `styles.colors` name. Anything else pushes nothing and returns `false`. Only call `PopDragColor` when it returned true.

### `styles.PushDragDisabled()` / `styles.PopDragDisabled()`

Pushes the faded disabled style: faded blue backgrounds, no border, dim text.
