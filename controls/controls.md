# Controls

Grid-based layout, styled buttons, sliders, inputs, hold-to-confirm buttons, bound controls, and layout helpers.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls

-- Slider with icon, 8-column width, right-click reset
local val, changed = c.SliderFloat(IconGlyphs.Reload, "mySlider", value, 0, 100, {
    format = "%.1f", cols = 8, default = 50, tooltip = "Brightness"
})

-- Full-width styled button
if c.Button("Apply", "active", -1) then apply(val) end
```

## Controls Reference

Everything is on `wu.Controls` (called `controls` or `c` in the examples).

| Control | Description |
|---------|-------------|
| `controls.Button(label, style?, width?, height?, opts?)` | Styled button |
| `controls.ToggleButton(label, isActive, width?, height?, opts?)` | Active/inactive toggle button |
| `controls.FullWidthButton(label, style?, opts?)` | Button filling the available width |
| `controls.DisabledButton(label, width?, height?)` | Greyed-out button that can't be clicked |
| `controls.DynamicButton(label, icon, opts?)` | Shows full text, cut-off text or just the icon, depending on width |
| `controls.StatusBar(label, value?, opts?)` | Status display, not clickable |
| `controls.ButtonRow(defs, opts?)` | Row of buttons that share the width |
| `controls.ButtonBlock(defs, opts?)` | Buttons that wrap onto more lines |
| `controls.getButtonRowMinWidth(id)` | Last measured minimum width of a row with an `id` |
| `controls.getButtonGroupWidth(groupId)` | Last measured width of a drag row button group |
| `controls.IconButton(icon, clickable?)` | Icon glyph on a see-through button |
| `controls.SliderFloat(icon, id, value, min, max, opts?)` | Float slider with icon |
| `controls.SliderInt(icon, id, value, min, max, opts?)` | Integer slider with icon |
| `controls.SliderDisabled(icon?, label)` | Greyed-out slider placeholder |
| `controls.TimeSlider(icon, id, value, opts?)` | Time-of-day slider (AM/PM) |
| `controls.DragFloat(icon, id, value, min, max, opts?)` | Float drag, Shift for precision |
| `controls.DragInt(icon, id, value, min, max, opts?)` | Integer drag, Shift for precision |
| `controls.DragFloatRow(icon, id, drags, opts?)` | Row of float drags |
| `controls.DragIntRow(icon, id, drags, opts?)` | Row of integer drags |
| `controls.TimeDrag(icon, id, value, opts?)` | Time-of-day drag (AM/PM) |
| `controls.InputText(icon, id, text, opts?)` | Text input with icon |
| `controls.InputFloat(icon, id, value, opts?)` | Float input with step buttons |
| `controls.InputInt(icon, id, value, opts?)` | Integer input with step buttons |
| `controls.Checkbox(label, value, opts?)` | Checkbox with optional icon and reset |
| `controls.Combo(icon, id, index, items, opts?)` | Dropdown with icon, 0-based index |
| `controls.StringCombo(icon, id, value, items, opts?)` | Dropdown that stores the item string |
| `controls.SearchBar(state, opts?)` | Search input with magnify/clear icon |
| `controls.SearchBarPlain(state, opts?)` | Search input with placeholder text |
| `controls.ProgressBar(fraction, width?, height?, overlay?, style?)` | Styled progress bar |
| `controls.ColorEdit4(icon, id, color, opts?)` | Colour picker with icon |
| `controls.SwatchGrid(id, colors, selectedHex, onSelect, config?)` | Colour swatch grid |
| `controls.HoldButton(id, label, opts?)` | Hold-to-confirm button |
| `controls.ActionButton(id, label, opts?)` | Click button with a hold action on the side |
| `controls.StatusRow(id, label, labelStyle?, actionDef?, opts?)` | Status label with an optional hold-action icon |
| `controls.getHoldProgress(id)` | Hold progress of a hold button, or nil |
| `controls.ShowHoldProgress(sourceId, width?, style?)` | Progress bar for another button's hold |
| `controls.getFirstActiveHoldProgress(ids)` | Progress and ID of the first active hold |
| `controls.ShowFirstActiveHoldProgress(ids, width?, style?)` | Progress bar for the first active hold |
| `controls.resetHoldState(id)` / `controls.resetAllHoldStates()` | Clear hold state |
| `controls.Panel(id, contentFn, opts?)` | Styled child window panel |
| `controls.getPanelAutoHeight(id)` | Measured height of a `height = "auto"` panel |
| `controls.PanelGroup(id, contentFn, opts?)` | Group-based panel, no nested scroll |
| `controls.BeginFillChild(id, opts?)` | Fill the remaining height |
| `controls.EndFillChild(id)` | End a fill child |
| `controls.Row(id, defs, opts?)` | Horizontal child window layout |
| `controls.MultiRow(id, rows, defs, opts?)` | Multi-row cell layout |
| `controls.Column(id, defs, opts?)` | Vertical child window layout |
| `controls.Separator(spacingBefore?, spacingAfter?)` | Horizontal separator |
| `controls.SectionHeader(label, spacingBefore?, spacingAfter?, iconGlyph?, tooltip?, opts?)` | Separator and label |
| `controls.HeaderIconGlyph(opts)` | Icon on the right of the current line |
| `controls.TextMuted(text)` | Grey text |
| `controls.TextSuccess(text)` | Green text |
| `controls.TextDanger(text)` | Red text |
| `controls.TextWarning(text)` | Yellow text |
| `controls.bind(data, defaults?, onSave?, opts?)` | Bound control context |
| `controls.unbind(ctx)` | Hand a bind context back to the pool |
| `controls.ColWidth(cols, gap?, hasIcon?)` | Width of a column span |
| `controls.RemainingWidth(offset?)` | Remaining width |
| `controls.Scaled(value)` | 1080p value scaled to the current resolution |
| `controls.Scrubber(id, value, max, opts?)` | Seek bar with markers and a playhead |
| `controls.FormatScrubTime(seconds)` | Time text the Scrubber uses |
| `controls.Graph(id, samples, opts?)` | Curve over a track with bands, markers and a playhead. Lines up with a Scrubber |
| `controls.getFrameCache()` | This frame's style metrics, see [Frame Cache](#frame-cache) |

Anything else you can reach on `controls` is internal wiring, not supported API.

**Per-frame cost.** Called without `opts`, a control allocates nothing of its own: a missing opts table is swapped for one shared, read-only empty table. Bound controls (see [bind](bind)) keep one small table per key on the bind context for what they fill in, with or without opts. The rest is on you: build defs, opts and colour tables once and reuse them, instead of writing table literals in the call.

## Sub-File Index

| File | Contents |
|------|----------|
| [buttons](buttons) | Button, ToggleButton, FullWidthButton, DisabledButton, StatusBar, DynamicButton, ButtonRow, ButtonBlock |
| [sliders](sliders) | SliderFloat, SliderInt, SliderDisabled, TimeSlider |
| [drags](drags) | DragFloat, DragInt, DragFloatRow, DragIntRow, TimeDrag, Preset Colors |
| [inputs](inputs) | InputText, InputFloat, InputInt, Checkbox, Combo, StringCombo, SearchBar, SearchBarPlain |
| [holdbuttons](holdbuttons) | HoldButton, ActionButton, StatusRow, hold progress helpers |
| [display](display) | ProgressBar, ColorEdit4, SwatchGrid, Text*, Separator, SectionHeader, HeaderIconGlyph |
| [scrubber](scrubber) | Scrubber (seek bar with markers), FormatScrubTime |
| [graph](graph) | Graph (a curve over the same track as the Scrubber) |
| [layout](layout) | Row, MultiRow, Column, BeginFillChild/EndFillChild, Panel, PanelGroup |
| [bind](bind) | bind/unbind, all bound methods |

## Grid System

Widths come from a 12-column grid, like Bootstrap's, worked out from the space left in the window.

### `ColWidth(cols, gap?, hasIcon?)`

Pixel width for a span of columns.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| cols | number | 12 | Columns to span, clamped to 1-12 |
| gap | number | ItemSpacing.x | Gap between columns in pixels |
| hasIcon | boolean | false | The control has an icon in front. The icon and control together fill the span |

**Returns:** `number`, the width in pixels. Never less than 20 px at 1080p (scaled).

```lua
-- Half-width button
c.Button("Save", "active", c.ColWidth(6))

-- Three equal buttons on one line
for i, label in ipairs({"A", "B", "C"}) do
    if i > 1 then ImGui.SameLine() end
    c.Button(label, "inactive", c.ColWidth(4))
end
```

### `RemainingWidth(offset?)`

Width left on the line, minus `offset` (default 0).

### `Scaled(value)`

Scales a value picked at 1080p to the current screen height and rounds it to a whole pixel. The resolution is read at startup and each time the overlay opens.

## Architecture

The controls live in `modules/controls/`:

| Sub-Module | Contents |
|------------|----------|
| `core.lua` | Frame cache, Scaled, ColWidth, RemainingWidth, IconButton, time helpers |
| `display.lua` | ProgressBar, ColorEdit4, SwatchGrid, Text*, Separator, SectionHeader, HeaderIconGlyph |
| `buttons.lua` | Button, ToggleButton, FullWidthButton, DisabledButton, StatusBar, DynamicButton, ButtonRow, ButtonBlock |
| `sliders.lua` | SliderFloat, SliderInt, SliderDisabled, TimeSlider |
| `holdbuttons.lua` | HoldButton, ActionButton, StatusRow, hold progress helpers |
| `inputs.lua` | InputText, InputFloat, InputInt, Checkbox, Combo, StringCombo, SearchBar, SearchBarPlain |
| `combo.lua` | The dropdown Combo and StringCombo draw with (internal, not on `controls`) |
| `drags.lua` | DragFloat, DragInt, DragFloatRow, DragIntRow, TimeDrag |
| `layout.lua` | Row, MultiRow, Column, BeginFillChild, EndFillChild |
| `panels.lua` | PanelGroup, Panel |
| `scrubber.lua` | Scrubber, FormatScrubTime |
| `graph.lua` | Graph |
| `track.lua` | The x geometry Scrubber and Graph share (internal, not on `controls`) |
| `bind.lua` | bind/unbind and the bound methods |

`modules/controls.lua` gathers them into the one `controls` table.

## Frame Cache

### `cacheFrameState()`

Fills the frame cache. WindowUtils calls it from its own `onDraw` every frame the overlay is open, so you don't need to. If something reads the cache before that, like a mod drawing with the overlay closed, it fills itself.

### `getFrameCache()`

Returns this frame's style metrics. Handy for sizes that should follow the font and resolution.

**Returns:** `table` with fields:

| Field | Source | Description |
|-------|--------|-------------|
| itemSpacingX | Style.ItemSpacing.x | Horizontal spacing between items |
| itemSpacingY | Style.ItemSpacing.y | Vertical spacing between items |
| framePaddingX | Style.FramePadding.x | Horizontal frame padding |
| windowPaddingX | Style.WindowPadding.x | Horizontal window padding |
| windowPaddingY | Style.WindowPadding.y | Vertical window padding |
| fontSize | GetFontSize() | Current font size |
| frameHeight | Font size + 2x FramePadding.y | Height of a framed widget, same as GetFrameHeight() |
| textLineHeight | Font size + ItemSpacing.y | Same as GetTextLineHeightWithSpacing() |
| frameRounding | Style.FrameRounding | Corner rounding of framed widgets |
| childRounding | Style.ChildRounding | Corner rounding of child windows |
| minIconButtonWidth | Computed | Narrowest icon button (icon + 2x FramePadding.x) |
| charWidth | CalcTextSize("M") | Width of "M" |
| ellipsisWidth | CalcTextSize("...") | Width of "..." |
| displayWidth | GetDisplayResolution() | Screen width in pixels, read at startup and when the overlay opens |
| displayHeight | GetDisplayResolution() | Screen height in pixels, read at startup and when the overlay opens |

```lua
local cache = c.getFrameCache()
local headerH = cache.frameHeight
```
