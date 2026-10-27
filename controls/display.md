# Display Controls

Progress bars, colour pickers, swatch grids, coloured text, separators and section headers.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls

-- Progress bar
c.ProgressBar(0.75, nil, 0, "75%", "success")

-- Colour picker with icon and reset
local color, changed = c.ColorEdit4(IconGlyphs.Palette, "accent", settings.accentColor, {
    default = { 0.2, 0.6, 1.0, 1.0 }
})

-- Section header with an icon on the right
c.SectionHeader("Settings", 10, 0, {
    icon = "InformationOutline",
    tooltip = "Hover for details",
})
```

---

## `ProgressBar(fraction, width?, height?, overlay?, styleName?)`

Styled progress bar.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| fraction | number | - | Progress, 0-1 |
| width | number\|nil | full width | Bar width |
| height | number | 0 | Bar height (0 is ImGui's default) |
| overlay | string | "" | Text on the bar |
| styleName | string\|table | "default" | "default", "danger", "success", or a colour table |

Colour table: `{ fill = {r,g,b,a}, frameBg = {r,g,b,a}, border = {r,g,b,a}, borderSize = 2.0 }`

`frameBg` and `border` are required. They're read without a nil check, so leaving one out errors. `fill` and `borderSize` are optional: `borderSize` defaults to 2.0, and no `fill` keeps the current PlotHistogram colour.

## `ColorEdit4(icon, id, color, opts?)`

Colour picker with an icon in front and right-click reset.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| icon | string\|nil | - | Icon glyph or IconGlyphs key. Nil for none |
| id | string | - | Unique picker ID |
| color | table | - | `{r,g,b,a}`, 0-1 |
| opts.label | string\|nil | nil | Text between the icon and the picker |
| opts.default | table\|nil | nil | Colour for right-click reset |
| opts.tooltip | string\|nil | nil | Tooltip on the icon. Needs an icon |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `table, boolean`, the new `{r,g,b,a}` and whether it changed

It's drawn with `NoOptions`, so ImGui's right-click menu is gone and right-click resets instead. A reset returns a new table and counts as a change even if the colour already matched. The picker fills whatever width is left after the icon and label.

## `SwatchGrid(id, colors, selectedHex, onSelect, config?)`

A grid of colour swatches with optional hue sorting and category groups. Sizes are in 1080p pixels and scale with the screen height.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique ID for this grid |
| colors | table | - | Array of Color_Entry tables |
| selectedHex | string\|nil | nil | Hex of the selected colour, gets the highlight ring |
| onSelect | function | - | `onSelect(entry)` when a swatch is clicked |
| config | table\|nil | nil | Swatch_Config, anything left out uses the defaults |

Draws nothing if `colors` is nil or empty.

**Color_Entry format:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Tooltip label when there's no `displayName` |
| hex | string | Yes | 6-digit hex, `#` optional. Anything invalid shows as mid-grey |
| displayName | string | No | Tooltip label, wins over `name` |
| category | string | No | Groups entries under a label and separator |

The highlight is a plain string compare between `entry.hex` and `selectedHex`, so `"ff0000"`, `"FF0000"` and `"#FF0000"` are three different colours to it. Leave the `#` off: the tooltip adds its own, and a `#` in the hex shows up doubled.

Entries without a `category` go in one unlabeled group, placed where the first of them appears. Sorting happens inside each group, never across groups. The sorted layout is cached per grid `id` and rebuilt when the count, the sort mode, or any entry (or its `hex` or `category`) changes.

Each row fits as many minimum-size swatches as it can, then grows them, up to 2x, to fill the width.

**Swatch_Config options:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| swatchSize | number | 24 | Minimum swatch size. They grow up to 2x this to fill the row |
| swatchSpacing | number | 4 | Gap between swatches |
| borderSize | number | 2 | Selection ring thickness. Can be fractional |
| scaleBorder | boolean | false | Grow the ring with `swatchSize` (2 at size 24), never under 0.5 |
| sortMode | string\|boolean | false | `false`/`nil`/`"none"`, `true`/`"hue"`, or `"lightness"` |

`"hue"` puts greys first, darkest to lightest, then colours by hue. `"lightness"` goes dark to light in 8 steps, by hue inside each step.

```lua
local myColors = {
    { name = "Sunset Orange", hex = "FD9E51", category = "warm" },
    { name = "Cherry Red",    hex = "CC2244", category = "warm" },
    { name = "Ocean Blue",    hex = "2266AA", category = "cool" },
    { name = "Forest Green",  hex = "228844", category = "cool" },
    { name = "Slate Grey",    hex = "778899", category = "neutral" },
}

c.SwatchGrid("myGrid", myColors, selectedHex, function(entry)
    selectedHex = entry.hex
end, { sortMode = "hue" })
```

## Text Display

| Function | Color |
|----------|-------|
| `TextMuted(text)` | Grey |
| `TextSuccess(text)` | Green |
| `TextDanger(text)` | Red |
| `TextWarning(text)` | Yellow |

## `Separator(spacingBefore?, spacingAfter?)`

Horizontal separator with optional space above and below, in pixels.

## `SectionHeader(label, spacingBefore?, spacingAfter?, iconGlyph?, tooltip?, opts?)`

Separator and label, with optional spacing, an icon on the right and a hover tooltip.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| label | string | - | Header text |
| spacingBefore | number\|nil | nil | Pixels of space above |
| spacingAfter | number\|nil | nil | Pixels of space below |
| iconGlyph | table\|nil | nil | HeaderIconGlyph opts (see below) |
| tooltip | string\|table\|nil | nil | Tooltip on the label. A string, or `{title, bullets}` |
| opts.separatorAfter | boolean | false | Separator under the text instead of above |

The tooltip sits on the label text, not the icon, and always shows.

For a header that dims with search, see [`c:SectionHeader`](bind-system#csectionheadertext-category-spacingbefore-spacingafter-iconglyph).

```lua
-- Separator above the text
c.SectionHeader("Settings", 8, 4)

-- With a tooltip
c.SectionHeader("Settings", 8, 4, nil, "Hover tooltip text")

-- Separator below the text
c.SectionHeader("Settings", 8, 4, nil, nil, { separatorAfter = true })
```

## `HeaderIconGlyph(opts)`

An icon pushed to the right edge of the current line. Call it right after the header text it belongs to.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| icon | string | - | IconGlyphs key (e.g. `"AlertBox"`) or a raw glyph |
| tooltip | string\|nil | nil | Hover tooltip. Always shows |
| color | table\|nil | nil | Icon colour, `{r, g, b, a}` |
| visible | boolean\|nil | true | `false` draws nothing |
| onClick | function\|nil | nil | Called on click |

The icon is always a frameless button, even without `onClick`, because hovering plain text isn't reliable in CET. `onClick` only decides whether a click does anything.

Draws nothing if `IconGlyphs` isn't loaded yet, `visible` is `false`, or `icon` is empty. Returns nothing.

```lua
-- Info icon with tooltip
controls.SectionHeader("Settings", 10, 0, {
    icon = "InformationOutline",
    tooltip = "Hover for details about this section",
})

-- Warning icon you can click
controls.SectionHeader("Experimental", 10, 0, {
    icon = "AlertBox",
    tooltip = "Click to review disclaimer",
    onClick = function() openDisclaimer() end,
})

-- Only when needed
controls.SectionHeader("Constraints", 10, 0, {
    icon = "AlertCircleOutline",
    tooltip = "Active constraints detected",
    color = { 1, 0.8, 0, 1 },
    visible = hasConstraints,
})
```
