# Hold Buttons

Buttons you have to hold down before they fire, for anything you don't want triggered by a stray click. Plus two compound versions: a button with a hold-to-delete icon next to it, and a label with one.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls

-- Hold for 1.5s to delete
local held, clicked = c.HoldButton("delete_all", "Delete All", {
    duration = 1.5, style = "danger",
    onHold = function() deleteAll() end,
    onClick = function() wu.Notify.info("Hold to confirm") end,
})

-- Click to load, hold the bin icon to delete
c.ActionButton("preset_1", "My Preset", {
    onPrimary = function() loadPreset(1) end,
    onSecondary = function() deletePreset(1) end,
    isActive = currentPreset == 1,
})
```

---

## `HoldButton(id, label, opts?)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique ID. The hold state lives under it |
| label | string | - | Button label |
| opts.duration | number | 2.0 | Hold time in seconds |
| opts.style | string | "danger" | Button style name |
| opts.width | number | 0 | Width. 0 fits the label, negative fills |
| opts.progressDisplay | string | "overlay" | `"overlay"`, `"replace"` or `"external"` |
| opts.progressStyle | string | "danger" | Progress bar style, `"replace"` mode only |
| opts.disabled | boolean | false | ImGui-disabled |
| opts.tooltip | string\|nil | nil | Tooltip |
| opts.overlayColor | table\|nil | nil | Fill colour `{r,g,b,a}`, `"overlay"` mode only |
| opts.onClick | function\|nil | nil | Called when it's let go before the hold completes |
| opts.onHold | function\|nil | nil | Called when the hold completes |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `boolean, boolean` - `triggered` (the hold completed this frame), `clicked` (let go early this frame)

How the progress shows:
- **overlay**: a dark fill grows across the button while you hold, and drains back quickly if you let go
- **replace**: the button turns into a progress bar while held
- **external**: nothing on the button. Show it somewhere else with `ShowHoldProgress()` or another control's `progressFrom`

After a hold completes, it won't start again until the mouse is released, so holding on doesn't fire it twice.

If the button stops being drawn or gets disabled mid-hold (the overlay closed, the tab changed), the hold is dropped. Nothing fires and it doesn't count as a click.

While a `"replace"` button is held, its `elementId` isn't reported, because the bar is drawn instead of the button.

A `warningMessage` on a button does nothing. Use `tooltip` to warn people before they commit.

## `ActionButton(id, label, opts?)`

A main button with a hold-to-confirm icon on its right. While the icon is held, the main button turns into the progress bar.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique ID |
| label | string | - | Main button label |
| opts.onPrimary | function\|nil | nil | Called when the main button's clicked |
| opts.onSecondary | function\|nil | nil | Called when the icon's hold completes. Leave it out and there's no icon |
| opts.secondaryIcon | string | trash can | Icon glyph or `IconGlyphs` key |
| opts.secondaryDuration | number | 1.0 | Hold time in seconds |
| opts.secondaryStyle | string | "danger" | Icon button style |
| opts.progressStyle | string | "danger" | Progress bar style |
| opts.style | string | "inactive" | Main button style |
| opts.isActive | boolean\|nil | nil | Use the `"active"` style instead |
| opts.width | number\|nil | available | Total width, icon included |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID. With `onSecondary` set it marks the icon, not the whole control |

**Returns:** `table` - `{ primaryClicked, secondaryTriggered }`. The next call with the same `id` refills this table, so read it right away and copy anything you want to keep

The icon is a HoldButton with the ID `id .. "_secondary"`. Pass that to `getHoldProgress` or `resetHoldState`.

```lua
c.ActionButton("preset_1", "My Preset", {
    onPrimary = function() loadPreset(1) end,
    onSecondary = function() deletePreset(1) end,
    isActive = currentPreset == 1,
})
```

## `StatusRow(id, label, labelStyle?, actionDef?, opts?)`

A label that doesn't react, with an optional hold-to-confirm icon after it. The label takes whatever width the icon leaves, or the whole row without one, and is cut short with "..." if it doesn't fit.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique ID for the hold icon. Only used with `actionDef` |
| label | string | - | Label text |
| labelStyle | string\|nil | "label" | Style name for the label |
| actionDef | table\|nil | nil | The hold icon, see below |
| opts.tooltip | string\|nil | nil | Tooltip on the label |

**`actionDef` fields:**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| icon | string\|nil | trash can | Icon glyph or `IconGlyphs` key |
| style | string | "danger" | Icon button style |
| duration | number | 1.0 | Hold time in seconds |
| progressStyle | string\|nil | `style` | Style of the bar that replaces the label while held |
| onHold | function\|nil | nil | Called when the hold completes |

The icon is a HoldButton with the ID `id .. "_action"`. Pass that to `resetHoldState` if you need to clear it.

```lua
-- Just the label
c.StatusRow("preset_status", "My Preset", "label")

-- Label with hold-to-delete
c.StatusRow("preset_status", "My Preset", nil, {
    icon = IconGlyphs.TrashCanOutline,
    duration = 1.5,
    onHold = function() deletePreset() end,
})

-- Another label style, with a tooltip
c.StatusRow("preset_status", "Read-only Preset", "statusbar", nil, {
    tooltip = "This preset cannot be modified",
})
```

## Hold Progress Helpers

### `getHoldProgress(id)`

**Returns:** `number|nil` - progress from 0 to 1, or nil if that button isn't being held

### `ShowHoldProgress(sourceId, width?, progressStyle?)`

Draws a progress bar for another button's hold. Pair it with `progressDisplay = "external"`.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| sourceId | string | - | The hold button's ID |
| width | number\|nil | available | Bar width. Negative fills |
| progressStyle | string\|nil | "danger" | Bar style |

**Returns:** `boolean` - true if it drew a bar

### `getFirstActiveHoldProgress(ids)`

The progress of the first button in the list that's being held.

| Parameter | Type | Description |
|-----------|------|-------------|
| ids | string \| string[] | One ID or a list of them |

**Returns:** `number|nil, string|nil` - progress (0 to 1) and the ID it came from, or `nil, nil` if none are held

If several are held at once, the one earliest in the list wins.

```lua
-- One ID
local progress, sourceId = c.getFirstActiveHoldProgress("my_hold_btn")

-- A list
local progress, sourceId = c.getFirstActiveHoldProgress({ "hold_a", "hold_b", "hold_c" })
if progress then
    print("Button " .. sourceId .. " at " .. string.format("%.0f%%", progress * 100))
end
```

### `ShowFirstActiveHoldProgress(ids, width?, progressStyle?)`

Draws a progress bar for the first held button in a list. Draws nothing if none are held.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| ids | string \| string[] | - | One ID or a list of them |
| width | number\|nil | available | Bar width. Negative fills |
| progressStyle | string\|table\|nil | "danger" | Style name, or a table of style names keyed by source ID |

**Returns:** `boolean` - true if it drew a bar

```lua
-- One ID
c.ShowFirstActiveHoldProgress("hold_btn", -1, "danger")

-- A style per source
c.ShowFirstActiveHoldProgress(
    { "hold_a", "hold_b" }, -1,
    { hold_a = "danger", hold_b = "warning" }
)
```

A source missing from the style table gets `"danger"`.

Progress bar styles are `"danger"`, `"success"`, or anything else for the plain outlined look. See [display](display) for `ProgressBar`.

### `resetHoldState(id)` / `resetAllHoldStates()`

Forget one button's hold state, or every button's. Handy when the thing a hold button belonged to goes away.
