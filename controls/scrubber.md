# Scrubber

A seek bar like a video player's: a track with the played part filled, a playhead, diamond markers at given times, and a readout of the time under the mouse. Click or drag anywhere to seek. Pressing on a marker snaps to it and tells you which one.

To show a curve above it (speed over the shot, say), put a [Graph](graph) right before it: with the same width and markers, the two line up.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls

local keys = { 0, 1.9, 4.1, 7.4, 15 }   -- marker times, seconds

local t, changed, dragging, marker = c.Scrubber("myScrubber", elapsed, 15, {
    markers = keys,
    selected = 4,
})
if changed then pb:SeekTime(t) end
if marker then selectWaypoint(marker) end
```

---

## `Scrubber(id, value, max, opts?)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique ID |
| value | number | - | Current position, 0 to `max`. Values outside are clamped |
| max | number | - | Length of the track. 0 or less draws an empty track |
| opts.markers | number[]\|nil | nil | Marker positions, in the same unit as `value` |
| opts.labels | string[]\|nil | nil | Text shown before the time when hovering marker `i` |
| opts.selected | integer\|nil | nil | Marker index drawn highlighted |
| opts.onMarker | function\|nil | nil | `function(index)` called when a press lands on a marker |
| opts.default | number\|nil | nil | Right-click jumps here, clamped to the track |
| opts.overlay | string\|nil | nil | Short text drawn inside the bar on the right, e.g. `"wp 4 / 9"` |
| opts.height | number | frame height | Track height in pixels |
| opts.cols | number\|nil | nil | Grid columns (nil = fill remaining) |
| opts.format | string\|function\|nil | `m:ss.t` | Readout format: a printf string (`"%.2f s"`) or `function(value) -> string` |
| opts.readout | boolean | true | `false` hides the hover readout |
| opts.disabled | boolean | false | Draws dimmed and ignores the mouse |
| opts.elementId | string\|nil | nil | Tutorial/hint/bounds target ID |
| opts.snap | boolean | true | `false` makes markers display only: a press on one seeks to where it landed and no marker is reported |
| opts.markerStyle | string | `"diamond"` | `"diamond"`, `"tick"` (a thin bar about two thirds of the track tall), `"line"` (full height), `"dot"`, or `"none"` (not drawn, still snapped to) |
| opts.markerSize | number | 1 | Scales the marker: the diamond and dot size, the tick's height |
| opts.markerWidth | number | 2, scaled | Thickness of `"tick"` and `"line"` markers. The default scales with screen height |
| opts.markerColor | table\|nil | pale blue | `{r, g, b, a}` for markers |
| opts.markerColors | table[]\|nil | nil | A colour per marker, by index. Gaps fall back to `markerColor` |
| opts.selectedColor | table\|nil | green | The selected marker |
| opts.hoverColor | table\|nil | white | The marker under the mouse |
| opts.trackColor | table\|nil | frame background | The bar itself |
| opts.fillColor | table\|false\|nil | blue tint | The played part. `false` leaves it unfilled |
| opts.border | boolean | true | `false` drops the outline, including its hover and drag highlight |
| opts.rounding | number\|nil | frame rounding | Corner rounding of the bar |
| opts.playheadColor | table\|nil | green | The playhead |
| opts.playheadWidth | number | 2 | Playhead thickness |
| opts.overlayColor | table\|nil | light grey | The overlay text |

**Returns:** `number, boolean, boolean, integer|nil`
- the new value
- whether a click or drag moved it this frame
- whether the mouse is holding the track (a drag in progress)
- the marker index pressed this frame, or nil

### How it behaves

- A click on the track jumps there. Hold and drag and it keeps seeking every frame.
- A press within a few pixels of a marker snaps to that marker's time and reports it, both as the fourth return value and through `onMarker`. The value stays on the marker until the mouse moves a few pixels, then it scrubs normally. That way a click on a marker lands on it even when markers are close together.
- Hovering shows the time under the mouse. Over a marker it shows that marker's time instead, with its label if you passed `labels`. While dragging it shows the dragged value.
- The played part is a blue tint and the playhead a green line that reaches just past the bar. The selected marker is green, the others pale blue, and the one under the mouse white.

The third return value lets you treat a drag as one gesture, for example pausing a playback while the user scrubs and resuming on release:

```lua
local t, changed, active = c.Scrubber("scrub", pb:GetElapsed(), pb:GetDuration())
if active and not wasActive and pb:IsPlaying() then pb:Pause() resumeAfter = true end
if changed then pb:SeekTime(t) end
if wasActive and not active and resumeAfter then pb:Resume() resumeAfter = false end
wasActive = active
```

Markers are only drawn and hit-tested. The scrubber never moves them. Pass the same `markers` table every frame rather than building a new one, so nothing is allocated per frame.

### Marker styles and colours

Every style keeps markers at the same x, and the bar's ends are inset the same way whatever the style, so a [Graph](graph) above still lines up. The selected marker and the one under the mouse take `selectedColor` and `hoverColor` over any per-marker colour.

```lua
-- Thin ticks on a flat bar, keys colour-coded
local SCRUB = {
    markers = keys,
    markerStyle = "tick",
    markerColors = { red, nil, blue },   -- marker 2 uses markerColor
    trackColor = { 0.11, 0.15, 0.22, 1 },
    border = false,
}

-- Markers to look at, not to click
local GUIDES = { markers = beats, markerStyle = "line", markerWidth = 1, snap = false }
```

Colours are `{r, g, b, a}` tables. Keep them in variables made once, not table literals in the call, so the scrubber stays free of per-frame allocations.

## `FormatScrubTime(seconds)`

Formats seconds the way the default readout does: `7.44` gives `"0:07.4"`, `125.3` gives `"2:05.3"`. Handy for a "0:07.4 / 0:15.0" label next to the scrubber.
