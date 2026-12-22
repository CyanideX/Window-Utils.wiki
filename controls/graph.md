# Graph

A line graph over a track: one curve from numbers you've already worked out, light bands between markers, a playhead, and a readout of the value under the mouse. Clicking a band picks it. It's built to sit on top of a [Scrubber](scrubber) of the same width, with every marker at the same x as the scrubber's, so the two read as one control: the graph shows how something changes over the length, the scrubber moves along it.

A typical use is camera speed over a path: the markers are the waypoints, the bands are the stretches between them, and clicking a stretch selects it.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local c = wu.Controls

local keys = { 0, 1.9, 4.1, 7.4, 15 }   -- marker positions, seconds
local speeds = buildSpeedSamples()      -- your numbers, worked out once, not every frame

local GRAPH = { max = 15, markers = keys, valueFormat = "%.1f m/s" }
local SCRUB = { markers = keys }

GRAPH.playhead = elapsed
GRAPH.selectedBand = pickedStretch
local band = c.Graph("speed", speeds, GRAPH)
if band then pickedStretch = band end

local t, changed = c.Scrubber("seek", elapsed, 15, SCRUB)
if changed then pb:SeekTime(t) end
```

---

## `Graph(id, samples, opts?)`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| id | string | - | Unique ID |
| samples | number[]\|nil | - | The curve's values, spread evenly from 0 to `opts.max`. 100 to 200 is plenty. nil draws an empty graph |
| opts.max | number | 1 | Length of the x axis, in the same unit as the Scrubber's `max` |
| opts.yMin | number | 0 | Value at the bottom of the graph |
| opts.yMax | number\|nil | highest value plus 12% | Value at the top. The default leaves 12% of the range above `yMin` free over the curve. It looks at `samples` and `reference`. Pass one to keep the scale still while the curve changes, and to skip that scan |
| opts.markers | number[]\|nil | nil | Positions along x, in order. Ones between 0 and `max` draw as faint lines. Band `i` lies between markers `i` and `i + 1` |
| opts.labels | string[]\|nil | nil | Text under marker `i`, in a strip below the graph |
| opts.selectedMarker | integer\|nil | nil | Draws that marker's line in green, lights the bands either side of it and its label |
| opts.selectedBand | integer\|nil | nil | Lights that band and the labels at both its ends |
| opts.playhead | number\|nil | nil | A green line at this x |
| opts.reference | number[]\|nil | nil | A second curve, dashed and grey, for comparison. Same spacing as `samples` |
| opts.color | table\|nil | light blue | `{r, g, b, a}` for the curve |
| opts.lineWidth | number | 2 | Curve thickness. The dashed reference is drawn at three quarters of it |
| opts.exact | boolean | false | `true` draws one line per pair of samples instead of merging nearly straight stretches. See Cost |
| opts.trackColor | table\|nil | dark blue-grey | The graph's background |
| opts.bandColor | table\|nil | faint green | Lit bands, used as given, alpha included. The band under the mouse gets half its alpha |
| opts.dividerColor | table\|nil | dark blue | The lines at inner markers |
| opts.selectedColor | table\|nil | green | The selected marker's line and the highlighted labels |
| opts.labelColor | table\|nil | light grey | The other labels |
| opts.referenceColor | table\|nil | grey | The dashed reference curve |
| opts.playheadColor | table\|nil | green | The playhead |
| opts.playheadWidth | number | 2 | Playhead thickness |
| opts.rounding | number\|nil | frame rounding | Corner rounding of the background |
| opts.height | number | 2.25 x frame height | Height of the graph itself, not counting labels |
| opts.cols | number\|nil | nil | Grid columns (nil = fill remaining) |
| opts.scrubberHeight | number | frame height | The `height` of the Scrubber you stack it with, so the ends line up. See below |
| opts.clickBands | boolean | true | `false` stops bands lighting on hover and being picked |
| opts.format | string\|function\|nil | `m:ss.t` | Readout for x, as the Scrubber's `format` |
| opts.valueFormat | string\|function\|nil | `"%.1f"` | Readout for the value: a printf string or `function(value) -> string` |
| opts.readout | boolean | true | `false` hides the hover readout |
| opts.disabled | boolean | false | Draws dimmed and ignores the mouse |
| opts.elementId | string\|nil | nil | Tutorial/hint/bounds target ID |

**Returns:** `integer|nil, number|nil`
- the band clicked this frame, or nil
- the x value under the mouse while it's over the graph, or nil

### How it behaves

- Hovering shows the time and the value there in a tooltip, and lights the band under the mouse a little if bands are clickable.
- A click (press and release) on a band returns its index. Clicks outside the first and last markers return nothing.
- Selecting a marker lights the two stretches touching it. Selecting a band lights just that one.
- Labels are centred on their marker and kept inside the graph at the ends, so the first sits flush left and the last flush right. When two would overlap, the later one is skipped, unless it's highlighted.
- Values above `yMax` or below `yMin` are drawn flat against the edge.

### Lining up with a Scrubber

The Scrubber keeps its first and last markers inside the bar, so its track starts and ends a few pixels in from each side, and the inset grows with its height. The Graph uses the same inset, worked out from `scrubberHeight`. Leave it out when the scrubber uses its default height. When you give the scrubber a `height`, pass the same number as `scrubberHeight`. Both must also be the same width, which they are by default (each fills the remaining width), or with the same `cols`.

```lua
local SCRUB_H = math.floor(c.getFrameCache().frameHeight * 1.15 + 0.5)
GRAPH.scrubberHeight = SCRUB_H
SCRUB.height = SCRUB_H
```

The Scrubber's `markerStyle`, `trackColor`, `playheadColor` and friends don't affect where things sit, so style the pair however you like and they still line up.

### Cost

Nothing is allocated per frame: reuse the `samples`, `markers`, `labels`, colour and opts tables, and set the fields that change on the same opts table each frame. The hover readout builds its text only while the mouse is over the graph.

CET has no polyline, so every line is a call. Stretches of the curve that are nearly straight are drawn as one line, which never strays more than a quarter of a pixel from any sample it covers. A smooth 200-sample curve comes out at roughly 10 to 25 lines instead of 199, and you can't see the difference. If you need every step drawn as its own line, set `exact = true`. The dashed reference curve always draws every other step.
