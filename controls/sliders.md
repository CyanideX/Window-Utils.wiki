# Sliders

Float and whole-number sliders with an icon in front, grid widths and right-click reset, plus a time-of-day slider.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls

-- Float slider, right-click resets to 1.0
settings.brightness = c.SliderFloat(
    IconGlyphs.Brightness6, "brightness", settings.brightness,
    0.1, 10.0, { format = "%.1f", default = 1.0, tooltip = "Brightness" }
)

-- Time of day, in seconds since midnight
settings.timeOfDay = c.TimeSlider(
    IconGlyphs.ClockOutline, "gameTime", settings.timeOfDay,
    { default = 43200, tooltip = "Game time" }
)
```

---

## `SliderFloat(icon, id, value, min, max, opts?)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| icon | string\|nil | - | Icon glyph or `IconGlyphs` key. nil for none |
| id | string | - | Unique ID |
| value | number | - | Current value |
| min | number | - | Minimum |
| max | number | - | Maximum |
| opts.format | string | "%.2f" | Display format |
| opts.cols | number\|nil | nil | Width from the 12-column grid. nil fills the rest |
| opts.default | number\|nil | nil | Right-click resets to this |
| opts.tooltip | string\|nil | nil | Tooltip. On the icon if there is one, on the slider if not |
| opts.elementId | string\|nil | nil | Tutorial/bounds target ID |

**Returns:** `number, boolean` - new value, whether it changed

Called directly, the tooltip always shows. Through [bind](bind), it follows the bind's tooltip setting unless `alwaysShowTooltip` is set.

## `SliderInt(icon, id, value, min, max, opts?)`

`SliderFloat` for whole numbers. Format defaults to `"%d"`.

## `SliderDisabled(icon?, label)`

A greyed-out slider that does nothing. It always sits at 0 and can't show a value, so it's only a placeholder.

`label` goes to ImGui as the widget label, so it shows as text to the right of the track. Start it with `##` to hide it.

## `TimeSlider(icon, id, value, opts?)`

A time-of-day slider. The value is seconds since midnight (0-86399), shown as "h:MM AM/PM". The track runs from midnight to 11:59 PM a minute at a time. Double-click to type a time.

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

Typing takes `"1:45 PM"`, `"1:45pm"`, `"13:45"`, `"1345"`, `"945"` and `"9:45"`. Raw seconds don't work: three or more digits are read as HHMM, so `"43200"` is hour 432 and gets rejected. Anything it can't read leaves the value alone.

A one-letter suffix like `"1:45p"` is accepted, but the PM isn't applied and it lands on 1:45 AM. Type the full `"pm"`.

Enter commits. Escape or clicking away cancels.

```lua
settings.timeOfDay = c.TimeSlider(
    IconGlyphs.ClockOutline, "gameTime", settings.timeOfDay,
    { default = 43200, tooltip = "Game time" }
)
```

There's a drag version too, `TimeDrag`, and `type = "time"` elements in `DragFloatRow`/`DragIntRow`. See [drags](drags).
