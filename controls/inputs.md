# Input Controls

Text and number inputs, checkboxes, dropdowns and search bars.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls

-- Text input with an icon
settings.name = c.InputText(IconGlyphs.Account, "name", settings.name)

-- Checkbox with an icon, right-click resets it
settings.gridEnabled = c.Checkbox("Show Grid", settings.gridEnabled, {
    icon = IconGlyphs.Grid, default = true, tooltip = "Toggle grid overlay"
})

-- Dropdown that stores the item text
settings.interpolationType = c.StringCombo(
    IconGlyphs.SineWave, "interp", settings.interpolationType,
    { "Linear", "Hermite", "CatmullRom", "Cosine" },
    { default = "Hermite", tooltip = "Curve type" }
)
```

---

## `InputText(icon, id, text, opts?)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| icon | string\|nil | - | Icon glyph or `IconGlyphs` key. nil for none |
| id | string | - | Unique ID |
| text | string | - | Current text |
| opts.maxLength | number | 256 | Buffer size |
| opts.cols | number\|nil | nil | Width from the 12-column grid. nil fills the rest |
| opts.default | string\|nil | nil | Right-click resets to this |
| opts.tooltip | string\|nil | nil | Tooltip |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `string, boolean` - new text, whether it changed

## `InputFloat(icon, id, value, opts?)`

A float input with - and + buttons.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| icon | string\|nil | - | Icon glyph or `IconGlyphs` key. nil for none |
| id | string | - | Unique ID |
| value | number | - | Current value |
| opts.step | number | 0.1 | Step for the buttons |
| opts.stepFast | number | 1.0 | Step with Ctrl held |
| opts.format | string | "%.2f" | Display format |
| opts.cols | number\|nil | nil | Width from the 12-column grid |
| opts.default | number\|nil | nil | Right-click resets to this |
| opts.tooltip | string\|nil | nil | Tooltip |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `number, boolean` - new value, whether it changed

## `InputInt(icon, id, value, opts?)`

A whole-number input with - and + buttons.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| icon | string\|nil | - | Icon glyph or `IconGlyphs` key. nil for none |
| id | string | - | Unique ID |
| value | number | - | Current value |
| opts.step | number | 1 | Step for the buttons |
| opts.stepFast | number | 10 | Step with Ctrl held |
| opts.cols | number\|nil | nil | Width from the 12-column grid |
| opts.default | number\|nil | nil | Right-click resets to this |
| opts.tooltip | string\|nil | nil | Tooltip |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `number, boolean` - new value, whether it changed

### What the icon controls share

`InputText`, `InputFloat`, `InputInt`, `Combo` and `StringCombo` work like the sliders and drags:

- `opts.tooltip` sits on the icon. With no icon it sits on the control itself.
- Called directly, the tooltip always shows. Through [bind](bind), it follows the bind's tooltip setting unless `alwaysShowTooltip` is set. `Checkbox` works the same way.
- Right-clicking the control returns `default, true` when `opts.default` is set.
- `opts.cols` picks a width from the 12-column grid. Leave it out to fill the rest of the line.

## `Checkbox(label, value, opts?)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| label | string | - | Checkbox label |
| value | boolean | - | Current state |
| opts.icon | string\|nil | nil | Icon in front of it |
| opts.default | boolean\|nil | nil | Right-click resets to this |
| opts.tooltip | string\|nil | nil | Tooltip. On the icon if there is one, on the checkbox if not |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `boolean, boolean` - new value, whether it changed

```lua
-- Plain
settings.enabled = c.Checkbox("Enable Feature", settings.enabled)

-- With an icon and a right-click reset
settings.gridEnabled = c.Checkbox("Show Grid", settings.gridEnabled, {
    icon = IconGlyphs.Grid, default = true, tooltip = "Toggle grid overlay"
})
```

## `Combo(icon, id, currentIndex, items, opts?)`

A dropdown that works by index.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| icon | string\|nil | - | Icon glyph or `IconGlyphs` key. nil for none |
| id | string | - | Unique ID |
| currentIndex | number | - | Selected index, starting at 0 |
| items | table | - | Array of item strings |
| opts.cols | number\|nil | nil | Width from the 12-column grid |
| opts.default | number\|nil | nil | Right-click resets to this index |
| opts.tooltip | string\|nil | nil | Tooltip |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `number, boolean` - new index, whether it changed

Picking the item that's already selected doesn't count as a change.

## `StringCombo(icon, id, value, items, opts?)`

A dropdown that takes and returns the item's text rather than its index. Use it when the list might change order between versions, so saved choices still point at the right item.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| icon | string\|nil | - | Icon glyph or `IconGlyphs` key. nil for none |
| id | string | - | Unique ID |
| value | string | - | Selected item text |
| items | table | - | Array of item strings |
| opts.cols | number\|nil | nil | Width from the 12-column grid |
| opts.default | string\|nil | nil | Right-click resets to this |
| opts.tooltip | string\|nil | nil | Tooltip |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `string, boolean` - new value, whether it changed

If `value` isn't in `items`, the dropdown shows the first item but `value` comes back untouched until someone picks something.

```lua
settings.interpolationType = c.StringCombo(
    IconGlyphs.SineWave, "interp", settings.interpolationType,
    { "Linear", "Hermite", "CatmullRom", "Cosine" },
    { default = "Hermite", tooltip = "Curve type" }
)
```

## `SearchBar(state, opts?)`

A search input with a magnifier in front. It drives a [search](search) state, which filters bound controls. Once there's a query the magnifier turns into a clear icon, and clicking it empties the search. Right-clicking the input clears it too.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| state | table\|nil | - | The search state. nil draws nothing and returns `""` |
| opts.placeholder | string\|nil | "" | Hint text while the input's empty |
| opts.searchIcon | string\|nil | Magnify | Icon glyph or `IconGlyphs` key shown with no query |
| opts.clearIcon | string\|nil | MagnifyClose | Icon glyph or `IconGlyphs` key shown with a query |
| opts.searchTooltip | string\|nil | "Search settings" | Icon tooltip with no query |
| opts.clearTooltip | string\|nil | "Clear search" | Icon tooltip with a query |
| opts.cols | number\|nil | 12 | Width from the 12-column grid |
| opts.width | number\|nil | nil | Total width in pixels, icon included. Beats `cols` |
| opts.forceActive | boolean\|nil | nil | Draw the focused border even when it isn't focused |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `string` - the query after this frame's typing

The input holds up to 256 characters. The border goes blue on hover and green while you're typing.

`opts.elementId` only does anything while bounds reporting is on. Unlike most controls it doesn't fall back to checking clicks.

## `SearchBarPlain(state, opts?)`

A search input with no magnifier, so it spans the full width. Right-click the input to clear it.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| state | table\|nil | - | The search state. nil draws nothing and returns `""` |
| opts.placeholder | string | "Search..." | Hint text while the input's empty |
| opts.maxLength | number | 256 | Buffer size |
| opts.clearIcon | boolean\|string | false | `true` shows a close icon while there's a query. A string does the same with that glyph or `IconGlyphs` key |
| opts.clearTooltip | string\|nil | "Clear search" | Tooltip on the clear icon |
| opts.cols | number\|nil | 12 | Width from the 12-column grid |
| opts.width | number\|nil | nil | Total width in pixels. Beats `cols`. The icon comes out of it only while it's showing |

**Returns:** `string` - the query after this frame's typing

The border goes blue on hover and green while you're typing. There's no `elementId`.

With `clearIcon` on, the input changes width as the query comes and goes, since the icon only shows when there's something to clear.
