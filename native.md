# Native

`wu.Native` is the Lua side of WindowUtilsNative, a small RED4ext plugin that comes with WindowUtils. It gives you a microsecond clock, the game's own frame times and the game's memory use. WindowUtils uses the same plugin for its [window list](windows) and to read other mods' windows straight from ImGui, which is what makes [Override All Windows](guide#override-all-windows) flicker-free.

Everything here works without the plugin: `Now` falls back to CET's `os.clock` and the rest return nil. So you can call it whether or not your players have RED4ext.

## Installing

The plugin is in the WindowUtils download at `red4ext/plugins/WindowUtils/WindowUtilsNative.dll`, and needs [RED4ext](https://github.com/WopsS/RED4ext). When it's loaded, the RED4ext log says so, and the Plugin row in the [Performance window](profiler)'s System section shows its version.

It doesn't hook or patch any game code, so a game update doesn't break it. It does read CET's ImGui, and it checks that ImGui is the version it knows first. If a CET update changes ImGui, the live window reader switches itself off and Override All Windows falls back to working without it. The clock, frame times and window list keep working.

## Quick Start

```lua
local N

registerForEvent("onInit", function()
    local wu = GetMod("WindowUtils")
    N = wu and wu.Native
end)

local function timeIt()
    local t0 = N.Now()
    doWork()
    print(string.format("doWork: %.1f us", (N.Now() - t0) * 1e6))

    local avg, p99, worst = N.FrameStats()
    if avg then
        print(string.format("game frames: %.2f ms average, %.2f ms worst", avg, worst))
    end
end
```

CET hands plugins to Lua only after every mod's `init.lua` has run, so `Available()` is false while your `init.lua` is still loading. Ask from `onInit` or later. `Now` is safe to keep a copy of at any point: it switches to the precise clock as soon as the plugin turns up.

## API

### `Native.Available()`

**Returns:** `boolean` - true when WindowUtilsNative is loaded

### `Native.Version()`

**Returns:** `number|nil` - the plugin's version as major * 10000 + minor * 100 + patch, so 1.0.0 is `10000`. nil without the plugin

### `Native.Now()`

Seconds since the plugin loaded, to the microsecond. Without the plugin it's `os.clock`, which only moves in whole milliseconds.

**Returns:** `number`

### `Native.PreciseClock()`

**Returns:** `boolean` - true when `Now` is the plugin's microsecond clock

### `Native.FrameStats()`

The game's frame times over the last 1024 recorded frames, timed on the game's main loop, so frame generation doesn't add fake frames.

The game frame timer only runs while the [Performance window](profiler) records, since it'd cost every frame otherwise. Until something's been recorded every value is 0. After recording stops you keep getting the last recording.

**Returns:** `avg, p99, worst, low1, hitches, held, total, last`, or nil without the plugin

| Value | Description |
|-------|-------------|
| avg | Average frame time in ms |
| p99 | 99th percentile in ms |
| worst | Slowest frame in ms |
| low1 | Average of the slowest 1% in ms |
| hitches | Frames that took over twice the median |
| held | Frames the numbers cover, up to 1024 |
| total | Frames recorded since recording last started |
| last | The last frame in ms |

### `Native.FrameTimes(out)`

Fills `out` with the frame times `FrameStats` covers, in ms, oldest first. It's cleared first, so reuse one table rather than making a new one each time.

**Returns:** `table|nil` - `out`, or nil without the plugin

### `Native.ProcessMemory()`

**Returns:** `private, workingSet, peak` - the game's memory in MB, or nil without the plugin

### `Native.Stats()`

How the plugin's `layout.ini` reading is going.

**Returns:** `checks, reads, parses, lastReadUs, lastParseUs, worker`, or nil without the plugin

| Value | Description |
|-------|-------------|
| checks | Times it checked whether the file changed |
| reads | Times it read the file |
| parses | Times the file had actually changed and was parsed |
| lastReadUs | The last read, in microseconds |
| lastParseUs | The last parse, in microseconds |
| worker | `true` when the checks run on the plugin's own thread rather than a game frame |
