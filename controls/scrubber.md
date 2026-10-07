# Scrubber

A seek bar like a video player's: a track with the played part filled, a playhead, diamond markers at given times, and a readout of the time under the mouse. Click or drag anywhere to seek. Pressing on a marker snaps to it and tells you which one.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls

local keys = { 0, 1.9, 4.1, 7.4, 15 }   -- marker times, seconds

local t, changed, dragging, marker = c.Scrubber("myScrubber", now, 15, {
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
| opts.default | number\|nil | nil | Right-click reset value |
| opts.overlay | string\|nil | nil | Short text drawn inside the bar on the right, e.g. `"wp 4 / 9"` |
| opts.height | number | frame height | Track height in pixels |
| opts.cols | number\|nil | nil | Grid columns (nil = fill remaining) |
| opts.format | string\|function\|nil | `m:ss.t` | Readout format: a printf string (`"%.2f s"`) or `function(value) -> string` |
| opts.readout | boolean | true | `false` hides the hover readout |
| opts.disabled | boolean | false | Draws dimmed and ignores the mouse |
| opts.elementId | string\|nil | nil | Tutorial/hint/bounds target ID |

**Returns:** `number, boolean, boolean, integer|nil`
- the new value
- whether a click or drag moved it this frame
- whether the mouse is holding the track (a drag in progress)
- the marker index pressed this frame, or nil

### How it behaves

- A click on the track jumps there; holding and dragging keeps seeking every frame.
- A press within a few pixels of a marker snaps to that marker's time and reports it, both as the fourth return value and through `onMarker`. The value stays on the marker until the mouse moves a few pixels, then it scrubs normally. That makes clicking a marker reliable even when markers are close together.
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

Markers are only drawn and hit-tested; the scrubber never moves them. Pass the same `markers` table every frame rather than building a new one, so nothing is allocated per frame.

## `FormatScrubTime(seconds)`

Formats seconds the way the default readout does: `7.44` gives `"0:07.4"`, `125.3` gives `"2:05.3"`. Handy for a "0:07.4 / 0:15.0" label next to the scrubber.
