# Buttons

Styled buttons, toggles, buttons that shrink to an icon, and rows and grids of buttons.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls

-- Styled button
if c.Button("Save", "active", c.ColWidth(6)) then save() end

-- Toggle: green when on
if c.ToggleButton("Grid", settings.showGrid, c.ColWidth(4)) then
    settings.showGrid = not settings.showGrid
end

-- Row of buttons sharing the width
c.ButtonRow({
    { label = "Save", style = "active", onClick = save },
    { label = "Reset", style = "warning", onClick = reset },
    { icon = IconGlyphs.TrashCanOutline, style = "danger", id = "del_all", onHold = deleteAll },
}, { id = "actions" })
```

---

## `Button(label, styleName?, width?, height?, opts?)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| label | string | - | Button label. It's also the ImGui ID, so use `"Save##2"` for a second Save in one window |
| styleName | string\|table | "inactive" | A [style name](#style-names), or a colour table (see below) |
| width | number | 0 | 0 fits the label, negative fills the available width |
| height | number | 0 | 0 is one frame tall, negative fills the available height |
| opts.color | string\|table\|nil | nil | Text colour: a [preset name](#color-overrides) or `{r,g,b,a}` |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `boolean` - true if clicked

A colour table looks like `{ bg, hover, active, text, border?, borderColor?, borderSize?, rounding? }`, each colour `{r,g,b,a}`. `border = true` adds a 2px border, `borderColor` sets its colour and turns it on. See [styles](styles) for `PushButton`.

## `ToggleButton(label, isActive, width?, height?, opts?)`

A `Button` in the `"active"` style when `isActive` is true, `"inactive"` when it isn't. It doesn't flip anything for you, so flip your value when it returns true. Same `opts` as `Button`.

**Returns:** `boolean` - true if clicked

## `FullWidthButton(label, styleName?, opts?)`

A `Button` across the available width. Same `opts` as `Button`.

**Returns:** `boolean` - true if clicked

## `DisabledButton(label, width?, height?)`

A greyed-out button in the `"disabled"` colours. It returns nothing, so a click goes nowhere.

## `IconButton(icon, clickable?)`

Just an icon glyph, no background. The sliders, drags, inputs and combos use it for their icon.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| icon | string | - | Icon glyph or `IconGlyphs` key |
| clickable | boolean | false | Return the click. When false it always returns `false` |

**Returns:** `boolean` - true only when `clickable` is set and it was clicked

It's always drawn and always hoverable, `clickable` only decides the return value. The glyph is the ImGui ID, so two clickable `IconButton`s with the same icon in one window click as one.

## `StatusBar(label, value?, opts?)`

A button-shaped label that doesn't react, with an optional value as plain text after it.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| label | string | - | Text inside the bar |
| value | any\|nil | nil | Shown after the bar on the same line, through `tostring` |
| opts.widthFraction | number | 1 | Divides the available width (2 is half) |
| opts.style | string | "statusbar" | Button style name |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

```lua
c.StatusBar("FPS", tostring(fps))
c.StatusBar("Mode", "Fixed", { widthFraction = 2 })
```

---

## `DynamicButton(label, icon, opts?)`

A button that fits whatever width it gets: the full label, then the label cut short with "...", then just the icon.

It switches to the icon below `min(frameHeight * 1.5, label width)`. Short labels like "Kilo" stay as text even when narrow, since the whole label still fits.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| label | string | - | Full label |
| icon | string\|nil | - | Icon glyph or `IconGlyphs` key for the narrow version |
| opts.style | string | "inactive" | Button style |
| opts.width | number | available | Width. 0 or negative also fills the available width |
| opts.height | number | 0 | Height |
| opts.iconThreshold | number\|nil | min(frameHeight*1.5, label width) | Width in pixels below which it shows the icon. 0 never switches |
| opts.iconFallback | string | "?" | Shown when `icon` is nil |
| opts.tooltip | string\|nil | label | Tooltip while the label is cut short or it's showing the icon |
| opts.color | string\|table\|nil | nil | Text colour in text mode |
| opts.iconColor | string\|table\|nil | nil | Glyph colour in icon mode |
| opts.displayMode | string | "text" | `"text"`, `"iconText"` or `"icon"`. Anything else counts as `"text"` |
| opts.linkGroup | string\|nil | nil | Buttons with the same group switch to icons together, see below |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |
| opts.showTooltips | boolean\|function\|nil | nil | `false`, or a function returning `false`, turns the tooltip off. For mods with their own tooltip setting |
| opts.alwaysShowTooltip | boolean\|nil | nil | Show the tooltip even when `showTooltips` is off |

**Display modes:**
- `"text"`: full label, then cut short, then the icon below `iconThreshold`
- `"iconText"`: icon and label side by side, the label cut to fit with the full text in the tooltip, and just the icon below `iconThreshold`
- `"icon"`: always the icon

**Link groups:** when one button in a group goes to its icon, the whole group follows. Buttons drawn after it switch in the same frame, ones drawn before it a frame later. An empty or non-string group does nothing.

**Returns:** `boolean` - true if clicked

```lua
-- "Save Changes", then "Sav...", then the icon
c.DynamicButton("Save Changes", IconGlyphs.ContentSave, {
    style = "active", width = c.ColWidth(4),
})

-- Your own threshold
c.DynamicButton("Export", IconGlyphs.Export, {
    iconThreshold = 40,
})

-- Yellow icon when shrunk, white text otherwise
c.DynamicButton("Favorites", IconGlyphs.Star, {
    style = "inactive",
    iconColor = { 1.0, 0.749, 0.086, 1.0 },
    width = -1,
})
```

---

## `ButtonRow(defs, opts?)`

A row of buttons that splits the width between them. Icon-only buttons take what their icon needs and text buttons share the rest by `weight`. Buttons sit closer than normal ImGui spacing unless you set `normalSpacing`.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| defs | table | - | Array of button definitions |
| opts.gap | number | ItemSpacing.y | Gap between buttons |
| opts.normalSpacing | boolean | false | Default the gap to ItemSpacing.x instead |
| opts.id | string\|nil | nil | ID scope for the row's buttons, and the key for `getButtonRowMinWidth` |
| opts.elementId | string\|nil | nil | Tutorial/bounds target for the whole row |
| opts.showTooltips | boolean\|function\|nil | nil | `false`, or a function returning `false`, turns the row's tooltips off |

**Give every row an `id` when a window has more than one.** Icon-only buttons are named by position (`##btnrow_3`), so two rows without ids share the ids of their third, fourth, ... icons. A click on one then goes to the other row's button, which flickers and does nothing.

**Same goes for `onHold` slots.** Without their own `id` they're named by position inside the row's `id`. Two rows without ids that both have a hold slot at the same index share the hold, and the row drawn first gets the trigger, whichever one you held. A slot that `progressFrom` points at needs its own `id` anyway.

**Button definition fields:**

| Field | Type | Description |
|-------|------|-------------|
| label | string\|nil | Button text. Falls back to `def[1]` |
| icon | string\|nil | Icon glyph or `IconGlyphs` key |
| style | string | Style name. Falls back to `def[2]`, then `"inactive"` |
| weight | number | Share of the width for text buttons (default 1) |
| width | number\|nil | Fixed width |
| height | number\|nil | Button height |
| color | string\|table\|nil | Text or icon colour |
| hoverIcon | string\|nil | Icon swapped in on hover (icon-only buttons) |
| hoverColor | string\|table\|nil | Icon colour on hover (icon-only buttons) |
| disabled | boolean\|string\|nil | `true` greys it out and ignores clicks, `"hard"` uses ImGui's disabled state |
| tooltip | string\|nil | Hover tooltip |
| alwaysShowTooltip | boolean\|nil | Show `tooltip` even when the row's `showTooltips` is off |
| truncatedTooltip | string\|false\|nil | Tooltip when the label is cut short. Defaults to the full label, `false` turns it off |
| onClick | function\|nil | Click callback |
| onHold | function\|nil | Makes it a [HoldButton](holdbuttons) and fires when the hold completes |
| holdDuration | number | Hold time in seconds (default 2.0) |
| progressFrom | string\|string[]\|nil | Show another hold button's progress here, see below |
| progressStyle | string\|table | Progress bar style (default `"danger"`), see below |
| progressDisplay | string | Passed to HoldButton |
| linkGroup | string\|nil | Passed to `DynamicButton` |
| displayMode | string\|nil | Passed to `DynamicButton`: `"text"`, `"iconText"` or `"icon"` |
| id | string\|nil | Hold button ID. Needed for `progressFrom` to find it |
| elementId | string\|nil | Tutorial/bounds target ID |
| onRendered | function\|nil | Called right after the button's drawn, before the next one |
| type | string\|nil | Pick the slot type yourself: `"button"`, `"label"`, `"icon"`, `"hold"`, `"dynamic"` or `"progress"` |

**Progress from another button:** when a slot's `progressFrom` names a hold button that's being held, the slot shows its progress bar instead. Neighbouring slots with the same string `progressFrom` merge into one bar across their combined width. A list of IDs shows the first one being held, without merging. `progressStyle` can be a style name or a table of style names keyed by source ID, with either form. A source missing from the table gets `"danger"`.

**Slot types.** Without `type`, the slot type comes from the def's shape, first match wins:

| Slot | When | Reads |
|------|------|-------|
| Hold | `onHold` set and not soft-disabled | `id`, `holdDuration`, `style`, `progressDisplay`, `label` or `icon`. Ignores `color` and `height` |
| Dynamic | both `label` and `icon` | `style`, `height`, `tooltip`, `alwaysShowTooltip`, `elementId`, `linkGroup`, `displayMode`. Ignores `color` and `truncatedTooltip` |
| Icon-only | `icon` that resolves, no `label`, no `weight` | `color`, `hoverIcon`, `hoverColor`, `height` |
| Plain | anything else | `color`, `height`, `truncatedTooltip`. The label is cut to fit |

Setting `type` skips that guess. `"label"` draws the text in the `"label"` style (or `style`) and ignores clicks. `"progress"` draws only the progress bar, and nothing at all while its source isn't held, tooltip included. `"hold"` with `disabled = true` draws a plain greyed-out button and never fires. An unknown `type` logs once and falls back to the guess.

```lua
-- Star toggle and a name button
c.ButtonRow({
    { icon = "Star", style = "label", color = { 1, 0.75, 0.09, 1 }, onClick = toggleFav },
    { label = lut.name, style = "active", weight = 1, onClick = select },
}, { id = "lut_" .. lut.name })

-- Label, action button and an info icon
c.ButtonRow({
    { type = "label", label = "My Preset", weight = 2 },
    { label = "Apply", style = "active", onClick = apply },
    { type = "icon", icon = IconGlyphs.InformationOutline, tooltip = "Read-only preset" },
}, { id = "preset" })

-- Holding Delete turns the two slots after it into one progress bar
c.ButtonRow({
    { label = "Delete", style = "danger", holdDuration = 1.5,
      id = "del_src", progressDisplay = "external",
      onHold = function() deleteItem() end,
      onClick = function() notify("Hold to confirm") end },
    { type = "label", label = "Item Name", style = "label", weight = 1,
      progressFrom = "del_src", progressStyle = "danger" },
    { label = "Edit", style = "inactive", onClick = editItem,
      progressFrom = "del_src", progressStyle = "danger" },
}, { id = "item" })
```

### `getButtonRowMinWidth(id)`

The minimum width the last `ButtonRow` or `ButtonBlock` with that `opts.id` needed. For a row it's the sum of its buttons' minimum widths. A block records one square button (`frameHeight`).

**Returns:** `number|nil` - width in pixels, or nil if that id hasn't drawn yet

WindowUtils doesn't call it itself. It's there for feeding a splitter's minimum width from a row you draw.

### `getButtonGroupWidth(groupId)`

The combined width of the elements tagged with `groupId` in the last `DragFloatRow`/`DragIntRow`, gaps included.

**Returns:** `number|nil` - width in pixels, or nil if that group hasn't drawn yet

Drag rows can read the same value with `widthFrom`, so reach for that first. See [drags](drags).

---

## `ButtonBlock(defs, opts?)`

Several buttons in either a flow or a grid.

- **Flow** (default): each button at its label's width, wrapping to a new line when the row's full
- **Grid** (when `opts.columns` or `opts.minWidth` is set): even-width columns

**Button definitions** are the same as `ButtonRow`, plus `onHover`, a function called while the button's hovered. Buttons with both `label` and `icon` become `DynamicButton`s that fit their cell.

Some row fields act differently here:

- `width` is ignored. Grid gives every button the column width, flow uses the label's width.
- `weight` doesn't size anything. It only changes the guess: an icon-only def with a `weight` draws as a plain button.
- `progressFrom` shows the bar in that one slot. Neighbours don't merge into one bar.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| defs | table | - | Array of button definitions |
| opts.columns | number\|nil | nil | Fixed number of columns (grid) |
| opts.minWidth | number\|string\|nil | nil | Smallest button width, or `"auto"` for the widest label (grid) |
| opts.maxWidth | number\|nil | nil | Largest button width (grid) |
| opts.gap | number | ItemSpacing.y | Gap between buttons |
| opts.justify | boolean | false | Stretch full rows to the width (flow) |
| opts.normalSpacing | boolean | false | Default the gap to ItemSpacing.x instead |
| opts.id | string\|nil | nil | ID scope for the block's buttons, and records `frameHeight` for `getButtonRowMinWidth(id)` |
| opts.showTooltips | boolean\|function\|nil | nil | `false`, or a function returning `false`, turns the block's tooltips off |

With `justify`, only rows that have another row after them and more than one button get stretched. The last row keeps its natural widths.

Flow measures each button from its `label` (or `def[1]`). An icon-only button has no label, so it gets squashed down to its padding. Use grid mode when the block has icon-only buttons.

### Grid Mode Examples

```lua
-- At least 100px per button, as many columns as fit
c.ButtonBlock({
    { label = "Cut", icon = IconGlyphs.ContentCut, onClick = cut },
    { label = "Copy", icon = IconGlyphs.ContentCopy, onClick = copy },
    { label = "Paste", icon = IconGlyphs.ContentPaste, onClick = paste },
    { label = "Delete", icon = IconGlyphs.TrashCanOutline, style = "danger", onClick = delete },
}, { minWidth = 100 })

-- Three columns, no button wider than 200px
c.ButtonBlock({
    { label = "Save", style = "active", onClick = save },
    { label = "Load", onClick = load },
    { label = "Reset", style = "warning", onClick = reset },
    { label = "Export", onClick = export },
    { label = "Import", onClick = import },
    { label = "Delete All", style = "danger", id = "delete_all", onHold = deleteAll },
}, { columns = 3, maxWidth = 200 })

-- Columns as wide as the longest label
c.ButtonBlock({
    { label = "Button One" },
    { label = "Button Twenty-Three" },
    { label = "Button Six" },
}, { minWidth = "auto" })
```

### Flow Mode Examples

```lua
-- Wrapping tag cloud
c.ButtonBlock({
    { label = "Show", style = "inactive", tooltip = "tooltips.Show(text)" },
    { label = "ShowWrapped", style = "inactive", tooltip = "tooltips.ShowWrapped(text, maxWidth)" },
    { label = "ShowTitled", style = "inactive", tooltip = "tooltips.ShowTitled(title, desc)" },
    { label = "ShowHelp", style = "inactive", tooltip = "tooltips.ShowHelp(text)" },
})

-- Full rows stretch to the width
c.ButtonBlock({
    { label = "Option A", style = "active" },
    { label = "Option B", style = "inactive" },
    { label = "Option C", style = "inactive" },
    { label = "Option D", style = "inactive" },
}, { justify = true })
```

---

## Color Overrides

Colours take a preset name or an `{r,g,b,a}` table:

```lua
-- Preset name (from styles.colors)
{ color = "yellow" }
{ color = "green" }

-- RGBA
{ color = { 1.0, 0.5, 0.0, 1.0 } }

-- DynamicButton: one colour for the text, another for the icon
c.DynamicButton("Favorites", "Star", {
    color = { 1, 1, 1, 1 },        -- text mode: white
    iconColor = { 1, 0.75, 0, 1 }, -- icon mode: gold
})
```

The usual presets are `green`, `blue`, `red`, `yellow`, `orange`, `grey`, `textBlack`, `textWhite` and `transparent`. The first six also have `*Hover` and `*Active` versions, and grey adds `greyText`, `greyLight` and `greyDim`. Any key in `styles.colors` works. A name it doesn't know is skipped, so the button keeps its style's colour, and `[WindowUtils] Unknown colour '<name>'` goes in the log once.

---

## Style Names

`active`, `inactive`, `danger`, `warning`, `update`, `success` (same as `active`), `disabled`, `statusbar`, `label`, `labelOutlined`, `transparent`, `frameless`.

An unknown name pushes no colours, so the button gets ImGui's default look, and `[WindowUtils] PushButton: unknown style '<name>'` lands in the log once. Icon-only buttons fall back to the `inactive` colours instead.
