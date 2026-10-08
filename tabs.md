# Tabs

Styled tab bars with badge indicators, disabled tabs, programmatic selection, and badge visual customization. For a narrow panel, `vertical` draws the same tabs as a column of icons down the left.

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

Render a tab bar with content callbacks.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique tab bar ID |
| tabDefs | table | - | Array of tab definitions (see below) |
| opts.flags | number | 0 | ImGuiTabBarFlags |
| opts.onSelect | function\|nil | nil | `function(newIndex)` called when this bar's active tab changes. The bar's own version of `setOnSelect` |

**Returns:** two values, `selected` (`number`, 1-based active tab index) and `changed` (`boolean`, true on any frame where the active index differs from the previous frame).

When `tabDefs` is nil or empty, `bar` renders nothing and returns `0, false`. Note that `getSelected(id)` returns `1` in that same situation, because it defaults to the first tab rather than reporting "no tabs". Only `bar` uses 0.

`changed` is not strictly "the user clicked": it is also true on the frame a `select()` request lands, and on any frame where the active index moves for some other reason (a tab being removed, for instance).

#### Tab Definition

Each entry in `tabDefs` is a table:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| label | string | - | Tab label text |
| icon | string\|nil | nil | Glyph or IconGlyphs name, shown by `vertical`. `bar` ignores it |
| content | function\|nil | nil | Callback to render tab content |
| badge | boolean\|number\|nil | nil | Badge indicator (see below) |
| badgeColor | table\|nil | nil | `{r, g, b, a}` for the `badge = true` dot. Without it the dot is green |
| badgeStyle | table\|nil | nil | Per-tab badge visual overrides |
| disabled | boolean | false | Grey out, prevent selection, and skip the `content` callback |
| tooltip | string\|nil | nil | Tooltip on tab hover |
| noScroll | boolean | false | Wrap content in a no-scroll child that fills available space |

A disabled tab renders no content at all, even when it is the selected tab (for example if it became disabled while active). Its `content` callback is skipped entirely, so nothing from it stays interactive.

#### Badges

- `badge = true` - small dot indicator, green unless the tab sets `badgeColor`
- `badge = 3` - red circle with number "3" (notification count)
- `badge = nil` - no badge
- `badge = 0`, `badge = false`, or any negative number - no badge, so you can pass a raw counter without guarding it
- `disabled = true` suppresses the badge as well as the interaction

#### Per-Tab Badge Style

Override global badge appearance for a specific tab. `badgeStyle` only affects numeric badges; the `badge = true` dot ignores it and takes `badgeColor` instead.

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

### `vertical(id, tabDefs, opts?)`

The same tabs as a column of square icon buttons down the left, with the selected tab's content beside them. Made for a panel that gets too narrow for a row of text tabs.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Tab id. Use the same id as the panel's `bar` so the two share their selection |
| tabDefs | table | - | The same definitions `bar` takes. Each tab shows its `icon` (or its `label` if it has none) and its `tooltip`, or its label, on hover |
| opts.size | number | frame height + 6 px | Side of each square button |
| opts.onSelect | function\|nil | nil | `function(newIndex)`, as for `bar` |

**Returns:** `selected, changed`, as for `bar`.

How it differs from `bar`:

- Any badge shows as a dot in the button's top-right corner, numbers included, coloured by `badgeColor`.
- The selected tab's content is drawn in a group to the right of the column, with a thin rule between them. `noScroll` doesn't apply; wrap the content in your own child or `Panel` if it needs to scroll.
- A click selects at once, and so does a pending `select()`: there's no frame of delay as there is with ImGui's tab bar.

**Switching between the two.** `bar` and `vertical` keep their selection in the same place, keyed by `id`. A panel can draw `bar` while it's wide and `vertical` while it's narrow, and the user's tab stays put either way. When a tab is picked in `vertical` and the panel then switches back to `bar`, ImGui's own tab bar still has its old tab open for one frame; `bar` holds the shared selection through that frame and skips the stale tab's content, so nothing flickers and `onSelect` doesn't fire twice.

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

Programmatically select a tab by 1-based index. Takes effect on the next frame the bar renders, or at once in `vertical`. Works before the bar has ever rendered (state is created on demand). The index is not validated: an out-of-range value is consumed and nothing changes.

### `getSelected(id)`

Get the currently selected tab index.

**Returns:** `number` - 1-based index, or 1 if the id has never rendered, has never been `select`ed, or was destroyed. It never returns 0 or nil, so it cannot tell you "no tabs"; `bar` returns 0 for that case.

### `setOnSelect(fn)`

Register a callback invoked when any tab bar's active index changes, including changes caused by `select()`. The callback receives `(barId, newIndex)`.

There is one global callback, not one per bar, so a second call replaces the first, including another mod's. Prefer `opts.onSelect` on `bar()` for your own bars. Pass nil to clear.

| Parameter | Type | Description |
|-----------|------|-------------|
| fn | function\|nil | Callback `(barId, newIndex)`, or nil to clear |

### `configure(opts)`

Configure badge visual defaults. Affects all badges that don't have per-tab `badgeStyle` overrides.

| Parameter | Type | Description |
|-----------|------|-------------|
| opts.badgeConfig | table\|nil | Badge visual configuration |

#### badgeConfig Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| color | table | red | RGBA table for circle fill (alpha controls opacity, e.g. `{1, 0, 0, 0.8}`). Text color auto-switches between white and black based on luminance. |
| fontScale | number | 0.8 | Font size multiplier (base 36px, keep at or below 1.0 to avoid blur) |
| offset | number | -5 | Badge offset from tab corner in pixels (negative = closer to corner) |

```lua
tabs.configure({
    badgeConfig = {
        fontScale = 0.7,
        color = { 0.2, 0.6, 1.0, 0.85 },   -- blue with 85% opacity
        offset = 2,
    }
})
```

### `getBadgeConfig()`

**Returns:** `table` - current badge config state (for inspection)

This is the module's live config table, not a copy. Writing to it changes the global badge defaults without going through `configure()`, which means the cached badge colors are not invalidated and your new color will not appear until something else triggers a rebuild. Read it, do not mutate it.

### `destroy(id)`

Remove internal state for a tab bar ID. Call when dynamically created tab bars are no longer needed. Any pending `select()` is dropped and `getSelected(id)` goes back to reporting 1.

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
    { label = "Inbox", badge = unreadCount > 0 and unreadCount or nil, content = drawInbox },
})
if changed and selected == 2 then
    unreadCount = 0
end
```

### Badge Customization

```lua
-- Global badge style
tabs.configure({
    badgeConfig = {
        color = { 1.0, 0.4, 0.0, 0.9 },  -- orange, 90% opacity
        fontScale = 0.7,
    }
})

-- Per-tab override (this tab gets blue badges)
tabs.bar("main", {
    { label = "Chat", badge = msgCount, badgeStyle = {
        color = { 0.2, 0.5, 1.0, 1.0 },
    }, content = drawChat },
    { label = "Alerts", badge = alertCount, content = drawAlerts },  -- uses global orange
})
```

### Tab Selection with Category Clearing

```lua
-- Bridge tab selection to notification clearing
tabs.setOnSelect(function(barId, newIndex)
    if barId == "##main_tabs" and newIndex == 2 then
        wu.Notify.clearCategory("inbox")
    end
end)
```

### Programmatic Tab Selection

```lua
-- Switch to tab 2 when a condition is met
if shouldShowAdvanced then
    tabs.select("settings", 2)
end

-- Read which tab is active
local current = tabs.getSelected("settings")
```

### Using Tab Bar Flags

```lua
tabs.bar("fitted", tabDefs, {
    flags = ImGuiTabBarFlags.FittingPolicyResizeDown
})
```
