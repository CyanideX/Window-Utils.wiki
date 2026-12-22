# Styles

Push/pop pairs for WindowUtils' look: buttons, outlined frames, coloured drags, text colours and scrollbars. Every Push has a matching Pop, and they have to stay balanced like any ImGui push.

The module is exposed as `wu.Styles`.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local styles = wu.Styles

-- Green "active" button
styles.PushButtonActive()
if ImGui.Button("Save", 120, 0) then save() end
styles.PopButtonActive()

-- By name
styles.PushButton("danger")
ImGui.Button("Delete", 120, 0)
styles.PopButton("danger")
```

## Color Palette

All colours are `{r, g, b, a}` tables with 0-1 values, in `styles.colors.<key>`.

| Key | RGBA | Usage |
|-----|------|-------|
| `green` | 0, 1, 0.7, 1 | Active, success |
| `greenHover` | 0, 0.8, 0.56, 1 | Green hovered |
| `greenActive` | 0.1, 0.8, 0.6, 1 | Green pressed |
| `blue` | 0.14, 0.27, 0.43, 1 | Default, inactive |
| `blueHover` | 0.26, 0.59, 0.98, 1 | Blue hovered |
| `blueActive` | 0.3, 0.3, 0.3, 1 | Blue pressed |
| `red` | 1, 0.3, 0.3, 1 | Danger, delete |
| `redHover` | 1, 0.45, 0.45, 1 | Red hovered |
| `redActive` | 1, 0.45, 0.45, 1 | Red pressed |
| `yellow` | 1, 0.8, 0, 0.8 | Warning |
| `yellowHover` | 1, 0.9, 0.2, 1 | Yellow hovered |
| `yellowActive` | 1, 0.9, 0.2, 1 | Yellow pressed |
| `orange` | 1, 0.6, 0, 1 | Accent |
| `orangeHover` | 1, 0.7, 0.1, 1 | Orange hovered |
| `orangeActive` | 0.9, 0.5, 0, 1 | Orange pressed |
| `grey` | 0.3, 0.3, 0.3, 1 | Disabled |
| `greyHover` | 0.35, 0.35, 0.35, 1 | Grey hovered |
| `greyActive` | 0.35, 0.35, 0.35, 1 | Grey pressed |
| `greyText` | 0.5, 0.5, 0.5, 1 | Subdued text |
| `greyLight` | 0.6, 0.6, 0.6, 1 | Muted text |
| `greyDim` | 0.7, 0.7, 0.7, 1 | Dimmed text |
| `textBlack` | 0, 0, 0, 1 | Dark text on bright buttons |
| `textWhite` | 1, 1, 1, 1 | Light text on dark buttons |
| `transparent` | 0, 0, 0, 0 | Invisible |
| `frameBg` | 0.12, 0.26, 0.42, 0.3 | Outlined control background |
| `frameBorder` | 0.24, 0.59, 1, 0.35 | Outlined control border |
| `outlinedDangerBg` | 0.78, 0.19, 0.19, 0.10 | Danger outlined background |
| `outlinedDangerBorder` | 0.78, 0.19, 0.19, 0.47 | Danger outlined border |
| `outlinedSuccessBg` | 0.13, 0.79, 0.60, 0.10 | Success outlined background |
| `outlinedSuccessBorder` | 0.13, 0.79, 0.59, 0.30 | Success outlined border |
| `outlinedHoverBorder` | 0.26, 0.59, 0.98, 1 | Hovered outlined border (search bar) |
| `outlinedActiveBorder` | 0, 1, 0.70, 1 | Focused outlined border (search bar) |
| `sliderDisabledBg` | 0.65, 0.7, 1, 0.045 | Disabled slider background |
| `splitterHover` | 0.3, 0.5, 0.7, 0.5 | Splitter bar hovered |
| `splitterDrag` | 0, 1, 0.7, 0.6 | Splitter bar dragged |
| `splitterIcon` | 0.6, 0.6, 0.7, 1 | Splitter icon, idle |
| `splitterIconHi` | 1, 1, 1, 1 | Splitter icon, active |
| `scrollbarBg` | 0, 0, 0, 0 | Scrollbar track |
| `scrollbarGrab` | 0.8, 0.8, 1, 0.4 | Scrollbar thumb |
| `scrollbarHover` | 0.8, 0.8, 1, 0.6 | Scrollbar thumb hovered |
| `scrollbarActive` | 0.8, 0.8, 1, 0.8 | Scrollbar thumb dragged |

These are the live tables WindowUtils draws with. Read them, don't write to them, or you'll recolour every mod using WU.

## API Reference

### Button Styles

Each named style has its own Push/Pop pair. Most push 4 colours (Button, ButtonHovered, ButtonActive, Text) and centred text. Three are different:

- `PushButtonLabelOutlined` adds a 2 px border in `frameBorder` (5 colours, 2 vars).
- `PushButtonTransparent` leaves Text alone and zeroes ItemInnerSpacing (3 colours, 2 vars).
- `PushButtonFrameless` leaves Text alone and zeroes FramePadding (3 colours, 1 var).

| Push | Pop | Look |
|------|-----|------|
| `PushButtonActive()` | `PopButtonActive()` | Green, dark text |
| `PushButtonInactive()` | `PopButtonInactive()` | See-through blue, white text |
| `PushButtonDanger()` | `PopButtonDanger()` | Red, dark text |
| `PushButtonWarning()` | `PopButtonWarning()` | Amber, dark text |
| `PushButtonUpdate()` | `PopButtonUpdate()` | Green, dark text |
| `PushButtonDisabled()` | `PopButtonDisabled()` | Grey, grey text |
| `PushButtonStatusbar()` | `PopButtonStatusbar()` | Faint background, yellow text |
| `PushButtonLabel()` | `PopButtonLabel()` | Dark blue, white text |
| `PushButtonLabelOutlined()` | `PopButtonLabelOutlined()` | Dark blue, white text, blue border |
| `PushButtonTransparent()` | `PopButtonTransparent()` | No background, no inner spacing |
| `PushButtonFrameless()` | `PopButtonFrameless()` | No background, no frame padding |

### `PushButton(styleNameOrTable)` / `PopButton(styleNameOrTable)`

Takes a style name or your own colour table.

```lua
-- By name
styles.PushButton("active")
styles.PopButton("active")

-- Your own colours
local PURPLE = {
    bg = {0.2, 0, 0.5, 1},
    hover = {0.3, 0.1, 0.6, 1},
    active = {0.15, 0, 0.4, 1},
    text = {1, 1, 1, 1},
    border = true,  -- the standard 2 px blue border
}
styles.PushButton(PURPLE)
styles.PopButton(PURPLE)

-- Outlined tag with its own border and corners
local TAG = {
    bg = {0.06, 0.14, 0.11, 1}, hover = {0.06, 0.14, 0.11, 1}, active = {0.06, 0.14, 0.11, 1},
    text = {0, 0.88, 0.63, 1},
    borderColor = {0.05, 0.42, 0.32, 1},  -- turns the border on in this colour
    borderSize = 1,                       -- default 2
    rounding = 4,                         -- default: the theme's frame rounding
}
styles.PushButton(TAG)
styles.PopButton(TAG)
```

Pop with the same table you pushed. `PopButton` works out what to pop from whether the table has `border`, `borderColor` or `rounding`.

Valid names: `"active"`, `"inactive"`, `"danger"`, `"warning"`, `"update"`, `"disabled"`, `"success"`, `"statusbar"`, `"label"`, `"labelOutlined"`, `"transparent"`, `"frameless"`. `"success"` is the same as `"active"`.

An unknown name pushes or pops nothing, and the first time it comes up you get `[WindowUtils] PushButton: unknown style '<name>'` (or `PopButton`) in the log, once per name. The stack stays balanced but your button comes out in the default theme, so look for that line when a button looks wrong.

Table keys: `bg`, `hover`, `active`, `text`, `border`, `borderColor`, `borderSize`, `rounding`. Missing colours fall back to `blue`, `blueHover`, then `hover` or `blueActive` for `active`, and `textWhite`.

`controls.Button` and `ButtonRow` slots take the same names and tables as their style.

### `buttonDefaults`

The colour tables behind each named style, in `styles.buttonDefaults.<name>`.

```lua
local danger = styles.buttonDefaults.danger
-- { bg = {1, 0.3, 0.3, 0.88}, hover = {1, 0.38, 0.38, 1}, ... }
```

Keys: `active`, `inactive`, `danger`, `warning`, `update`, `disabled`, `success`, `statusbar`, `label`, `labelOutlined`, `transparent`, `frameless`.

`success` is the same table as `active`, so changing one changes both.

### Outlined Styles

For sliders, progress bars, inputs and other framed controls. Each pushes FrameBg, Border, PlotHistogram and a 2 px border.

| Push | Pop | Look |
|------|-----|------|
| `PushOutlined()` | `PopOutlined()` | Blue border, dark frame |
| `PushOutlinedHover()` | `PopOutlinedHover()` | Bright blue border, the hovered search bar |
| `PushOutlinedActive()` | `PopOutlinedActive()` | Green border, the focused search bar |
| `PushOutlinedDanger()` | `PopOutlinedDanger()` | Red border, red fill |
| `PushOutlinedSuccess()` | `PopOutlinedSuccess()` | Green border, green fill |

### Drag Color Theming

#### `dragBgBase`

Base background for drags: `{ 0.12, 0.26, 0.50 }`, no alpha.

#### `dragColors`

Axis colours for `DragFloatRow` and `DragIntRow`:

```lua
styles.dragColors = {
    x = { 0.8, 0.3, 0.3, 1.0 },   -- red
    y = { 0.3, 0.7, 0.3, 1.0 },   -- green
    z = { 0.3, 0.5, 0.9, 1.0 },   -- blue
}
```

#### `PushDragColor(color)` / `PopDragColor()`

Faint blue frame with the axis colour on hover, press and border. Returns `true` when it pushed (4 colours, 1 var), or `false` and pushes nothing when `color` isn't a table of 4 values. Only call `PopDragColor()` when it returned `true`.

#### `PushDragDisabled()` / `PopDragDisabled()`

The faded look for disabled drags, also what [lists](lists) put on inactive rows. Pushes 8 colours and sets FrameBorderSize to 0.

#### `PushDragStyle(el, dim, wasHovered)` / `PopDragStyle(styleType, trulyDisabled)`

Picks the drag look `DragFloatRow` and `DragIntRow` use.

| Parameter | Type | Description |
|-----------|------|-------------|
| el | table | Drag definition. Reads `.color` |
| dim | boolean\|string\|nil | `true` disables it for real (`BeginDisabled`). `"dimmed"` looks disabled until hovered, then outlined. `"dimmedColor"` looks disabled until hovered, then shows its colour |
| wasHovered | boolean | Whether it was hovered last frame |

**Returns:** `styleType, trulyDisabled`. Pass both to `PopDragStyle`. `styleType` is `"disabled"`, `"outlined"` or `"color"`. Without `dim`, a drag with a valid `color` gets `"color"`, otherwise `"outlined"`.

### Text Styles

| Push | Pop | Color |
|------|-----|-------|
| `PushTextMuted()` | `PopTextMuted()` | `greyLight` |
| `PushTextSuccess()` | `PopTextSuccess()` | `green` |
| `PushTextDanger()` | `PopTextDanger()` | `red` |
| `PushTextWarning()` | `PopTextWarning()` | `yellow` |

### Other Styles

| Push | Pop | Purpose |
|------|-----|---------|
| `PushSliderDisabled()` | `PopSliderDisabled()` | Grey slider grab, faded frame |
| `PushCheckboxActive()` | `PopCheckboxActive()` | Green checkmark |

### Scrollbar Styles

`PushScrollbar(opts?)` / `PopScrollbar()`

Clear track, rounded light thumb.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| size | number | `getScrollbarSize()` | Thickness |
| rounding | number | 10 | Thumb rounding |
| bg | table | `scrollbarBg` | Track colour |
| grab | table | `scrollbarGrab` | Thumb colour |
| hover | table | `scrollbarHover` | Thumb hovered |
| active | table | `scrollbarActive` | Thumb dragged |

### `getScrollbarSize()`

The default scrollbar thickness: `max(6, floor(fontSize * 0.4))`. Call it while drawing, it reads the current font size.

### External Window Styles

`PushExternalWindow(overrideStyling, disableScrollbar)` / `PopExternalWindow(varCount, colorCount)`

Scrollbar styling for a window you open yourself. `disableScrollbar` hides the scrollbar. Otherwise `overrideStyling` gives it WindowUtils' scrollbar, and with neither nothing is pushed. Push before that window's `Begin`, pop after its `End`. WindowUtils doesn't put this on other mods' windows.

**Returns (Push):** `varCount, colorCount`. Pass both to Pop.

### `ToColor(c)`

Turns a `{r, g, b, a}` table into an ImGui U32 colour, for draw list calls. Alpha defaults to 1.

### `resolveColor(c)`

Turns a colour name (`"green"`, `"greyText"`) into its `styles.colors` table. Tables and nil come back as they are. An unknown name returns nil and logs `[WindowUtils] Unknown colour '<name>'` once.

## Spacing Defaults

```lua
styles.spacing = {
    framePaddingX = 6,
    framePaddingY = 6,
    itemSpacingX = 6,
    itemSpacingY = 8
}
```
