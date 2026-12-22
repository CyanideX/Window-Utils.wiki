# Modal

Centered popup dialogs sized as a percentage of the screen, with confirm, alert and info shortcuts, hold-to-confirm buttons, a styled look and a changelog preset.

The module is exposed as `wu.Modal`.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local modal = wu.Modal

-- Confirmation
modal.confirm("my_confirm", {
    title = "Delete Preset",
    body = "Are you sure?",
    onConfirm = function()
        deletePreset()
    end,
})

-- Alert
modal.alert("my_alert", {
    title = "Error",
    body = "Failed to save settings.",
})

-- Info
modal.info("my_info", {
    title = "About",
    body = "My Mod v1.0 by Author",
})
```

Modals sit in the middle of the screen, size to their content, and close when a button is clicked.

## How It Works

Call a modal function once, usually from a button click, and WindowUtils draws it every frame until it closes:

```lua
registerForEvent("onDraw", function()
    if ImGui.Begin("My Mod") then
        if wu.Controls.Button("  Delete  ", "danger") then
            wu.Modal.confirm("delete_confirm", {
                title = "Delete Item",
                body = "This cannot be undone.",
                onConfirm = function()
                    deleteItem()
                end,
            })
        end
    end
    ImGui.End()
end)
```

Don't call `modal.draw()` yourself. WindowUtils calls it every frame, but only while the CET overlay is open, so a modal opened with the overlay shut shows up the next time it opens. The popup appears one frame after the call. It blocks clicks on everything behind it until it closes.

To close one from code (a timer, some other event):

```lua
modal.close("delete_confirm")
```

To check whether one is open:

```lua
if modal.isOpen("delete_confirm") then
    -- still up
end
```

### More than one at a time

Only one modal shows at once. Opening another puts it on top, and the one under it comes back when the top one closes, so you can ask "are you sure?" from inside a modal. The same goes for modals from different mods.

`isOpen` is true for the ones waiting underneath too. A running [tutorial](tutorial) also waits while a modal is up.

### Errors in your code

If `content` or a button callback throws, the error is caught and printed to the CET console once (`[WindowUtils] Modal '<id>' content error: ...`). The buttons still draw, so the player can close the modal.

## Convenience Functions

These four write into the `opts` table you pass and then hand it to `open()`. `confirm`, `alert` and `info` overwrite `opts.buttons`, so any `buttons` you pass them are thrown away. `styled` only adds a Close button when you didn't pass `buttons`. Don't reuse an opts table if you need it unchanged afterwards.

### `confirm(id, opts)`

Confirm and Cancel.

```lua
modal.confirm("delete_all", {
    title = "Delete All Data",
    body = "This cannot be undone.",
    onConfirm = function() wipeData() end,
})
```

### `alert(id, opts)`

One OK button.

```lua
modal.alert("save_error", {
    title = "Save Failed",
    body = "Check file permissions.",
})
```

### `info(id, opts)`

One Close button.

```lua
modal.info("about", {
    title = "About My Mod",
    body = "Version 2.1 - Thanks for using this mod!",
})
```

### `styled(id, opts)`

No title bar. The title is centered inside, and the body sits on a tinted panel. Takes your own `buttons`.

```lua
modal.styled("status", {
    title = "System Status",
    body = "All systems operational.",
    widthPercent = 35,
})
```

## Core Function

### `open(id, opts)`

The one the shortcuts call. Use it when you want full control.

```lua
modal.open("my_modal", {
    title = "Custom Modal",
    body = "Some text above the content.",
    content = function(innerWidth)
        ImGui.Text("Arbitrary ImGui here")
    end,
    buttons = {
        { label = "Save", style = "active", onClick = function() save() end },
        { label = "Cancel", style = "inactive" },
    },
})
```

### `close(id)`

Closes a modal from code. Does nothing for an id that isn't open.

You can call it from anywhere: a button callback, `content`, or outside the modal. It never closes another mod's popup.

### `isOpen(id)`

True while the modal is open, including the frame between `open()` and the popup first appearing, and while it waits under another one.

### `isAnyOpen()`

True while any modal is open, yours or another mod's.

## Options Reference

### Modal Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| title | string | id | Title bar text (the centered heading when styled) |
| body | string | nil | Wrapped text above `content` |
| content | function | nil | `function(innerWidth)` for your own ImGui |
| buttons | table[] | one OK button | Button definitions (see below) |
| widthPercent | number | 33 | Width as % of screen width |
| heightPercent | number | nil | Fixed height as % of screen height. nil fits the content |
| maxHeightPercent | number | 50 | Height cap as % of screen height |
| paddingPercent | number | nil | Extra inner padding as % of screen width (sides) and height (top and bottom). Only used above 0 |
| styled | boolean | false | Centered title and panel background |
| panelBg | table | {0.65, 0.7, 1.0, 0.0225} | Panel RGBA behind the text, styled only |

That's everything `open()` reads. The shortcuts also read `onConfirm`, `holdToConfirm` and `holdDuration` before calling it, and anything else is ignored.

Widths use the 16:9 part of the screen, so on an ultrawide 33% is a third of a 16:9 screen of the same height, not a third of the whole thing.

The title can change between calls without opening a second modal. Only the id identifies it.

`buttons = {}` draws no button row at all.

### Confirm-Specific Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| onConfirm | function | - | Runs when confirmed |
| holdToConfirm | boolean | false | Confirm needs a hold instead of a click |
| holdDuration | number | 1.5 | Hold time in seconds |

### Button Definition

Modal copies each entry into its own def before passing it to `ButtonRow`, and only the fields below make it across. Everything else `ButtonRow` understands (`width`, `height`, `color`, `hoverIcon`, `hoverColor`, `elementId`, `alwaysShowTooltip`, `onRendered`, `progressFrom`, `progressStyle`, `truncatedTooltip` and so on) is dropped.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| label | string | - | Button text |
| icon | string | nil | IconGlyphs key. Icon alone makes an icon button, label plus icon a DynamicButton |
| style | string | "inactive" | Any `Styles.PushButton` name (see below) |
| onClick | function | nil | Click callback |
| onHold | function | nil | Hold callback, makes it a HoldButton |
| holdDuration | number | 2.0 | Hold time in seconds |
| progressDisplay | string | "overlay" | Hold progress: "overlay", "replace" or "external" |
| closesModal | boolean | true | `false` keeps the modal open after the click or hold |
| weight | number | nil | Relative width in the row |
| disabled | boolean\|string | false | Truthy greys it out and blocks clicks. `"hard"` also wraps it in BeginDisabled |
| tooltip | string\|table | nil | Hover tooltip, passed to `Tooltips.Show` |
| id | string | `<modalId>_btn_<i>` | Hold button id. Set it if you need a stable one |

Valid `style` values are the names `Styles.PushButton` takes: `"active"`, `"inactive"`, `"danger"`, `"warning"`, `"update"`, `"disabled"`, `"success"`, `"statusbar"`, `"label"`, `"labelOutlined"`, `"transparent"`, `"frameless"`.

Which buttons close the modal is decided when it opens:
- `onClick` only: the modal closes, then your callback runs. So a callback can open the next page under the same id.
- `onHold`: the hold closes it, then runs your callback. If the button also has `onClick`, a short click runs it but never closes, since a click isn't a confirm.
- Neither: clicking just closes the modal.
- `closesModal = false` turns the closing off in all three cases. A button with no callbacks then does nothing.

## Sizing Examples

### Fit the content (default)

33% wide, as tall as the content up to `maxHeightPercent`:

```lua
modal.info("dynamic", { title = "Dynamic", body = "Grows to fit." })
```

### Fixed size

```lua
modal.open("fixed", {
    title = "Fixed Size",
    body = "50% wide, 35% tall",
    widthPercent = 50,
    heightPercent = 35,
    buttons = { { label = "Close", style = "inactive" } },
})
```

### With padding

```lua
modal.info("padded", {
    title = "Padded",
    body = "Extra breathing room around content.",
    widthPercent = 40,
    paddingPercent = 3,
})
```

## Hold-to-Confirm

### Through `confirm`

```lua
modal.confirm("danger_action", {
    title = "Reset All Settings",
    body = "Hold to confirm reset.",
    holdToConfirm = true,
    holdDuration = 2.0,
    onConfirm = function() resetAll() end,
})
```

### With your own buttons

```lua
modal.open("custom_hold", {
    title = "Delete Preset",
    body = "Hold the delete button to confirm.",
    buttons = {
        { label = "  Hold to Delete  ", style = "danger",
          onHold = function() deletePreset() end,
          holdDuration = 1.5, progressDisplay = "overlay" },
        { label = "Cancel", style = "inactive" },
    },
})
```

## Styled Modals

No title bar. The title is drawn centered inside, with the body and content on a tinted panel.

```lua
modal.styled("about", {
    title = "About My Mod",
    body = "Version 2.0\nBuilt with WindowUtils.",
    widthPercent = 35,
})
```

### Styled with a content callback

```lua
modal.styled("status", {
    title = "System Status",
    widthPercent = 35,
    content = function(innerWidth)
        controls.ProgressBar(0.9, innerWidth, 0, "90%", "success")
    end,
    buttons = {
        { label = "Refresh", style = "active", closesModal = false,
          onClick = function() refresh() end },
        { label = "Close", style = "inactive" },
    },
})
```

### Styled with hold-to-confirm

```lua
modal.confirm("styled_delete", {
    title = "Delete Everything",
    body = "This action is irreversible.",
    styled = true,
    widthPercent = 35,
    holdToConfirm = true,
    holdDuration = 2.0,
    onConfirm = function() deleteAll() end,
})
```

### Custom panel background

```lua
modal.styled("custom_bg", {
    title = "Custom Colors",
    body = "Green-tinted panel background.",
    widthPercent = 35,
    panelBg = { 0.2, 0.8, 0.5, 0.06 },
})
```

## Changelog Preset

A ready-made changelog: version list down the left, that version's changes on the right.

### Basic Usage

```lua
modal.changelog("my_changelog", {
    title = "Changelog",
    versions = {
        { version = "2.0.0", date = "2026-04-01", changes = {
            "Added new feature X",
            "Fixed bug Y",
            "Improved performance of Z",
        }},
        { version = "1.0.0", date = "2026-01-15", changes = {
            "Initial release",
        }},
    },
})
```

Versions show in array order, so put the newest first. Each entry:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| version | string | yes | Shown in the list and as the panel header |
| date | string | no | Shown next to the header |
| changes | string[] | no | One bullet each. Leave it out for none |

### Changelog Options

`changelog` builds its own `content` and calls `open()` with a fixed set of options. It reads only these:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| title | string | "Changelog" | Modal title |
| versions | table[] | {} | Version entries |
| widthPercent | number | 30 | Modal width |
| heightPercent | number | 75 | Modal height (fixed) |
| maxHeightPercent | number | 80 | Height cap |
| buttons | table[] | Close button | Your own buttons |

`body`, `content`, `paddingPercent`, `styled` and `panelBg` do nothing here.

The buttons sit at the bottom of the changelog layout instead of the usual button row. They take the same fields as the Button Definition table, and close the same way.

With no versions it shows "No changelog entries." in muted text. The selected version is remembered per modal id for the session, and goes back to the first entry if it's out of range.

### Loading from JSON

```lua
local file = io.open("data/changelog.json", "r")
if file then
    local versions = json.decode(file:read("*a"))
    file:close()
    modal.changelog("my_changelog", {
        title = "Changelog",
        versions = versions,
    })
end
```

JSON format:
```json
[
    {
        "version": "2.0.0",
        "date": "2026-04-01",
        "changes": ["Added feature X", "Fixed bug Y"]
    }
]
```
