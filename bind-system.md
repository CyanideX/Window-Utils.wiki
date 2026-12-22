# Bind System

`Controls.bind()` wraps your settings table so each control reads, writes, saves and resets itself. Add a defs table and you also get search dimming, including section headers that dim when nothing under them matches.

## Why Use Bind?

Without bind, every control needs its own read/write/save:

```lua
local val, changed = controls.SliderFloat(icon, "id_brightness", settings.brightness, 0, 10)
if changed then
    settings.brightness = val
    saveSettings()
end
```

With bind it's one line per control:

```lua
local c = controls.bind(settings, defaults, saveSettings)
c:SliderFloat(icon, "brightness", 0, 10)
```

What you get:
1. Read/write: each control uses `data[key]` directly.
2. Right-click reset to `defaults[key]`.
3. Search dimming: controls that don't match the search fade out.
4. Section headers that fade when none of their category matches.

| Capability | Bind (`c:Method`) | Raw (`controls.Method`) |
|---|---|---|
| Reads from data table | Yes | No (manual) |
| Writes on change | Yes | No (manual) |
| Right-click reset | Yes, from `defaults` | Only if you pass `opts.default` |
| onSave callback | Yes | No (manual) |
| Search dimming on controls | Yes (with defs) | No |
| SectionHeader search dimming | Yes (by category) | No (always full opacity) |
| Def-driven config (icon, min, max, tooltip) | Yes | No |
| Per-control onChange | Yes | No (check `changed`) |

Raw controls are still the right pick for one-off UI that isn't a saved setting. For a settings panel, use bind.


## Defs Table

The defs table is keyed by setting key. Each entry says what the control is called, which category it sits in and what search terms find it. Pass it as `bindOpts.defs` and bind uses it for search dimming, for filling in missing arguments (icon, min, max, tooltip, items) and for linking controls to their section headers.

### Required Fields

A partial def never errors, but search dimming and category headers only work on entries that have these, so treat them as required:

| Field | Type | Description |
|-------|------|-------------|
| `label` | string | Searched along with `searchTerms`. A bound `Checkbox` searches its own label instead. |
| `category` | string | Links the control to a `SectionHeader` with the same category. |
| `searchTerms` | string | Extra space-separated words to match. |

### Optional Fields

These fill in what the control call leaves out. Anything you pass in the call's `opts` (or as an argument) wins.

| Field | Type | Description |
|-------|------|-------------|
| `tooltip` | string | Hover tooltip. Also searched when `searchTooltips` is on, or when the def has no `label`. |
| `icon` | string | IconGlyphs key or glyph. Used when the call's `icon` is nil. Not used by `Checkbox`. |
| `min` | number | Slider/drag minimum, used when the call passes nil. |
| `max` | number | Slider/drag maximum, used when the call passes nil. |
| `items` | table | Item labels for `Combo`/`StringCombo`, used when the call passes nil. |
| `format` | string | Printf format for sliders and drags, e.g. `"%.1f"`. |
| `percent` | boolean | Sliders and drags show where the value sits between min and max as a percentage. Replaces `format`. |
| `transform` | table | `{ read = fn, write = fn }`. `read(stored)` gives the shown value, `write(shown)` gives the stored one. Sliders, drags and `Combo` only. |
| `onChange` | function | `onChange(newValue, key)`, after `onSave`. Not used by `SwatchGrid` or the drag rows. |
| `alwaysShowTooltip` | boolean | Shows the tooltip even when `showTooltips` has turned tooltips off. |

`percent` goes by the shown value, after any `transform`, and needs min and max to be numbers.

### Categories

`c:SectionHeader(text, category)` looks for any def in that category that matches the search. If none do, the header dims. Give each def a category and draw a header with the same string. That's it, no per-control dimming code. The header only dims itself. The controls under it dim on their own match.

Categories can nest with dots (`"appearance.colors"`). See [Category Hierarchy](#category-hierarchy-dot-separated).

### Example

```lua
local defs = {
    brightness  = { label = "Brightness",         category = "display",  searchTerms = "brightness light" },
    contrast    = { label = "Contrast",           category = "display",  searchTerms = "contrast tone" },
    gamma       = { label = "Gamma",              category = "display",  searchTerms = "gamma curve", min = 0.5, max = 3.0, format = "%.2f" },

    autoSave    = { label = "Auto Save",          category = "behavior", searchTerms = "auto save persist", tooltip = "Save settings automatically on change" },
    snapToGrid  = { label = "Snap to Grid",       category = "behavior", searchTerms = "snap grid align" },
    gridSize    = { label = "Grid Size",          category = "behavior", searchTerms = "grid size spacing", min = 4, max = 64, icon = "Grid" },

    showNotify  = { label = "Show Notifications", category = "alerts",   searchTerms = "notification alert popup" },
    soundOn     = { label = "Sound Effects",      category = "alerts",   searchTerms = "sound audio sfx", tooltip = "Play a sound on notification" },
    volume      = { label = "Volume",             category = "alerts",   searchTerms = "volume level loudness", min = 0, max = 100, percent = true },
}
```

For a real one, LUTSwitcher3's `ui/uidefs.lua` builds its settings defs from a flat list in `buildSettingsDefs()`.

## Controls.bind() API

### Function Signature

```lua
local c = controls.bind(data, defaults, onSave, bindOpts)
```

Returns a bind context. Every bound control is a method on it (`c:Checkbox(...)`), not a `controls.*` function.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | table | Yes | Your settings table. Controls read and write `data[key]`. |
| `defaults` | table or nil | No | Right-click reset values, by key. |
| `onSave` | function or nil | No | Called with no arguments after any change. |
| `bindOpts` | table or nil | No | IDs, search and defs. See below. |

#### data

The live settings table. Controls read `data[key]` every frame and write the new value back as soon as it changes.

```lua
local settings = { brightness = 5, vsync = true, theme = 0 }
local c = controls.bind(settings, nil, nil)
c:SliderFloat(nil, "brightness", 0, 10)
```

#### defaults

Same keys as `data`. Right-clicking a control sets it back to `defaults[key]`. If `defaults` or `defaults[key]` is nil, right-click does nothing.

```lua
local defaults = { brightness = 5, vsync = true, theme = 0 }
local c = controls.bind(settings, defaults, saveSettings)
-- Right-clicking the brightness slider sets settings.brightness back to 5
```

#### onSave

Called with no arguments after any change, once the new value is in `data[key]` and before the control's `onChange`. Put your save-to-disk here.

```lua
local function saveSettings()
    local file = io.open("settings.json", "w")
    if file then
        file:write(json.encode(settings))
        file:close()
    end
end
local c = controls.bind(settings, defaults, saveSettings)
```

#### bindOpts

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `idPrefix` | string | `""` | Put in front of the key for ImGui IDs. Lookups in `data` and `defaults` still use the plain key. Use it when two bind contexts draw the same keys in one window. `Checkbox` ignores it, its ID is its label. |
| `search` | search state or nil | nil | A `wu.Search` state. With `defs`, turns on search dimming. |
| `defs` | table or nil | nil | The defs table. Needed for search dimming and def-driven fields. |
| `searchTooltips` | boolean | false | Also match def tooltips. By default only label and searchTerms are checked. |
| `showTooltips` | boolean, function or nil | nil | `false`, or a function returning `false`, turns off the hover tooltips of every bound control and `ToggleButtonRow` toggle. Lets a mod follow its own "show tooltips" setting. A function is called each frame. `alwaysShowTooltip` still wins. |

```lua
local c = controls.bind(settings, defaults, saveSettings, {
    idPrefix = "mymod_",
    search = mySearchState,
    defs = myDefs,
    searchTooltips = true,
})
```

### Controls.unbind(ctx)

```lua
controls.unbind(ctx)
```

Hands the context back to a pool so the next `controls.bind()` reuses it instead of making a new table. It's optional: a context you don't unbind just gets garbage collected. Call it when you're done drawing with the context for the frame, and don't touch the context after that.

```lua
local c = controls.bind(settings, defaults, saveSettings, opts)
-- ... draw controls ...
controls.unbind(c)
```


## Bound Control Methods

What they all do:

- **Read**: the current value comes from `data[key]` each frame.
- **Write**: a change goes straight into `data[key]`.
- **Right-click reset** to `defaults[key]`, when there is one.
- **onSave** runs after every change.
- **Def fields**: missing arguments and opts (icon, min, max, items, tooltip, format, percent, transform) come from the key's def.
- **Your opts are only read.** What bind fills in (def fields, the default, row state) goes in its own table on the context, never in the `opts` you pass. One opts table can be shared by several controls and reused every frame.
- **Search dimming**: while a search is active, controls that don't match draw at the search's `dimAlpha`. `SwatchGrid` and `ToggleButtonRow` never dim.

### c:Checkbox(label, key, opts)

A checkbox bound to `data[key]` (boolean).

```lua
c:Checkbox("Enable VSync", "vsync")
c:Checkbox("Show FPS", "showFps", { tooltip = "Shows a framerate counter" })
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `label` | string | Label text. It's also the ImGui ID and the search text. |
| `key` | string | Data key (boolean). |
| `opts` | table or nil | Options (see below). |

**opts fields:** `icon`, `default`, `tooltip`, `alwaysShowTooltip`, `onChange`

`icon` only comes from opts here, never from the def.

**Returns:** `newValue` (boolean), `changed` (boolean)

---

### c:SliderFloat(icon, key, min, max, opts)

A float slider bound to `data[key]`. Ctrl+click to type a value.

```lua
c:SliderFloat(IconGlyphs.Brightness6, "brightness", 0, 10)
c:SliderFloat(nil, "gamma", nil, nil, { format = "%.2f" })  -- min/max from defs
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `icon` | string or nil | Icon glyph or IconGlyphs key. Nil uses the def's `icon`. |
| `key` | string | Data key (number). |
| `min` | number or nil | Minimum. Nil uses the def's `min`. |
| `max` | number or nil | Maximum. Nil uses the def's `max`. |
| `opts` | table or nil | Options (see below). |

**opts fields:** `format`, `tooltip`, `alwaysShowTooltip`, `cols`, `default`, `transform`, `percent`, `onChange`

**Returns:** `newValue` (number), `changed` (boolean)

---

### c:SliderInt(icon, key, min, max, opts)

Integer version of `SliderFloat`.

```lua
c:SliderInt(IconGlyphs.Grid, "gridSize", 4, 64)
```

**Parameters:** Same as `SliderFloat`, with integers.

**opts fields:** `format`, `tooltip`, `alwaysShowTooltip`, `cols`, `default`, `transform`, `percent`, `onChange`

**Returns:** `newValue` (integer), `changed` (boolean)

---

### c:DragFloat(icon, key, min, max, opts)

A float drag bound to `data[key]`. Drag to change it, Ctrl+click to type, hold Shift to drag slower.

```lua
c:DragFloat(nil, "offsetX", -100, 100, { speed = 0.5 })
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `icon` | string or nil | Icon glyph or IconGlyphs key. Nil uses the def's `icon`. |
| `key` | string | Data key (number). |
| `min` | number or nil | Minimum. Nil uses the def's `min`. |
| `max` | number or nil | Maximum. Nil uses the def's `max`. |
| `opts` | table or nil | Options (see below). |

**opts fields:** `speed`, `format`, `tooltip`, `alwaysShowTooltip`, `cols`, `default`, `transform`, `percent`, `precisionMultiplier`, `noPrecision`, `onChange`

**Returns:** `newValue` (number), `changed` (boolean)

---

### c:DragInt(icon, key, min, max, opts)

Integer version of `DragFloat`.

```lua
c:DragInt(nil, "columns", 1, 12)
```

**Parameters:** Same as `DragFloat`, with integers.

**opts fields:** `speed`, `format`, `tooltip`, `alwaysShowTooltip`, `cols`, `default`, `transform`, `percent`, `precisionMultiplier`, `noPrecision`, `onChange`

**Returns:** `newValue` (integer), `changed` (boolean)

---

### c:DragFloatRow(icon, keys, min, max, opts)

A row of float drags, one per key. Good for X/Y/Z or any group of numbers that belong on one line.

```lua
c:DragFloatRow(IconGlyphs.ArrowAll, {"posX", "posY", "posZ"}, -1000, 1000, {
    speed = 1.0,
    drags = {
        { label = "X" },
        { label = "Y" },
        { label = "Z" },
    },
})
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `icon` | string or nil | Icon glyph at the start of the row. |
| `keys` | table | Data keys, one per drag. |
| `min` | number | Minimum for every drag. |
| `max` | number | Maximum for every drag. |
| `opts` | table or nil | Options (see below). |

**opts fields:** `drags` (per-drag fields, by position), `speed`, `cols`, `mode`, `def`, `tooltip`, `precisionMultiplier`, `noPrecision`, `spacing`, `id`, `onChange`

- `drags[i]` takes the [drag row fields](drags) (`label`, `min`, `max`, `default`, colours and so on) for the drag at that position. They're read every frame, so you can change them on the fly, and they win over the row's `min`, `max` and `defaults[key]`.
- `def` names a defs entry whose fields fill in any opts you left out.
- `id` replaces `keys[1]` in the row's ID. Use it when two rows start with the same key.
- Search dimming goes by the def of `keys[1]`.
- `opts.onChange(values, keys)` fires once per change, after the new values are in `data` and `onSave` has run. `values` has one number per key, in order. It's the same table every frame, so copy out what you need.
- An `onChange` on a single drag in `drags` gets `(newValue, key)` straight from the row, before bind writes `data`.

**Delta mode:** with `opts.mode = "delta"`, each drag sits at 0 and reports how far it moved. Bind doesn't write those to `data` and doesn't call `onSave`, so apply them yourself. `opts.onChange(values, keys)` gets every drag's delta for the frame (0 for the ones that didn't move), or put `onChange(delta, key)` on each drag in `drags`. Right-click still sets `data[key]` back to `defaults[key]` and calls `onSave`, without calling `onChange`.

`mode = "delta"` on a single entry in `drags` does the same for just that drag. The others still write to `data` as usual.

**Returns:** `values` (table of numbers), `anyChanged` (boolean)

---

### c:DragIntRow(icon, keys, min, max, opts)

Integer version of `DragFloatRow`.

```lua
c:DragIntRow(nil, {"r", "g", "b"}, 0, 255)
```

**Parameters and opts:** Same as `DragFloatRow`, with integers.

**Returns:** `values` (table of integers), `anyChanged` (boolean)

---

### c:Combo(icon, key, items, opts)

A dropdown bound to `data[key]`, which holds the selected index. The index is 0-based, like ImGui's: the first item is 0.

```lua
local themes = {"Dark", "Light", "System"}
c:Combo(IconGlyphs.Palette, "theme", themes)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `icon` | string or nil | Icon glyph or IconGlyphs key. Nil uses the def's `icon`. |
| `key` | string | Data key (0-based index). |
| `items` | table or nil | Item labels. Nil uses the def's `items`. |
| `opts` | table or nil | Options (see below). |

**opts fields:** `tooltip`, `alwaysShowTooltip`, `cols`, `default`, `transform`, `onChange`

**Returns:** `newIndex` (integer), `changed` (boolean)

---

### c:StringCombo(icon, key, items, opts)

Like `Combo`, but `data[key]` holds the selected string. Saved values stay right when you reorder the list.

```lua
local modes = {"performance", "balanced", "quality"}
c:StringCombo(nil, "renderMode", modes)
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `icon` | string or nil | Icon glyph or IconGlyphs key. Nil uses the def's `icon`. |
| `key` | string | Data key (one of the item strings). |
| `items` | table or nil | Item labels. Nil uses the def's `items`. |
| `opts` | table or nil | Options (see below). |

**opts fields:** `tooltip`, `alwaysShowTooltip`, `cols`, `default`, `onChange`

**Returns:** `newValue` (string), `changed` (boolean)

---

### c:InputText(icon, key, opts)

A text field bound to `data[key]` (string).

```lua
c:InputText(IconGlyphs.Label, "playerName")
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `icon` | string or nil | Icon glyph or IconGlyphs key. Nil uses the def's `icon`. |
| `key` | string | Data key (string). |
| `opts` | table or nil | Options (see below). |

**opts fields:** `maxLength`, `tooltip`, `alwaysShowTooltip`, `cols`, `default`, `onChange`

**Returns:** `newText` (string), `changed` (boolean)

---

### c:InputFloat(icon, key, opts)

A number field with step buttons, bound to `data[key]`.

```lua
c:InputFloat(nil, "customScale", { step = 0.1, format = "%.2f" })
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `icon` | string or nil | Icon glyph or IconGlyphs key. Nil uses the def's `icon`. |
| `key` | string | Data key (number). |
| `opts` | table or nil | Options (see below). |

**opts fields:** `step`, `stepFast`, `format`, `tooltip`, `alwaysShowTooltip`, `cols`, `default`, `onChange`

**Returns:** `newValue` (number), `changed` (boolean)

---

### c:InputInt(icon, key, opts)

Integer version of `InputFloat`.

```lua
c:InputInt(nil, "maxRetries", { step = 1 })
```

**Parameters:** Same as `InputFloat`, with integers.

**opts fields:** `step`, `stepFast`, `tooltip`, `alwaysShowTooltip`, `cols`, `default`, `onChange`

**Returns:** `newValue` (integer), `changed` (boolean)

---

### c:ColorEdit4(icon, key, opts)

A colour picker bound to `data[key]`, a `{r, g, b, a}` table with values 0-1.

```lua
c:ColorEdit4(IconGlyphs.Palette, "accentColor")
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `icon` | string or nil | Icon glyph or IconGlyphs key. Nil uses the def's `icon`. |
| `key` | string | Data key (`{r, g, b, a}` table). |
| `opts` | table or nil | Options (see below). |

**opts fields:** `tooltip`, `alwaysShowTooltip`, `label`, `default`, `onChange`

The tooltip sits on the icon, so a picker with no icon shows none.

**Returns:** `newColor` (table), `changed` (boolean)

---

### c:SwatchGrid(key, colors, opts)

A grid of colour swatches. Clicking one sets `data[key]` to its `hex`. Right-clicking the grid sets it back to `defaults[key]`.

```lua
local palette = {
    { name = "Red",   hex = "FF0000" },
    { name = "Green", hex = "00FF00" },
    { name = "Blue",  hex = "0000FF" },
}
c:SwatchGrid("accentHex", palette, { config = { sortMode = "hue" } })
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | string | Data key (hex string). |
| `colors` | table | Colour entries, see [SwatchGrid](display#swatchgridid-colors-selectedhex-onselect-config). |
| `opts` | table or nil | Options (see below). |

**opts fields:** `config` (a Swatch_Config table), `onChange`

`onChange(entry, key)` gets the clicked colour entry. A right-click reset calls it too, with the entry that matches the default, or just `{ hex = default }` when none does.

**Returns:** nothing. Read `data[key]` for the selection.

The highlight is a plain string compare, so store hex strings the same way the entries write them. Right-click reset only happens when `data[key]` differs from the default. No search dimming, no def fields.

---

### c:ToggleButtonRow(defs, opts)

A row of toggle buttons, each bound to a boolean `data[def.key]`. Click flips it, right-click sets it back to the default.

```lua
c:ToggleButtonRow({
    { key = "showLabels", icon = IconGlyphs.Label, tooltip = "Show labels" },
    { key = "showIcons",  icon = IconGlyphs.Image, tooltip = "Show icons" },
    { key = "compact",    label = "Compact",       weight = 2 },
})
```

```lua
-- A label slot, then toggles
c:ToggleButtonRow({
    { type = "label", label = "View:", width = 60 },
    { key = "showLabels", icon = IconGlyphs.Label, tooltip = "Show labels" },
    { key = "showIcons",  icon = IconGlyphs.Image, tooltip = "Show icons" },
})
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `defs` | table | Button defs (these are their own tables, not the bind defs). |
| `opts` | table or nil | `gap` (space between buttons, default ItemSpacing.x), `id` (stores the row's minimum width for `controls.getButtonRowMinWidth(id)`). |

**Button def fields:**

| Field | Type | Description |
|-------|------|-------------|
| `key` | string | Data key (boolean). Required for toggles. |
| `icon` | string or nil | Icon glyph or IconGlyphs key for the face. |
| `label` | string or nil | Text, used when there's no icon. Falls back to the key. |
| `weight` | number or nil | Share of the leftover width (default 1). |
| `width` | number or nil | Fixed width in pixels. Icon slots ignore it. |
| `type` | string or nil | `"label"` for a text slot, `"icon"` for an icon slot. Leave it out for a toggle. |
| `style` | string or nil | Button style for `"label"` (default `"label"`) and `"icon"` (default `"inactive"`) slots. |
| `tooltip` | string or nil | Hover tooltip. |
| `alwaysShowTooltip` | boolean or nil | Shows the tooltip even when `showTooltips` turns tooltips off. |
| `onChange` | function or nil | `onChange(newValue)`, on click and on right-click reset. |

An icon with no label and no weight gets a fixed width that fits the icon. Everything else shares what's left by weight.

Label and icon slots don't click or toggle anything. They ignore `showTooltips`, only `alwaysShowTooltip` matters for them.

**Returns:** nothing. Read `data[def.key]` for each button. An empty `defs` draws nothing. No search dimming.

---

### Common opts Fields

Most bound controls take these, and the def can supply them too:

| Field | Type | Description |
|-------|------|-------------|
| `tooltip` | string | Hover tooltip. |
| `format` | string | Printf format for sliders and drags, e.g. `"%.1f"`. |
| `transform` | table | `{ read = fn, write = fn }` between stored and shown value. Handy for unit conversions. |
| `percent` | boolean | Sliders and drags show a percentage of the min-max range instead of the value. |
| `onChange` | function | `onChange(newValue, key)`, after `onSave`. The opts one wins over the def's. |

### Section Headers and Dimming

These don't touch settings. They give your panel structure and take part in search dimming.

#### c:SectionHeader(text, category, spacingBefore, spacingAfter, iconGlyph)

A separator and a label that dims when nothing in `category` matches the search.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `text` | string | Yes | Header text. |
| `category` | string | Yes | Category checked against defs. |
| `spacingBefore` | number or nil | No | Pixels of space above the separator. |
| `spacingAfter` | number or nil | No | Pixels of space below the label. |
| `iconGlyph` | table or nil | No | [HeaderIconGlyph](display#headericonglyphopts) opts, drawn on the right. |

With `search` and `defs` set and a non-empty search, it calls `search:categoryHasMatch(category, defs, searchTooltips)` and draws at `search.dimAlpha` when that's false. Otherwise it's full opacity. The drawing itself is [`controls.SectionHeader`](display#sectionheaderlabel-spacingbefore-spacingafter-iconglyph-tooltip-opts).

```lua
c:SectionHeader("Display Settings", "display")
c:SectionHeader("Advanced", "advanced", 12, 4)
c:SectionHeader("Effects", "effects", nil, nil, { icon = "Creation", color = {1, 1, 0, 1} })
```

#### c:Header(text, category, iconGlyph)

Plain text, no separator, dimmed the same way. Use it for sub-headings inside a section.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `text` | string | Yes | Header text. |
| `category` | string | Yes | Category checked against defs. |
| `iconGlyph` | table or nil | No | HeaderIconGlyph opts, drawn on the right. |

Without search or defs it's just text at full opacity.

```lua
c:SectionHeader("Appearance", "appearance")
c:Checkbox("Dark Mode", "darkMode")

c:Header("Color Overrides", "appearance.colors")
c:ColorEdit4(nil, "accentColor")
c:ColorEdit4(nil, "bgColor")
```

#### c:BeginDim(key) / c:EndDim(dimmed)

Search dimming for your own UI. Wrap anything that isn't a bound control but belongs to a setting.

##### c:BeginDim(key)

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `key` | string | Yes | Defs key. Its label, searchTerms (and tooltip, as usual) are matched against the search. |

**Returns:** `true` if it dimmed. `false` when there's no search, the search is empty, the key has no def, or the key matches.

##### c:EndDim(dimmed)

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `dimmed` | boolean | Yes | What `BeginDim` returned. |

Always pair them and pass the result through, so the style stack only pops what was pushed. It's safe to call without checking the search first.

```lua
local dimmed = c:BeginDim("exportPath")
if ImGui.Button("Browse...") then
    openFilePicker()
end
c:EndDim(dimmed)
```

Use it for your own ImGui widgets, other libraries' controls, or a label and button that should dim together. Bound controls, `SectionHeader` and `Header` already dim themselves.

### Source Reference

All bound methods live in `modules/controls/bind.lua`, on the `bindMethods` table. `bindDispatch` there lists which simple controls take min/max, items, transform and percent.


## Search Integration

Users type in a search bar and everything that doesn't match fades. It's all set up through the bind context, nothing per control.

### Enabling Search Dimming

Make a search state once and pass it with your defs:

```lua
local wu = GetMod("WindowUtils")
local controls = wu.Controls
local mySearch = wu.Search.new("my_settings_search")

local c = controls.bind(settings, defaults, saveSettings, {
    search = mySearch,
    defs = defs,
})
```

Each bound control then checks its key against the search. Misses draw at `search.dimAlpha` (0.25 unless you passed `dimAlpha` to `wu.Search.new`). An empty search draws everything normally.

The search state needs an input to drive it. `controls.SearchBar(mySearch)` (or `controls.SearchBarPlain`) draws one, calls `setQuery` for you and clears on right-click. If you roll your own input, call `mySearch:setQuery(text)` when the text changes.

### How SectionHeader Dimming Works

`c:SectionHeader(text, category)` calls `search:categoryHasMatch(category, defs, searchTooltips)`. If any def in that category, or one nested under it, matches the search, the header stays at full opacity. If not, it dims. Whole sections fade when there's nothing relevant in them.

```lua
c:SectionHeader("Display", "display")       -- dims if no "display" or "display.*" defs match
c:SectionHeader("Advanced", "display.adv")  -- dims if no "display.adv" defs match
```

### The Search Matching Algorithm

It's a multi-word substring match:

1. The search text is split on whitespace and lowercased.
2. Each control's text is its label (the def's, or the `Checkbox` label), then the def's `searchTerms`, then the def's `tooltip` when `searchTooltips` is on or the def has no label.
3. Every search word has to appear somewhere in that text, ignoring case. "grid size" needs both "grid" and "size".
4. Results are cached per key until the search text changes, so asking twice in a frame is free.

It's not fuzzy. "bri" matches "Brightness". "bright dark" matches nothing unless one control has both words.

A control with no def has nothing to search, so it never dims. A bound `Checkbox` is the exception, it still matches on its label.

The cache goes by key, so two controls sharing a key share a result.

See `modules/search.lua` (`SearchState:matches()` and `SearchState:categoryHasMatch()`).

### Category Hierarchy (Dot-Separated)

A header with a parent category checks everything nested under it:

```lua
local defs = {
    darkMode   = { label = "Dark Mode",     category = "appearance",        searchTerms = "dark mode theme" },
    accent     = { label = "Accent Color",  category = "appearance.colors", searchTerms = "accent color" },
    bgColor    = { label = "Background",    category = "appearance.colors", searchTerms = "background color" },
    fontSize   = { label = "Font Size",     category = "appearance.layout", searchTerms = "font size text" },
    spacing    = { label = "Spacing",       category = "appearance.layout", searchTerms = "spacing gap" },
}
```

- `c:SectionHeader("Appearance", "appearance")` checks all five.
- `c:SectionHeader("Colors", "appearance.colors")` checks `accent` and `bgColor`.
- `c:SectionHeader("Layout", "appearance.layout")` checks `fontSize` and `spacing`.

A def counts when its category equals the header's, or starts with the header's category plus a dot. So `"app"` doesn't pick up `"appearance"`.

### BeginDim/EndDim for Non-Bound Controls

For your own UI, wrap it in `c:BeginDim(key)` / `c:EndDim(dimmed)`. See [Section Headers and Dimming](#section-headers-and-dimming).

### searchTooltips Option

Tooltips aren't searched by default. Turn them on with `searchTooltips = true`:

```lua
local c = controls.bind(settings, defaults, saveSettings, {
    search = mySearch,
    defs = defs,
    searchTooltips = true,
})
```

Good when your tooltips say things people would search for. The catch is that long tooltips match a lot, so the filter narrows less.

A def with no `label` always has its tooltip searched, whatever `searchTooltips` says, so icon-only controls can still be found.

### Source Reference

Search state lives in `modules/search.lua`. The per-control check is `applyDefAndSearch()` and `buildSearchTerms()` in `modules/controls/bind.lua`.


## Complete Example

A settings panel for a made-up CET mod: defs, JSON save, search, category headers and a few control types.

### Defs Table

```lua
-- ui/settingsDefs.lua
return {
    enabled       = { label = "Enable Overlay",     category = "overlay",  searchTerms = "enable overlay toggle on off" },
    opacity       = { label = "Overlay Opacity",    category = "overlay",  searchTerms = "opacity alpha transparency", min = 0.0, max = 1.0, format = "%.2f" },
    position      = { label = "Position",           category = "overlay",  searchTerms = "position anchor placement", items = {"Top Left", "Top Right", "Bottom Left", "Bottom Right"} },
    accentColor   = { label = "Accent Color",       category = "overlay",  searchTerms = "accent color tint", icon = "Palette" },

    autoHide      = { label = "Auto-Hide in Menu",  category = "behavior", searchTerms = "auto hide menu pause", tooltip = "Hides the overlay when the game menu is open" },
    fadeDelay     = { label = "Fade Delay",         category = "behavior", searchTerms = "fade delay seconds timeout", min = 0.0, max = 10.0, format = "%.1fs" },
    snapToEdge    = { label = "Snap to Edge",       category = "behavior", searchTerms = "snap edge magnetize" },
    snapDistance  = { label = "Snap Distance",      category = "behavior", searchTerms = "snap distance threshold pixels", min = 4, max = 64, icon = "Magnet" },

    notifications = { label = "Show Notifications", category = "alerts",   searchTerms = "notification alert toast popup" },
    soundEnabled  = { label = "Sound Effects",      category = "alerts",   searchTerms = "sound audio sfx beep", tooltip = "Play a sound when notifications appear" },
    volume        = { label = "Volume",             category = "alerts",   searchTerms = "volume loudness level", min = 0, max = 100, percent = true },
}
```

### Panel

```lua
-- ui/settingsPanel.lua
local defs = require("ui/settingsDefs")

local panel = {}
local controls, search

-- Call from onInit, GetMod("WindowUtils") isn't ready before that
function panel.init(wu)
    controls = wu.Controls
    search = wu.Search.new("mymod_settings")
end

function panel.draw(settings, defaults, saveSettings)
    controls.SearchBar(search)

    local c = controls.bind(settings, defaults, saveSettings, {
        idPrefix = "mymod_",
        search = search,
        defs = defs,
        searchTooltips = true,
    })

    c:SectionHeader("Overlay", "overlay")
    c:Checkbox("Enable Overlay", "enabled")
    c:SliderFloat(nil, "opacity")       -- min, max and format from defs
    c:Combo(nil, "position")            -- items from defs
    c:ColorEdit4(nil, "accentColor")    -- icon from defs

    c:SectionHeader("Behavior", "behavior", 12)
    c:Checkbox("Auto-Hide in Menu", "autoHide")
    c:SliderFloat(nil, "fadeDelay")
    c:Checkbox("Snap to Edge", "snapToEdge")
    c:SliderInt(nil, "snapDistance")

    c:SectionHeader("Alerts", "alerts", 12)
    c:Checkbox("Show Notifications", "notifications")
    c:Checkbox("Sound Effects", "soundEnabled")
    c:SliderInt(nil, "volume")          -- shown as a percentage

    controls.unbind(c)
end

return panel
```

### Init and Saving

```lua
-- init.lua
local panel = require("ui/settingsPanel")

local defaults = {
    enabled = true,
    opacity = 0.85,
    position = 0,              -- Combo index, 0 is "Top Left"
    accentColor = {0.2, 0.6, 1.0, 1.0},
    autoHide = true,
    fadeDelay = 3.0,
    snapToEdge = true,
    snapDistance = 12,
    notifications = true,
    soundEnabled = true,
    volume = 75,
}

local settings = {}
local ready, overlayOpen = false, false

local function loadSettings()
    local loaded = {}
    local file = io.open("settings.json", "r")
    if file then
        local ok, data = pcall(json.decode, file:read("*a"))
        file:close()
        if ok and type(data) == "table" then loaded = data end
    end
    -- Not `loaded[k] or v`, that would turn a saved false back into the default
    for k, v in pairs(defaults) do
        if loaded[k] ~= nil then settings[k] = loaded[k] else settings[k] = v end
    end
end

local function saveSettings()
    local file = io.open("settings.json", "w")
    if file then
        file:write(json.encode(settings))
        file:close()
    end
end

registerForEvent("onInit", function()
    loadSettings()
    local wu = GetMod("WindowUtils")
    if wu then
        panel.init(wu)
        ready = true
    end
end)

registerForEvent("onOverlayOpen", function() overlayOpen = true end)
registerForEvent("onOverlayClose", function() overlayOpen = false end)

registerForEvent("onDraw", function()
    if not (ready and overlayOpen) then return end
    if ImGui.Begin("My Mod Settings") then
        panel.draw(settings, defaults, saveSettings)
    end
    ImGui.End()
end)
```

### What Ties It Together

1. **Defs hold the metadata.** Label, category, search terms, min/max, icon and format live in one place. A new setting is one defs entry and one draw call.
2. **Search costs nothing per control.** `search` and `defs` in `bindOpts` is all it takes.
3. **onSave runs on every change.** No `changed` checks, no batching.
4. **Right-click reset works on every control** from the one `defaults` table.
5. **idPrefix keeps IDs apart** when another panel in the same window draws the same keys. Data lookups still use the plain key.
6. **unbind pools the context**, so the next frame's `controls.bind()` doesn't make a new table.


## Migrating from Raw Controls

Moving a raw `controls.*` panel to bind is mostly deleting code, and every control picks up search dimming on the way.

### Before (Raw Controls)

Read, check, write and save by hand for every control. Headers never dim:

```lua
controls.SectionHeader("Display", 12, 4)

local val, changed = controls.Checkbox("VSync", settings.vsync)
if changed then
    settings.vsync = val
    saveSettings()
end

val, changed = controls.Checkbox("Show FPS", settings.showFps)
if changed then
    settings.showFps = val
    saveSettings()
end

controls.SectionHeader("Behavior", 12, 4)

val, changed = controls.Checkbox("Auto Save", settings.autoSave)
if changed then
    settings.autoSave = val
    saveSettings()
end
```

### After (Bind System)

Write the defs once, then one call per control:

```lua
local defs = {
    vsync    = { label = "VSync",     category = "display",  searchTerms = "vsync vertical sync" },
    showFps  = { label = "Show FPS",  category = "display",  searchTerms = "fps framerate counter" },
    autoSave = { label = "Auto Save", category = "behavior", searchTerms = "auto save persist" },
}

local c = controls.bind(settings, defaults, saveSettings, {
    search = mySearch,
    defs = defs,
})

c:SectionHeader("Display", "display", 12, 4)
c:Checkbox("VSync", "vsync")
c:Checkbox("Show FPS", "showFps")

c:SectionHeader("Behavior", "behavior", 12, 4)
c:Checkbox("Auto Save", "autoSave")

controls.unbind(c)
```

### What You Gain

- **Search dimming on controls** whose label or searchTerms don't match.
- **Search dimming on section headers.** `c:SectionHeader` fades when nothing in its category matches. Raw `controls.SectionHeader` can't.
- **Right-click reset** on every control.
- **No `if changed then ... end` blocks.**

### Raw controls.SectionHeader Still Works

`controls.SectionHeader(label, spacingBefore, spacingAfter, iconGlyph, tooltip, opts)` draws a separator and label at full opacity whatever the search says. Use it for headers that shouldn't take part in search, like a panel title. It also takes a hover `tooltip` and `opts.separatorAfter`, which the bound version doesn't pass through. See [display](display#sectionheaderlabel-spacingbefore-spacingafter-iconglyph-tooltip-opts).

If you want the header to dim with its category, use `c:SectionHeader(text, category, ...)`.
