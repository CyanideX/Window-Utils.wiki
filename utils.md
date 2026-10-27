# Utils

Small helpers WindowUtils uses everywhere: icon names, text truncation, size specs, modifier keys, colour conversion.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local utils = wu.Utils

-- Icon name to glyph
local icon = utils.resolveIcon("ContentSave")

-- Cut text to fit a width
local display, wasCut = utils.truncateText("Very long window title here", 120)

-- Size spec to pixels
local px = utils.parseSizeSpec("25%", 800)  -- 200
```

## API Reference

### `resolveIcon(icon)`

Turns an IconGlyphs name into its glyph. Anything that isn't a known name comes back as it was, so you can pass either a name or a glyph.

| Parameter | Type | Description |
|-----------|------|-------------|
| icon | string\|nil | Icon name (e.g. `"ContentSave"`) or a glyph |

**Returns:** `string|nil`. nil for nil or `""`.

```lua
local glyph = utils.resolveIcon("ContentSave")  -- IconGlyphs.ContentSave
local raw = utils.resolveIcon("X")               -- "X", not an icon name
local none = utils.resolveIcon(nil)              -- nil
```

### `truncateText(text, maxWidth)`

Cuts text to the longest start that fits `maxWidth` pixels, plus `"..."`. Call it while drawing, it measures with the current font.

| Parameter | Type | Description |
|-----------|------|-------------|
| text | string | The full text |
| maxWidth | number | Width in pixels |

**Returns:** `string, boolean`. The text to show, and whether it was cut.

If even `"..."` doesn't fit, you get `"..."` and `true`. It cuts by bytes, so it can split a multi-byte character.

```lua
local label, wasTruncated = utils.truncateText(windowTitle, 150)
ImGui.Text(label)
if wasTruncated then
    wu.Tooltips.ShowAlways(windowTitle)  -- full title on hover
end
```

### `parseSizeSpec(spec, available)`

Turns a size spec into pixels.

| Parameter | Type | Description |
|-----------|------|-------------|
| spec | number\|string\|nil | Pixels, a percentage like `"30%"`, or nil |
| available | number | The space a percentage is taken from, in pixels |

**Returns:** `number|nil`. Percentages round down to a whole pixel. nil, or any string that isn't a plain percentage (`"200px"`, `"abc"`), gives nil.

```lua
utils.parseSizeSpec(200, 800)    -- 200
utils.parseSizeSpec("25%", 800)  -- 200
utils.parseSizeSpec(nil, 800)    -- nil
```

This is how [splitter](splitter) panels read their size, min and max.

### `isCtrlHeld()` / `isShiftHeld()` / `isAltHeld()`

True while either the left or right key is down.

### `snapToIncrement(val, increment?)`

Rounds to the nearest step.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| val | number | - | The value |
| increment | number | 0.05 | Step size |

```lua
utils.snapToIncrement(0.37)        -- 0.35
utils.snapToIncrement(0.37, 0.1)   -- 0.4
```

The result is a float, so it can come out as 0.35000000000000003. Format it for display.

### `minIconButtonWidth(framePaddingX?)`

The narrowest an icon button can be: the width of the `DotsVertical` glyph (or `"..."` without IconGlyphs) plus frame padding on both sides. Call it while drawing.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| framePaddingX | number\|nil | `ImGui.GetStyle().FramePadding.x` | Frame padding to use |

You rarely need to call it. `wu.Controls.getFrameCache().minIconButtonWidth` has it for the current frame, and that's what the search bars and splitter use.

### `getDragSpeed(baseSpeed, multiplier?)`

Drag speed with Shift for fine control.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| baseSpeed | number | - | Normal drag speed |
| multiplier | number | 0.1 | Precision multiplier while Shift is held |

**Returns:** `baseSpeed` without Shift. With Shift, `baseSpeed * 0.1 * multiplier`, so 1/100th by default. The extra 0.1 cancels the 10x ImGui gives drags on Shift by itself.

### `cachedCalcTextSize(text, charWidth)`

`ImGui.CalcTextSize` width with a cache. Pass the current character width so the cache resets when the font or scale changes.

| Parameter | Type | Description |
|-----------|------|-------------|
| text | string\|nil | Text to measure. nil gives 0 |
| charWidth | number | Current character width, e.g. `wu.Controls.getFrameCache().charWidth` |

**Returns:** the width in pixels.

It holds up to 1024 strings and empties itself when full, so don't feed it endless generated text like timers.

### `cachedTruncateText(label, innerWidth, charWidth)`

`truncateText` with a cache, reset when `charWidth` changes.

| Parameter | Type | Description |
|-----------|------|-------------|
| label | string | Text to cut |
| innerWidth | number | Width in pixels |
| charWidth | number | Current character width |

**Returns:** `string, boolean`, as for `truncateText`.

Each label keeps its full width and its last cut. A label that fits costs nothing, and a cut is only redone when the width changes by a whole pixel. Same 1024-label cap as above.

## Color Conversion

Plain functions, no ImGui needed. RGB and HSL values are all 0-1.

### `HexToRGB(hex)`

6-digit hex to RGB, with or without `#`. Anything else (nil, wrong length, non-hex characters) gives grey, `0.5, 0.5, 0.5`.

| Parameter | Type | Description |
|-----------|------|-------------|
| hex | string\|nil | e.g. `"FF8800"` or `"#FF8800"` |

**Returns:** `r, g, b`

```lua
local r, g, b = utils.HexToRGB("FF0000")    -- 1, 0, 0
local r, g, b = utils.HexToRGB("#00FF00")   -- 0, 1, 0
local r, g, b = utils.HexToRGB(nil)         -- 0.5, 0.5, 0.5
```

### `RGBToHex(r, g, b)`

RGB to a 6-digit uppercase hex string. Values are clamped to 0-1 first, and nil counts as 0.

**Returns:** e.g. `"FF8800"`

```lua
local hex = utils.RGBToHex(1, 0, 0)         -- "FF0000"
local hex = utils.RGBToHex(0.5, 0.5, 0.5)   -- "808080"
```

### `RGBToHSL(r, g, b)`

RGB to HSL. Greys (r, g and b equal) come back with h and s at 0.

**Returns:** `h, s, l`

```lua
local h, s, l = utils.RGBToHSL(1, 0, 0)       -- 0, 1, 0.5 (red)
local h, s, l = utils.RGBToHSL(1, 1, 1)       -- 0, 0, 1 (white)
local h, s, l = utils.RGBToHSL(0.5, 0.5, 0.5) -- 0, 0, 0.5 (grey)
```
