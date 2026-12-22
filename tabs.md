# Tabs

Tab bars with badges, disabled tabs and selection from code. For a narrow panel, `vertical` draws the same tabs as a column of icons down the left.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local tabs = wu.Tabs

tabs.bar("myTabs", {
    { label = "General", content = function()
        ImGui.Text("General settings here")
    end },
    { label = "Advanced", content = function()
        ImGui.Text("Advanced settings here")
    end },
})
```

## API Reference

### `bar(id, tabDefs, opts?)`

Draws an ImGui tab bar and the selected tab's content.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique tab bar ID |
| tabDefs | table | - | Array of tab definitions, see below |
| opts.flags | number | 0 | ImGuiTabBarFlags |
| opts.onSelect | function\|nil | nil | `function(newIndex)`, called when this bar's tab changes |

**Returns:** `selected, changed`. `selected` is the 1-based index of the open tab, `changed` is true on any frame it differs from last frame.

With nil or empty `tabDefs`, `bar` draws nothing and returns `0, false`. `getSelected(id)` still says 1 in that case, since it defaults to the first tab.

`changed` isn't only clicks. It's also true on the frame a `select()` lands, and when the open tab moves for some other reason, like a tab being removed.

#### Tab Definition

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| label | string | - | Tab text |
| icon | string\|nil | nil | Glyph or IconGlyphs name, used by `vertical`. `bar` ignores it |
| content | function\|nil | nil | Draws the tab's content |
| badge | boolean\|number\|nil | nil | Badge, see below |
| badgeColor | table\|nil | nil | `{r, g, b, a}` for the dot badge. Green without it |
| badgeStyle | table\|nil | nil | Look of this tab's number badge |
| disabled | boolean | false | Greyed out, can't be picked, and `content` isn't called |
| tooltip | string\|nil | nil | Tooltip on hover |
| noScroll | boolean | false | Put the content in a child that fills the space and never scrolls |

A disabled tab draws no content at all, even if it's the selected one (say it got disabled while open), so nothing in it stays clickable.

Tabs are identified by position, not label, so a label can change without ImGui losing the open tab.

#### Badges

- `badge = true`: a small dot, green unless the tab sets `badgeColor`.
- `badge = 3`: a red circle with "3" in it.
- `badge = nil`, `false`, `0` or a negative number: no badge, so you can pass a raw counter.
- A disabled tab never shows its badge.

#### Per-Tab Badge Style

`badgeStyle` replaces the global badge settings for one tab's number badge. The dot ignores it and uses `badgeColor`.

```lua
{
    label = "Alerts",
    badge = 5,
    badgeStyle = {
        color = { 1.0, 0.5, 0.0, 0.9 },  -- orange, 90% opacity
        fontScale = 0.8,
        offset = 1,
    },
    content = drawAlerts,
}
```

Only `color` falls back to the global setting. A `badgeStyle` without `fontScale` draws at 1.0, and without `offset` at 0, not the global 0.8 and -5. Set all three if you only want to change one.

### `vertical(id, tabDefs, opts?)`

The same tabs as a column of square icon buttons down the left, with the selected tab's content beside them. For a panel that's too narrow for a row of text tabs.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Tab id. Use the panel's `bar` id so the two share their selection |
| tabDefs | table | - | The same definitions `bar` takes. Each button shows the tab's `icon` (or its `label` if it has none), and its `tooltip` or label on hover |
| opts.size | number | frame height + 6 px (scaled) | Side of each button |
| opts.onSelect | function\|nil | nil | `function(newIndex)`, as for `bar` |

**Returns:** `selected, changed`, as for `bar`.

How it differs from `bar`:

- A badge is always a dot in the button's top-right corner, numbers included, coloured by `badgeColor`. Whatever hides a badge in `bar` hides it here too: nil, `false`, `0` and negative numbers.
- The content sits in a group right of the column, with a thin rule between. `noScroll` does nothing here. Wrap the content in your own child or `Panel` if it needs to scroll.
- A click selects straight away, and so does a pending `select()`. ImGui's tab bar takes a frame, this doesn't.

**Switching between the two.** `bar` and `vertical` keep their selection in the same place, keyed by `id`. A panel can draw `bar` while it's wide and `vertical` while it's narrow, and the user's tab stays put. When a tab's picked in `vertical` and the panel goes back to `bar`, ImGui's tab bar still has its old tab open for one frame. `bar` holds the shared selection through that frame and skips the old tab's content, so nothing flickers and `onSelect` doesn't fire twice.

```lua
local DETAILS_TABS = {
    { label = "Position", icon = "AxisArrow", content = drawPosition },
    { label = "Timing", icon = "ClockOutline", content = drawTiming },
    { label = "Focus", icon = "ImageFilterCenterFocus", badge = focusSetHere,
      badgeColor = { 0.62, 0.82, 1.0, 1.0 }, tooltip = "Focus, set here", content = drawFocus },
}

if panelWidth < 360 then
    tabs.vertical("mymod_details", DETAILS_TABS)
else
    tabs.bar("mymod_details", DETAILS_TABS)
end
```

### `select(id, index)`

Select a tab from code, by 1-based index. `bar` picks it up the next frame it draws, `vertical` right away. Works before the bar has ever drawn.

An index with no tab behind it (0, or past the end) changes nothing, in either view. It does stay pending though, so if the list later grows a tab at that index, it gets picked. Call `select` again with a real index to replace it.

### `getSelected(id)`

**Returns:** the selected tab's 1-based index. It's 1 if the bar has never drawn or been `select`ed, or was destroyed. It never returns 0 or nil, so it can't tell you a bar has no tabs. `bar`'s own return value can.

### `setOnSelect(fn)`

One callback for every tab bar, called as `fn(barId, newIndex)` whenever any bar's tab changes, `select()` included.

There's only one, shared by every mod, so a second call replaces the first, someone else's included. Tutorials don't use it, so they keep working either way. Use `opts.onSelect` on your own bars instead. Pass nil to clear it.

### `configure(opts)`

Sets the global look of number badges, for tabs without their own `badgeStyle`.

| Parameter | Type | Description |
|-----------|------|-------------|
| opts.badgeConfig | table\|nil | Badge settings, below |

#### badgeConfig Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| color | table | `styles.colors.red` | Circle fill `{r, g, b, a}`. The number turns black or white to suit how bright it is |
| fontScale | number | 0.8 | Size of the number, as a multiple of the tab's font size |
| offset | number | -5 | Pixels from the tab's top-right corner. Higher moves it in, negative pushes it out over the corner |

```lua
tabs.configure({
    badgeConfig = {
        fontScale = 0.7,
        color = { 0.2, 0.6, 1.0, 0.85 },   -- blue, 85% opacity
        offset = 2,
    }
})
```

These are global, shared by every mod that uses WindowUtils tabs. Prefer `badgeStyle` on your own tabs.

### `getBadgeConfig()`

**Returns:** the badge config table.

It's the module's live table, not a copy. A new `color` written straight into it won't show, because the packed colours only rebuild through `configure()`. Read it, don't change it.

### `destroy(id)`

Drops the state for a tab id, for bars you made on the fly. A pending `select()` goes with it and `getSelected(id)` goes back to 1.

## Examples

### Tabs with Badges and Disabled State

```lua
tabs.bar("settings", {
    { label = "General", content = drawGeneral },
    { label = "Notifications", badge = unreadCount, content = drawNotifications },
    { label = "Debug", disabled = not debugMode, tooltip = "Enable debug mode first",
      content = drawDebug },
    { label = "Status", badge = isConnected, content = drawStatus },
})
```

### Clearing Badges on Tab Select

```lua
local selected, changed = tabs.bar("settings", {
    { label = "General", content = drawGeneral },
    { label = "Inbox", badge = unreadCount, content = drawInbox },
})
if changed and selected == 2 then
    unreadCount = 0
end
```

### Badge Customization

```lua
-- Global badge look
tabs.configure({
    badgeConfig = {
        color = { 1.0, 0.4, 0.0, 0.9 },  -- orange, 90% opacity
        fontScale = 0.7,
    }
})

-- This tab gets a blue badge, the other uses the global orange
tabs.bar("main", {
    { label = "Chat", badge = msgCount, badgeStyle = {
        color = { 0.2, 0.5, 1.0, 1.0 }, fontScale = 0.7, offset = -5,
    }, content = drawChat },
    { label = "Alerts", badge = alertCount, content = drawAlerts },
})
```

### Clearing Notifications on Tab Select

```lua
tabs.bar("main_tabs", mainTabs, {
    onSelect = function(newIndex)
        if newIndex == 2 then wu.Notify.clearCategory("inbox") end
    end,
})
```

### Programmatic Tab Selection

```lua
-- Jump to tab 2
if shouldShowAdvanced then
    tabs.select("settings", 2)
end

-- Which tab is open
local current = tabs.getSelected("settings")
```

### Using Tab Bar Flags

```lua
tabs.bar("fitted", tabDefs, {
    flags = ImGuiTabBarFlags.FittingPolicyResizeDown
})
```
