# Icon Browser

A searchable icon picker: a grid of every `IconGlyphs` icon with a search box, a category dropdown and an optional preview panel.

The module is exposed as `wu.IconBrowser`.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local iconbrowser = wu.IconBrowser

-- In onDraw
selected = iconbrowser.draw("my_picker", selected, function(name, glyph)
    print("Selected:", name, glyph)
end)
```

## How It Works

1. The first `draw()` or category query indexes every `IconGlyphs` key and gives it a category by the words its name starts with. Until something asks, it costs nothing. If `IconGlyphs` isn't there yet, the next call tries again.
2. The longest match wins, so "AccountCash" is under Account, and only whole words count, so "Card" doesn't match "Car".
3. Anything that doesn't match goes in "Other".
4. Only the grid rows in view are drawn, so the full icon set scrolls fine.
5. Each browser keeps its own search, category and selection by `id`, so you can have several.

## draw(id, selected, onSelect, opts?)

Draws a browser inline.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique browser ID |
| selected | string\|nil | nil | Selected icon name |
| onSelect | function\|nil | nil | `onSelect(name, glyph)`, called when an icon is clicked |
| opts | table\|nil | nil | Options, see below |

**Returns:** `name, glyph, changed`. The selected icon's name and glyph, and whether the user picked one this frame.

If the icon index isn't built yet (no `IconGlyphs`), `draw` draws nothing and returns `selected, nil, false`.

A non-nil `selected` overwrites the browser's own selection every frame. Pass `nil` to let the browser keep track of it.

Use the return values:

```lua
local selected, glyph, changed = iconbrowser.draw("my_picker", selected)
if changed then
    myEntry.icon = selected
    myEntry.glyph = glyph
    save()
end
```

Or the callback:

```lua
iconbrowser.draw("my_picker", selected, function(name, glyph)
    myEntry.icon = name
    myEntry.glyph = glyph
    save()
end)
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| cellSize | number | 28 | Icon cell size in 1080p pixels, at least 12. Scales with the UI |
| showSearch | boolean | true | Show the search box |
| showCategory | boolean | true | Show the category dropdown |
| showPreview | boolean | false | Show the preview panel under the grid |
| layout | string | `"fill"` | `"fixed"` for a resizable panel, anything else fills the space left |
| gridHeight | number | 300 | Starting grid height with `layout = "fixed"` |
| comboHeight | number | 10 | How many categories the dropdown shows before it scrolls |
| defaultCategory | string\|nil | nil | Category to start on |
| elementIds | table\|nil | nil | Bounds ids for tutorials and hints, see below |

When the filter matches nothing, the grid says "No icons match".

`defaultCategory` applies on the first draw, and again after `reset()`. It still filters with `showCategory = false`, so you can lock a browser to one category. A name that isn't a category is ignored when the dropdown is shown.

### elementIds

Each key reports the bounds of one part of the browser, so a [tutorial](tutorial) step or a [hint](hint) can point at it. All optional.

| Key | Part |
|-----|------|
| search | The search box |
| combo | The category dropdown |
| grid | The icon grid |
| preview | The preview panel, when `showPreview` is on |
| previewButton | The big icon in the preview panel |

```lua
iconbrowser.draw("picker", selected, onSelect, {
    showPreview = true,
    elementIds = {
        search = "icon_search",
        combo = "icon_category",
        grid = "icon_grid",
        preview = "icon_preview",
        previewButton = "icon_preview_btn",
    },
})
```

### Layout Modes

**fill** (default): the grid takes all the height left, keeping room for the preview panel if it's on.

**fixed**: the grid goes in a panel the user can resize, starting at `gridHeight`. Handy inside a bigger layout.

```lua
iconbrowser.draw("embedded", selected, onSelect, {
    layout = "fixed",
    gridHeight = 200,
})
```

### Preview Panel

With `showPreview = true`, a panel under the grid shows the selected icon big, with its name, its code (`IconGlyphs.<Name>`) and its category. Left or middle-click the big icon or the code line to copy `IconGlyphs.<Name>`, and a toast says it's copied. With nothing selected it says "No icon selected".

### Search and Filtering

The search box matches icon names and categories, ignoring case. Every word has to be in one or the other, in any order, so "arrow left" finds "ArrowLeft" and "ArrowTopLeft". A new search or category starts the grid at the top. The dropdown narrows to one category, with "All" first. Both work together.

Hover an icon to see its name and category.

```lua
-- Search only, no dropdown
iconbrowser.draw("simple", selected, onSelect, {
    showCategory = false,
})
```

## Category Queries

### getCategories()

**Returns:** the category names that have at least one icon, sorted.

> **This is the module's own table, not a copy.** The dropdown uses the same array. Don't sort, add to or clear it, or every icon browser's category filter breaks. Copy it if you need to change it.

It's empty until the index is built, so a call before `IconGlyphs` exists gets an empty array.

### getCategory(name)

| Parameter | Type | Description |
|-----------|------|-------------|
| name | string | IconGlyphs key |

**Returns:** the icon's category, or "Other" if it doesn't know the name.

```lua
local cat = iconbrowser.getCategory("AccountCircle")  -- "Account / User"
```

## Instance Management

### reset(id?)

Clears a browser's search, category and selection. With no id, resets every browser. Unknown ids are ignored. Handy for a picker in a modal that opens and closes.

`defaultCategory` gets applied again on the next `draw()`.

```lua
iconbrowser.reset("cat_picker")  -- one browser
iconbrowser.reset()              -- all of them
```

### destroy(id)

Drops everything stored for a browser, its search state included. For browsers you made on the fly.

## Categories

58 categories by the start of the name, plus Other for the rest:

Account / User, Agriculture, Alert / Error, Alpha / Numeric, Animal, Arrange, Arrow, Audio, Automotive, Banking, Battery, Brand / Logo, Cellphone / Phone, Cloud, Clothing, Color, Currency, Database, Date / Time, Developer / Languages, Device / Tech, Drawing / Art, Edit / Modify, Emoji, Files / Folders, Food / Drink, Form, Gaming / RPG, Geographic Information System, Hardware / Tools, Health / Beauty, Holiday, Home Automation, Lock, Math, Medical / Hospital, Music, Nature, Navigation, Notification, People / Family, Photography, Places, Printer, Religion, Science, Settings, Shape, Shopping, Social Media, Sport, Text / Content / Format, Tooltip, Transportation, Vector, Video / Movie, View, Weather.
