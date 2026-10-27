# Tooltips

Hover tooltips for ImGui items: plain, colored, titled, bulleted, keybind hints and color swatches.

The module is exposed as `wu.Tooltips`.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local tips = wu.Tooltips

ImGui.Button("Save")
tips.Show("Save current settings")

ImGui.Button("Delete")
tips.ShowDanger("This cannot be undone!")
```

Every function here checks `ImGui.IsItemHovered()` itself, so call it straight after the item it describes.

> **WindowUtils' "Show Tooltips" checkbox** only switches tooltips in WindowUtils' own settings window. It doesn't touch your mod. To give your mod its own switch, pass it as `showTooltips` to [`controls.bind`](bind-system) for bound controls, and as the third argument of `Show` for your own calls. `alwaysShowTooltip = true` on a control keeps its tooltip on regardless.

## Configuration

### `setDefaultWidthPct(pct)`

Sets the default wrap width for `Show`, as a percentage of screen width. Default is 15. WindowUtils sets it from its own Tooltip Max Width slider at startup and whenever the player moves it. It's shared by every mod, so your value can get overwritten. Pass a width per call if you need a fixed one.

The percentage is of the 16:9 width, so ultrawide screens don't get extra-wide tooltips. It only applies to `Show` with a string. The table form of `Show`, `ShowWrapped` and the styled variants ignore it.

```lua
tips.setDefaultWidthPct(20)  -- 20% of screen width
```

## API Reference

### Basic Tooltips

### `Show(tooltip, widthPct?, show?)`

Shows a tooltip on hover. Takes a string or a `{title, bullets}` table. nil does nothing.

| Parameter | Type | Description |
|-----------|------|-------------|
| tooltip | string\|table\|nil | A string, or a `{title, bullets}` table. nil does nothing |
| widthPct | number | Wrap width as a percentage of screen width (strings only). `0` turns wrapping off |
| show | boolean | `false` hides it. Pass your mod's own tooltip setting here. nil or `true` shows it |

**String:** wraps at the default width (15% of screen width unless the player changed it). `widthPct = 0` keeps it on one line.

**Table:** `tooltip[1]` is a header line with a separator under it, and `tooltip[2]` is an array of bullet lines. Both are optional. `widthPct` does nothing here, and bullets don't wrap, so break long lines yourself.

```lua
-- Plain text
tips.Show("Save current settings")

-- 20% of screen width
tips.Show("Save current settings", 20)

-- No wrapping
tips.Show("Save current settings", 0)

-- Follows your mod's own setting
tips.Show("Save current settings", nil, mySettings.showTooltips)

-- Header and bullets
tips.Show({
    "controls.SectionHeader(label, before, after, iconGlyph?, tooltip?, opts?)",
    { "label  - section title text", "before  - pixels above separator", "after  - pixels below label" },
})
```

**`alwaysShowTooltip` on control opts:** controls that take a `tooltip` opt also take `alwaysShowTooltip = true`. Bound controls normally follow the context's `showTooltips`, and this opts one control out.

```lua
ctx:Checkbox("Enable Feature", "myKey", {
    tooltip = "Always visible regardless of tooltip setting",
    alwaysShowTooltip = true,
})
```

### `ShowAlways(text, widthPct?)` *(deprecated)*

> **Deprecated.** Use `tooltips.Show(text, widthPct)`. The first call prints a deprecation warning to the CET console.

Does the same as `Show(text, widthPct)`.

### `ShowWrapped(text, maxWidth?)`

Like `Show` with a string, but the wrap width is in pixels instead of a screen percentage.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| text | string | | Tooltip text |
| maxWidth | number | 300 | Wrap width in pixels |

```lua
ImGui.Button("Details")
tips.ShowWrapped("A longer description that wraps at exactly 250 pixels wide.", 250)
```

### Styled Tooltips

### `ShowTitled(title, description?)`

A title line, a separator, and grey description text. The description wraps at 300 pixels, the title doesn't wrap.

```lua
ImGui.Button("Export")
tips.ShowTitled("Export Settings", "Saves all presets to a JSON file in the mod folder.")
```

### `ShowColored(text, r, g, b, a?)`

Text in your own color (RGBA 0-1, alpha defaults to 1). Doesn't wrap.

### `ShowMuted(text)` / `ShowSuccess(text)` / `ShowDanger(text)` / `ShowWarning(text)`

Shortcuts for `ShowColored`:

| Function | Color |
|----------|-------|
| `ShowMuted` | Grey (0.6, 0.6, 0.6) |
| `ShowSuccess` | Green (0, 1, 0.7) |
| `ShowDanger` | Red (1, 0.3, 0.3) |
| `ShowWarning` | Yellow (1, 0.8, 0) |

### Info & Help Tooltips

### `ShowHelp(text)`

A blue `[?]` and the text, wrapped at 300 pixels. Good for explaining a setting.

```lua
ImGui.Checkbox("Auto-save", autoSave)
tips.ShowHelp("Automatically saves settings when changes are made.")
```

### `ShowKeybind(action, keybind)`

The action, then the key in grey brackets.

```lua
ImGui.Button("Reset")
tips.ShowKeybind("Reset to defaults", "Right-click")
```

### `ShowWithHint(text, hint?)`

The text, a separator, then a grey hint line. Neither wraps, so keep them short.

```lua
ImGui.SliderFloat("##vol", volume, 0, 1)
tips.ShowWithHint("Volume", "Right-click to reset")
```

### Multi-line Tooltips

### `ShowLines(lines)`

One line per string, no wrapping.

```lua
ImGui.Button("Info")
tips.ShowLines({"Line 1", "Line 2", "Line 3"})
```

### `ShowBullets(title?, bullets)`

An optional title with a separator, then bullet points.

```lua
ImGui.Button("Features")
tips.ShowBullets("Supported modes:", {"Standard", "Night Vision", "Thermal"})
```

### Color Tooltips

### `ShowColor(r, g, b, displayName, hex?)`

A small swatch, the color's name, and optionally its hex code.

| Parameter | Type | Description |
|-----------|------|-------------|
| r | number | Red (0.0-1.0) |
| g | number | Green (0.0-1.0) |
| b | number | Blue (0.0-1.0) |
| displayName | string | Name shown next to the swatch |
| hex | string\|nil | Shown under the name as `#RRGGBB`, uppercased. The `#` is optional. Left out when nil |

```lua
ImGui.Button("##color_preview")
tips.ShowColor(1.0, 0.5, 0.0, "Sunset Orange", "FF8000")

-- Without hex code
ImGui.Button("##swatch")
tips.ShowColor(0.2, 0.6, 1.0, "Sky Blue")
```
