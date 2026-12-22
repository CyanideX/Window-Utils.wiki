# Search

A search state that fades out controls that don't match what the user typed. Pair it with a bind context and the dimming happens on its own.

The module is exposed as `wu.Search`.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local search = wu.Search
local controls = wu.Controls

-- 1. Make a search state once, in onInit
local searchState = search.new("my_settings")

-- 2. Describe your settings
local defs = {
    volume    = { label = "Volume", category = "audio", searchTerms = "sound level" },
    subtitles = { label = "Show Subtitles", category = "audio", searchTerms = "text captions" },
    fov       = { label = "Field of View", category = "video", searchTerms = "camera angle",
                  icon = "Eye", min = 60, max = 120, format = "%.0f" },
}

-- 3. In onDraw: bind with search turned on, then draw
local c = controls.bind(data, defaults, onSave, {
    search = searchState,
    defs = defs,
})
controls.SearchBar(searchState, { cols = 12 })
c:Checkbox("Show Subtitles", "subtitles")
c:SliderFloat(nil, "fov")  -- icon, min, max and format come from defs
```

Type in the search bar and the controls that don't match fade out. You don't wrap anything yourself.

## How It Works

1. The search state holds the query, split into lowercase words.
2. Each bound control builds its search text from its label and def, and asks the state whether it matches.
3. A control that doesn't match is drawn at the state's `dimAlpha`.
4. Headers ask whether anything in their category matches.

A match needs every word of the query somewhere in the text, as a case-insensitive substring. "sub cap" matches "Show Subtitles text captions".

The label counts automatically: the text you pass to `c:Checkbox`, or `label` from the def for everything else. Use `searchTerms` only for extra words that aren't in the label. A control with no def and no label has nothing to match against, so it never dims.

## Setting Definitions

Each key in `defs` is the same key as in your data table:

```lua
local defs = {
    myKey = {
        label = "Display Label",         -- searched automatically
        category = "section.subsection", -- for header and sidebar dimming
        searchTerms = "extra keywords",  -- more words to match
        tooltip = "Hover text",
        icon = "IconName",               -- IconGlyphs key
        min = 0, max = 100,              -- slider and drag range
        format = "%.1f",
        percent = true,                  -- show as a percentage of the range
        items = {"A", "B", "C"},         -- combo items
        alwaysShowTooltip = true,        -- show the tooltip even when tooltips are turned off
        onChange = function(value, key) end,
        transform = {                    -- convert between stored and shown value
            read = function(v) return v end,
            write = function(v) return v end,
        },
    },
}
```

Every field is optional. Values you pass to the control yourself win over the def.

## Search Bar

The search bars live in the controls module: `controls.SearchBar()` and `controls.SearchBarPlain()`. Both drive a search state, and both return the current query. Right-click the input to clear it.

```lua
controls.SearchBar(searchState, { cols = 12 })
```

`SearchBar` has a magnifier button on the left that turns into a clear button while there's a query.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| cols | number | 12 | Width in grid columns (1-12) |
| width | number | nil | Width in pixels, icon included. Overrides `cols` |
| placeholder | string | `""` | Hint text in the empty input |
| searchIcon | string | `"Magnify"` | IconGlyphs name for the idle icon |
| clearIcon | string | `"MagnifyClose"` | IconGlyphs name for the clear icon |
| searchTooltip | string | `"Search settings"` | Icon tooltip while empty |
| clearTooltip | string | `"Clear search"` | Icon tooltip while there's a query |
| elementId | string | nil | Reports the bar's bounds for [tutorial](tutorial) steps and [hints](hint) |

The input takes up to 256 characters.

## Plain Search Bar

No magnifier, just placeholder text in the input.

```lua
controls.SearchBarPlain(searchState, {
    cols = 12,
    placeholder = "Search vehicles...",
})
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| cols | number | 12 | Width in grid columns (1-12) |
| width | number | nil | Width in pixels. Overrides `cols` |
| placeholder | string | `"Search..."` | Hint text in the empty input |
| maxLength | number | 256 | Longest query |
| clearIcon | boolean\|string | false | Show a clear button left of the input while there's a query. `true` uses the Close icon, a string picks another IconGlyphs name |
| clearTooltip | string | `"Clear search"` | Tooltip on the clear button |

```lua
controls.SearchBarPlain(searchState, {
    placeholder = "Filter items...",
    clearIcon = true,
})
```

See [inputs](inputs) for the rest of the input controls.

## Bind Context Options

```lua
local c = controls.bind(data, defaults, onSave, {
    search = searchState,   -- from search.new()
    defs = defs,
    searchTooltips = false, -- also search tooltip text (default false)
})
```

With `search` and `defs` set, every bound control (`c:Checkbox`, `c:SliderFloat` and the rest) dims itself.

Tooltips are left out of the search by default, except on controls with no label (icon-only sliders, combos), where the tooltip is all there is. `searchTooltips = true` adds them everywhere.

For a control you draw yourself, wrap it with `c:BeginDim(key)` and `c:EndDim(dimmed)`. It uses the def for that key:

```lua
local dimmed = c:BeginDim("volume")
ImGui.Button("Test sound")
c:EndDim(dimmed)
```

## Search-Aware Headers

The bind context has headers that dim when nothing in their category matches:

```lua
-- Plain text header
c:Header("Audio Settings", "audio")

-- Separator plus label, with 10 px before and 4 px after
c:SectionHeader("Video", "video", 10, 4)
```

Both take an optional last argument, a `HeaderIconGlyph` options table, for a clickable icon at the right end of the line.

## Categories

Categories can nest with dots. A header for a parent covers everything under it:

```lua
local defs = {
    masterVol = { label = "Master Volume", category = "audio.master" },
    musicVol  = { label = "Music Volume",  category = "audio.music" },
    sfxVol    = { label = "SFX Volume",    category = "audio.sfx" },
}

-- Matches if anything in audio, audio.master, audio.music or audio.sfx matches
c:Header("Audio", "audio")

-- Only audio.music
c:SectionHeader("Music", "audio.music", 10, 0)
```

For a sidebar or anything else outside the bind context, ask the state directly:

```lua
local dimmed = not searchState:isEmpty()
    and not searchState:categoryHasMatch("audio", defs)
if dimmed then ImGui.PushStyleVar(ImGuiStyleVar.Alpha, searchState.dimAlpha) end
-- draw the sidebar button
if dimmed then ImGui.PopStyleVar() end
```

## Separate Definitions File

For a bigger mod, keep the defs in their own module:

```lua
-- modules/mydefs.lua
local mydefs = {}

function mydefs.init()
    return {
        volume    = { label = "Volume", category = "audio", searchTerms = "sound level",
                      icon = "VolumeHigh", min = 0, max = 100, format = "%.0f%%",
                      tooltip = "Master volume level" },
        subtitles = { label = "Show Subtitles", category = "audio",
                      searchTerms = "text captions",
                      tooltip = "Display subtitle text" },
    }
end

return mydefs
```

```lua
-- init.lua
local mydefs = require("modules/mydefs")
local myDefs

registerForEvent("onInit", function()
    myDefs = mydefs.init()
end)
```

## API Reference

The module itself only makes and stores search states. The bars are in controls (see above).

### `search.new(id, opts?)`

Make a search state and register it under `id`. Calling it again with the same id registers a fresh state in its place.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique id. The search bars also use it in their widget ID |
| opts.dimAlpha | number | 0.25 | Alpha for things that don't match |

`dimAlpha` is the only option. It's a plain field on the state, so you can change it whenever you like. `query` and `words` are plain fields too, but set the query with `setQuery` so the caches reset.

**Returns:** the new search state.

### `search.get(id)`

The state registered under `id`, or nil.

### `search.destroy(id)`

Drop a state from the registry, for search states you made on the fly. A reference you already hold keeps working, `search.get` just won't find it.

### Search State Methods

`setQuery`, `clear`, `getQuery`, `isEmpty`, `matches`, `matchesText`, `categoryHasMatch`, `beginDim`, `endDim`.

### `state:matches(key, terms)`

True if every query word is in `terms` (a space-separated string), ignoring case. Also true when the query is empty or `terms` is nil or `""`.

The last result for each `key` is cached until the query or its `terms` change. Use one key per searchable thing, or two of them sharing a key redo the match every time.

### `state:matchesText(text)`

True if every query word is in `text`, ignoring case, or the query is empty. Same rule as `matches`, but there's no key and nothing is cached. Good for filtering a long list: run it when the query changes and keep the result, rather than every frame.

```lua
if searchState:getQuery() ~= lastQuery then
    lastQuery = searchState:getQuery()
    shown = {}
    for _, item in ipairs(items) do
        if searchState:matchesText(item.name) then shown[#shown + 1] = item end
    end
end
```

### `state:categoryHasMatch(category, defs, includeTooltips?)`

True if any def in `category`, or under it (`category.something`), matches. Also true when the query is empty or `defs` is nil.

Each def is searched as its `label` plus `searchTerms`, plus `tooltip` when `includeTooltips` is true or the def has no label. Cached per category until the query changes, separately with and without tooltips.

### `state:isEmpty()`

True when the query has no words. A query of only spaces counts as empty.

### `state:getQuery()`

The query string as typed.

### `state:setQuery(text)`

Set the query. Does nothing if it's the same text, otherwise the caches reset.

### `state:clear()`

Empty the query and reset the caches.

### `state:beginDim(key, terms, hide?)` / `state:endDim()`

For drawing your own filtered items without a bind context. `beginDim` returns whether to draw the item.

- `hide` false or omitted: a non-match is pushed to `dimAlpha` and still drawn. Always returns true.
- `hide = true`: a non-match returns false so you can skip it. Nothing is pushed.

Always call `endDim()` afterwards. It only pops if `beginDim` pushed. Wiring `hide` to a setting lets players pick dim or hide:

```lua
-- Dim
searchState:beginDim(key, terms)
controls.Button(label, style, w, 0)
searchState:endDim()

-- Dim or hide, from a setting
if searchState:beginDim(key, terms, settings.hideFiltered) then
    controls.Button(label, style, w, 0)
end
searchState:endDim()
```

One state tracks one push at a time, so don't nest `beginDim` calls on the same state.
