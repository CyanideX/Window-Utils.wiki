# Profiler

What your windows cost per frame. Open it from WindowUtils' settings window, **Developer > Performance**, or from code with `Profiler.Open()`. It records while it's open, on frames with the overlay open. Turn on **Overlay closed** to record only frames with the overlay shut instead, to time an `onUpdate` hook during play; it pauses while you have the overlay open to read the numbers.

Every window drawn with `wu.Begin` gets a row without any setup, on the frames it draws (a collapsed or closed window has none, since many mods skip `End` then). Inside a window, every [Column, Row or MultiRow](controls/layout) slot with a `name` gets a row of its own, with no profiler calls. For anything else, inside a window or outside one (an `onUpdate` hook), wrap it in a scope. To see how often something happens (a rebuild, a file write), count it.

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
local P = GetMod("WindowUtils").Profiler

registerForEvent("onUpdate", function(dt)
    P.Begin("My Mod update")
    updateThings(dt)
    P.End()
end)

registerForEvent("onDraw", function()
    if wu.Begin("My Mod") then
        P.Begin("list")
        drawList()
        P.End()
    end
    wu.End()
end)

local function rebuildPath()
    P.Count("My Mod: path rebuilds")
    ...
end
```

The Performance window then shows "My Mod" with "list" under it, "My Mod update" as a row of its own, and "My Mod: path rebuilds" per second and per frame.

## Reading the numbers

- **ms/frame**: the average over every frame recorded since recording started or was reset, frames where the row didn't run included. Only frames with the overlay open are recorded, or only closed ones with **Overlay closed** on.
- **worst ms**: the slowest single frame.
- **calls / worst**: ImGui calls per frame and the most in one frame, with **ImGui calls** turned on (see below: this doesn't work in game).
- **KB**: Lua memory allocated per frame, with **Memory** turned on.
- **Frame**: average frame time and FPS over the last 240 frames, the worst since recording started, and a graph of the last 240 frames. It uses ImGui's own clock, so it's exact.

With [WindowUtilsNative](native) loaded, scope times use its microsecond clock, and the cost of reading the clock is taken back out of each row, so even a tiny scope reads true. The Native section at the bottom says "Scope times use the microsecond clock" when that's the case.

Without the plugin it falls back to CET's `os.clock`, which moves in whole milliseconds, so a single frame's time comes out as 0 or 1 ms, give or take. Read the averages then, and leave it running a few seconds; a few hundred frames make them accurate to a few hundredths of a millisecond. The worst-frame column is still useful for hitches of a millisecond or more.

In game most of a window's cost is its ImGui calls, since each one crosses from Lua into the game. A list row built from styled buttons costs about four times what one built from [text cells](controls/drags#text_definition-fields-type--text) does. CET won't let calls be counted in game (see **ImGui calls** below), so compare ms instead, or count them in WindowUtils' offline tests.

**Copy report** puts every number on the clipboard as text.

## Options in the window

Stop, Reset and Copy report sit on the first row, the options below them.

| Button | What it does |
|--------|--------------|
| Stop / Start | Stops recording and keeps the numbers; Start begins again from zero |
| Reset | Starts the averages again from zero, still recording |
| Copy report | Copies the numbers as text |
| ImGui calls | Counts every ImGui call per row by wrapping the ImGui functions. In game CET doesn't go through the wrapped functions, so it shows "ImGui calls can't be counted here" and leaves the columns at "-". It works in WindowUtils' offline tests (`tests/test_calls.lua`), which count calls that way |
| Memory | Lua memory allocated per frame per row, from `collectgarbage("count")`. A garbage collection inside a scope spoils that one sample, which is skipped. Starts again from zero |
| Overlay closed | Records only frames with the overlay closed, for work done outside windows during play, and pauses while it's open so the numbers hold still. Off, closed frames are skipped instead, so window rows average over frames that could draw. Starts again from zero |
| CET probe | Times 100 calls each of `GetWindowDrawList`, `GetStyle`, `GetCursorScreenPos` and `GetColorU32` every frame, as rows of their own: a row's ms divided by 100 is one call's cost, and its KB times 10 is about the bytes each call allocates. Runs only while it's on. Starts again from zero |
| Native probe | Times 100 calls each of WindowUtilsNative's `Now` and `LayoutVersion`, and 10 of `LayoutNames` plus `LayoutRects`, every frame, as rows of their own: a row's ms divided by its count is one call. Greyed out without the plugin. Starts again from zero |

## Native and Override All

The bottom of the window is about [WindowUtilsNative](native) and the game around it, one line each:

| Line | What it tells you |
|------|-------------------|
| WindowUtilsNative 1.0.0. Window list from ... | The plugin's version, and where the window list comes from: WindowUtilsNative, Window Manager's RedCetWM, or nowhere |
| Scope times use ... | The microsecond clock and what one read costs, or `os.clock` without the plugin |
| layout.ini (background thread): ... | How often the plugin has checked, read and parsed CET's `layout.ini`, and how long the last read and parse took. The checks happen on a thread of their own, so a slow disk never costs a game frame |
| Live reader on: N windows, ... | The plugin reads ImGui's windows directly, for [Override All Windows](guide#override-all-windows). Shows how many windows, how many scans and how long the last one took. "Looking for ImGui" for a moment at first. If it says "off", the reason follows, and Override All falls back to working without it |
| Game frames: ... | The game's own frame times over the last 1024 frames: average, 99th percentile, the slowest 1%, the worst, and how many hitches (frames over twice the median) |
| Game memory: ... | The game's private memory, working set and peak, in MB |
| Window Manager ... | Whether CET Window Manager is installed, and its plugin version |

With Override All Windows on, a line above it says how it's working: "from the live reader" with how many windows it manages and how many aren't drawn, or "by checking" when the reader is off, with how many it's waiting on and how many it left alone because their mod draws after WindowUtils. In that mode the counters list "Override All checks", how many windows it opens to check per second and per frame.

## API

### `Profiler.Begin(label)` / `Profiler.End()`

Times everything between them as a row under whatever scope or window is open. Every `Begin` needs its `End`. Use a fixed string for the label; building one each frame (`"row " .. i`) allocates.

A scope left open by an error doesn't spoil later frames: each frame starts at the top again.

### `Profiler.Count(label, n?)`

Adds `n` (default 1) to a counter, shown per second and per frame.

### `Profiler.SetBudget(label, ms)` / `Profiler.GetBudget(label)`

The row's ms/frame turns red once it averages more than `ms`. The label is a window's title (before any `##`) or a scope's label. `nil` removes it.

### `Profiler.Open()` / `Profiler.Close()` / `Profiler.IsOpen()`

Opens or closes the Performance window. Recording starts when it opens and stops when it closes.

### `Profiler.Start(opts?)` / `Profiler.Stop()` / `Profiler.Reset()` / `Profiler.IsRecording()`

Recording without the window, for a test or a console command. `opts = { calls = true, memory = true, closed = true }` turns on the extra counts and records frames with the overlay closed instead of open. `Profiler.IsRecordingClosed()` says whether it's on.

### Results

| Function | Returns |
|----------|---------|
| `Profiler.Elapsed()` | frames recorded, and the seconds they cover |
| `Profiler.FrameTime()` | average frame time (s) over the last 240 frames, worst since Start, frames in the average |
| `Profiler.Root()` | the tree of rows: each row has `name`, `label`, `kind` ("window" or "scope"), `depth` and `childList` |
| `Profiler.Stats(row)` | ms per frame, calls per frame, KB per frame, worst ms, worst calls |
| `Profiler.Counters()` | `{ { label, count }, ... }` in the order they first counted |
| `Profiler.Report()` | everything as text |

## Cost

While nothing records, `Begin`, `End` and `Count` return at once, and `wu.Begin`, `wu.End` and each named layout slot do one check each. While recording, a row it has seen before allocates nothing.

WindowUtils' own per-frame work shows as the "WindowUtils" row, split into upkeep, tutorials and hints, its settings window, modals, Override All, notifications and saving. A floating [popout](popout) is a row of its own, named by its title, since its content belongs to the mod that owns it. The Performance window doesn't count itself.
