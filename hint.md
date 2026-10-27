# Hint

A pulsing outline around one control, for when you want to point at something without running a whole tutorial. It goes away when the player clicks the control or after a timeout.

The module is exposed as `wu.Hint`.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local hint = wu.Hint
local controls = wu.Controls

-- Give your control an elementId
controls.Button("Settings", "inactive", 0, 0, { elementId = "settings_btn" })

-- Once, not every frame
hint.show("settings_btn")
```

## Basics

### Show a hint (click to dismiss)

```lua
hint.show("my_control_id")
```

The outline pulses until the player left-clicks that control. Other mouse buttons don't count.

An empty or non-string `elementId` is ignored. With WindowUtils' Debug Output on, it prints a line to the CET console.

### Show a hint with a timeout

```lua
hint.show("my_control_id", { dismiss = "timeout", duration = 5.0 })
```

Gone after 5 seconds, clicked or not. The clock keeps running while the overlay is closed, so a short timeout can run out before the player ever opens it.

### Hide a hint yourself

```lua
hint.hide("my_control_id")
```

Does nothing if that id has no hint.

### Replace a hint

Calling `show()` again on the same id replaces the hint and restarts its timer.

```lua
hint.show("my_btn", { dismiss = "timeout", duration = 3.0 })
-- Later, switch to click-dismiss:
hint.show("my_btn", { dismiss = "click" })
```

## More

### Only the first time

WindowUtils doesn't remember hints between sessions. Track that yourself:

```lua
if not mySettings.seenNewFeature then
    hint.show("new_feature_btn")
end
```

### Several at once

```lua
hint.show("step_1_btn")
hint.show("step_2_slider")
hint.show("step_3_combo")
-- Each one goes away on its own
```

### With tutorials

Hints and [tutorials](tutorial) find controls the same way, by `elementId`, so any control set up for one works with the other. Hints don't care whether a tutorial is running.

### Your own ImGui items

A plain ImGui item can take a hint too. Call `wu.ReportBounds(elementId)` straight after it:

```lua
ImGui.Button("Do the thing")
wu.ReportBounds("my_imgui_btn")
```

`ReportBounds` only does real work for ids that a hint or the current tutorial step points at, so it's fine to leave it in every frame.

## API Reference

| Function | Parameters | Description |
|----------|-----------|-------------|
| `hint.show(elementId, opts?)` | `elementId`: string, `opts`: table | Start a hint on that control |
| `hint.hide(elementId)` | `elementId`: string | Remove it now |
| `hint.shouldReport()` | - | True while any hint is showing |
| `hint.update()` | - | Internal, WindowUtils calls it each frame |
| `hint.render()` | - | Internal, WindowUtils calls it each frame |

There's no "clear all". Keep your own list of ids and call `hide` on each.

### opts

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `dismiss` | `"click"` or `"timeout"` | `"click"` | How it goes away |
| `duration` | number | nil | Seconds, for `"timeout"` |

### Dismiss modes

| `dismiss` value | What happens |
|-----------------|-----------|
| `"click"` (default) | Gone when the control is left-clicked |
| `"timeout"` with a number `duration` | Gone `duration` seconds after `show()` |
| `"timeout"` without `duration` | Stays until you call `hide` |
| anything else, like `"manual"` | Stays until you call `hide` |

Nothing checks the value, so a typo leaves the hint pulsing forever. Closing and reopening the overlay doesn't clear hints either.

## Look

Hints use the tutorial's outline settings, set through `Tutorial.setSetting()` (see [Tutorial settings](tutorial#settings)):

- `strokeMin` / `strokeMax`: outline thickness range
- `pulseSpeed`: how fast it pulses
- `pulseEasing`: `linear`, `easeIn`, `easeOut`, `easeInOut` or `bounce`
- `spotlightRounding`: corner rounding. Negative follows the UI's frame rounding

The color is fixed (teal, fading with the pulse), and the outline sits 4 pixels outside the control. It's drawn over everything, windows included, and only while the overlay is open.

## Requirements

The control needs an `elementId` in its opts, or a `wu.ReportBounds` call if it's your own ImGui item. If the control isn't drawn this frame (its tab isn't open, its window is closed), there's nothing to outline or click, so the hint just waits.
