# Profiler

What your windows cost per frame. Open the Performance window from WindowUtils' settings window (**Developer**, then **Performance**), or from code with `Profiler.Open()`. It records while it's open, on frames with the overlay open. Turn on **Overlay Closed** to record only frames with the overlay shut instead, to time an `onUpdate` hook during play. It pauses while the overlay's open so the numbers hold still while you read them.

Every window drawn with `wu.Begin` gets a row with no setup, on the frames it draws. A collapsed or closed window gets nothing, since plenty of mods skip `End` then. Inside a window, every [Column, Row or MultiRow](controls/layout) slot with a `name` gets its own row, again with no profiler calls. For anything else, in a window or outside one (an `onUpdate` hook), wrap it in a scope. To see how often something happens (a rebuild, a file write), count it.

## Quick Start

Name your layout's slots and the Performance window breaks your window down by them:

```lua
c.Column("main", {
    { auto = true, name = "header", content = drawHeader },
    { flex = 1, name = "list", content = drawList },
    { auto = true, name = "footer", content = drawFooter },
})
```

Scopes and counters cover the rest:

```lua
local wu = nil

registerForEvent("onInit", function()
    wu = GetMod("WindowUtils")
end)

registerForEvent("onUpdate", function(dt)
    wu.Profiler.Begin("My Mod update")
    updateThings(dt)
    wu.Profiler.End()
end)

registerForEvent("onDraw", function()
    if wu.Begin("My Mod") then
        wu.Profiler.Begin("list")
        drawList()
        wu.Profiler.End()
    end
    wu.End()
end)

local function rebuildPath()
    wu.Profiler.Count("My Mod: path rebuilds")
    ...
end
```

The Performance window then shows "My Mod" with "list" under it, "My Mod update" as a row of its own, and "My Mod: path rebuilds" per second and per frame.

Always call them through the table, like above, or through `local P = wu.Profiler` and `P.Begin(...)`. Don't cache `local Begin = wu.Profiler.Begin`: while nothing records, `Begin`, `End` and `Count` are swapped for empty functions, and a cached one never gets swapped back.

## Reading the numbers

At the top, under the buttons:

- **Graph**: frame times over the last 240 recorded frames.
- **Status**: Not Recording, Recording, "Recording, overlay closed only", or Stopped.
- **Average**: frame time and FPS over the last 240 recorded frames.
- **Worst**: the slowest frame since recording started.
- **Recorded**: how many frames, over how many seconds.

The frame numbers come from ImGui's own clock, so they're not stuck at whole milliseconds like `os.clock`.

Then one row per window and scope:

- **Avg ms**: total time divided by every frame recorded, frames where the row didn't run included.
- **Worst ms**: the slowest single frame.
- **KB**: Lua memory allocated per frame, only with **Memory** on.

Counters come last, per second and per frame.

With [WindowUtilsNative](native) loaded, scope times use its microsecond clock, and the cost of reading the clock is taken back out of each row, so even a tiny scope reads true. The System section's Clock line says "Microsecond" when that's the case.

Without the plugin it falls back to CET's `os.clock`, which moves in whole milliseconds, so a single frame reads 0 or 1 ms. Read the averages then, and leave it running a few seconds. A few hundred frames get them to a few hundredths of a millisecond. Worst ms still catches hitches of a millisecond or more.

## Buttons

| Button | What it does |
|--------|--------------|
| Stop / Start | Stop keeps the numbers. Start begins again from zero |
| Reset | Starts the averages again from zero, still recording |
| Copy Report | Every number as text on the clipboard, for a bug report |
| Memory | Lua memory allocated per frame per row, from `collectgarbage("count")`. A garbage collection inside a scope spoils that sample, so it's skipped. Starts again from zero |
| Overlay Closed | Records only frames with the overlay closed, for work mods do during play, and pauses while it's open. Off, closed frames are skipped instead, so window rows average over frames that could draw. Starts again from zero |

## System

A collapsible section about [WindowUtilsNative](native) and the game around it:

| Line | What it tells you |
|------|-------------------|
| Plugin | The WindowUtilsNative version, or "Not loaded" |
| Clock | "Microsecond" and what one read costs, or "os.clock, whole ms only" without the plugin |
| Live Reader | "On" with how many windows the plugin reads straight from ImGui, for [Override All Windows](guide#override-all-windows). "Looking for ImGui" for a moment at first. "Off" comes with the reason, and Override All falls back to working without it |
| Scan Time | How long the reader's last scan took, while it's on |
| Layout File | How many times the plugin has read CET's `layout.ini`, and how long the last read and parse took. That happens on a thread of its own, so a slow disk never costs a game frame |
| Game Frames | The game's own frame times over the last 1024 recorded frames: average and 99th percentile. Frame generation doesn't count |
| Worst Frame | The slowest of those, and how many hitches (frames over twice the median) |
| Game Memory | The game's working set, in GB |
| Override All | "Off", or how many windows it manages and how many aren't drawn right now. With the live reader off, it's how many it's still waiting on instead |

The plugin only times game frames while the Performance window records. The rest of the time that timer's off and costs nothing.

When Override All has to open windows to check them (live reader off), the counters get an "Override All checks" row: how many it opens per second and per frame.

## API

Get it with `GetMod("WindowUtils").Profiler`.

### `Profiler.Begin(label)` / `Profiler.End()`

Times everything between them as a row under whatever scope or window is open. Every `Begin` needs its `End`. Use a fixed string for the label: building one each frame (`"row " .. i`) allocates.

A scope left open by an error doesn't spoil later frames, since each frame starts back at the top.

### `Profiler.Count(label, n?)`

Adds `n` (default 1) to a counter, shown per second and per frame.

### `Profiler.SetBudget(label, ms)` / `Profiler.GetBudget(label)`

The row's Avg ms turns red once it averages more than `ms`. The label is a window's title (before any `##`), its full name or `"###id"`, or a scope's label. `nil` removes it.

### `Profiler.Open()` / `Profiler.Close()` / `Profiler.IsOpen()`

Opens or closes the Performance window. Recording starts when it opens and stops when it closes, overlay or not.

### `Profiler.Start(opts?)` / `Profiler.Stop()` / `Profiler.Reset()` / `Profiler.IsRecording()`

Recording without the window, for a test or a console command. `opts = { memory = true, closed = true }` counts memory and records frames with the overlay closed instead of open. Start always begins from zero, and recording kicks in on the next frame.

Opening or closing the Performance window restarts or stops recording with the window's own options, so don't mix the two.

`Profiler.IsCountingMemory()` and `Profiler.IsRecordingClosed()` say which options are on. `Profiler.CanCountMemory()` is false if `collectgarbage` isn't there.

### Results

| Function | Returns |
|----------|---------|
| `Profiler.Elapsed()` | Frames recorded, and the seconds they cover |
| `Profiler.FrameTime()` | Average frame time (s) over the last 240 frames, worst since Start, frames in the average |
| `Profiler.FrameHistory(out)` | Fills `out` with the last 240 frame times in seconds, oldest first, and returns it |
| `Profiler.ClockInfo()` | Whether scope times use the microsecond clock, and what one read costs in seconds |
| `Profiler.Root()` | The tree of rows. Each row has `name`, `label`, `kind` ("window" or "scope"), `depth` and `childList` |
| `Profiler.Stats(row)` | Avg ms per frame, KB per frame, worst ms |
| `Profiler.Counters()` | `{ { label, count }, ... }` in the order they first counted |
| `Profiler.Report()` | Everything as text, what Copy Report copies |

A `"Title###id"` window is one row, keyed by `"###id"` and shown by the first title it had, so a title with a live counter in it doesn't make a new row every frame. A window with no title, like `"##bar"`, shows by its id.

## Cost

While nothing records, `Begin`, `End` and `Count` are empty functions, and `wu.Begin`, `wu.End` and each named layout slot make one call to an empty function. While recording, a row it's already seen allocates nothing.

WindowUtils' own per-frame work shows as the "WindowUtils" row, split into upkeep, tutorials and hints, windows (settings window, Window Browser, Icon Browser), modals, Override All, notifications and saving. A floating [popout](popout) gets its own row, named by its title, since its content belongs to the mod that owns it. The Performance window doesn't count itself.
