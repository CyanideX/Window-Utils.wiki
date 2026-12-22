# Begin / End

Drop-in replacements for `ImGui.Begin` / `ImGui.End`. Grid snapping, animation and collapsed-size tracking come with them, so there's no separate `Update()` call.

## Quick Start

```lua
local wu = GetMod("WindowUtils") or ImGui

registerForEvent("onDraw", function()
    if wu.Begin("My Window") then
        ImGui.Text("Hello")
    end
    wu.End()
end)
```

The `or ImGui` fallback means the same code runs when WindowUtils isn't installed: the calls just go straight to ImGui.

## API

### `wu.Begin(windowName, ...)`

Takes the same arguments as `ImGui.Begin`, plus an optional opts table at the end.

```lua
-- Minimal
if wu.Begin("My Window") then ... end

-- With flags
if wu.Begin("My Window", ImGuiWindowFlags.NoResize) then ... end

-- With close button (pOpen)
local open, visible = wu.Begin("My Window", true)

-- With flags and close button
local open, visible = wu.Begin("My Window", true, ImGuiWindowFlags.NoResize)

-- With opts table
if wu.Begin("My Window", { skip = isDocked }) then ... end
```

A single number after the name is read as flags, and anything else as `pOpen`. Returns the same values as CET's `ImGui.Begin`: `visible`, or `open, visible` if you passed `pOpen`. `open` turns false when the player clicks the close button, and `visible` is false while the window is collapsed.

### `wu.End()`

Replaces `ImGui.End`. Always call it after `wu.Begin`, whether the window is visible or not.

```lua
if wu.Begin("My Window") then
    -- content
end
wu.End()  -- always call End
```

## Opts Table

Pass a table as the last argument:

| Option | Type | Description |
|--------|------|-------------|
| `skip` | boolean | Skip `Update()` this frame. The window stays registered but won't snap or animate. Only the literal `true` skips. Handy when docking or embedding |
| `ignored` | boolean | Ignore the window for good, read on its first call. No management, no grid snap. Saved to disk, and it's listed under Locked in the browser |
| `pOpen` | boolean | Ignored, only there for older code. For a close button, pass `pOpen` as the second argument (see [Close Button](#close-button)) |
| `size` | `{ w, h }` | Size the window opens at the very first time, as a list: `{ 400, 300 }`. After that its saved or dragged size wins. Reuse one table rather than building it every frame |
| `cacheKey` | string | Name of the file the window's splitter sizes, toggles and saved popouts go to, instead of one named after the title. See [Saved Layout](#saved-layout) |

```lua
-- Skip grid management when docked
if wu.Begin("Timeline", { skip = isDocked }) then ... end

-- Ignore an overlay window for good
wu.Begin("##hitzone", { ignored = true })
```

## Saved Layout

Splitters, toggle panels and popouts with `persist = true` remember their sizes and states between sessions. They save to a file in `WindowUtils/data/cache/` belonging to the window they're drawn in. `wu.Begin` tells them which window that is, so everything inside saves under it, and floating popouts save under the window that owns them.

By default the file is named after the window's title, lower case with only letters and digits kept: "Echo Dev" saves to `echodev.json`. A `"Title###id"` window goes by its id instead, so `"Echo Dev###echo_main"` saves to `echomain.json` whatever the title says. A title with no Latin letters or digits in it gets a file named after its bytes. For plain titles that has two weak spots. A title that changes (a count in it, a rename, a translation) starts a new file and the saved sizes seem lost, and two mods whose windows share a title share a file. `cacheKey` fixes both by naming the file yourself:

```lua
local MAIN_WINDOW = { cacheKey = "mymod" }   -- saves to data/cache/mymod.json

if wu.Begin(L("window_title") .. "###mymod_main", MAIN_WINDOW) then ... end
wu.End()
```

The key goes through the same clean-up as a title, so keep it to letters and digits. Switching an existing window to a key doesn't lose anything: sizes saved under the old title are found the first time they're needed and copied into the new file.

## Window Names and Stable IDs

WindowUtils follows ImGui's `###` rule: in `"Title###id"` only the `###id` part names the window, so the title in front can change every frame. Grid state, per-window config, the ignore and lock flags, `window_cache.json` and the intermod API all go by `"###id"`, and take either spelling.

```lua
-- One window as far as WindowUtils is concerned, whatever the count says
local title = string.format("Settings (%d)###mywin", count)
if wu.Begin(title) then ... end
wu.End()

wu.SetWindowConfig("###mywin", { gridUnits = 1 })
```

A window named with plain `##` (`"Title##id"`) still goes by its whole name, the same as in ImGui, so keep that one constant.

## Window Tags

Add a tag to any window name to change how WindowUtils treats it. Tags work with both `wu.Begin` and plain `ImGui.Begin`, and inside ImGui's `##` hidden ID.

| Tag | Effect | Equivalent opts |
|-----|--------|-----------------|
| `-wui` | Ignored: no management, listed under Locked in the browser | `{ ignored = true }` |

Tags are the way to go for windows drawn with plain `ImGui.Begin`. With `wu.Begin`, the opts do the same without changing the window's name.

```lua
-- Plain ImGui.Begin: use tags
ImGui.Begin("##drag-wui")                    -- ignored
ImGui.Begin("Depth Selection##wb-wui")       -- ignored, visible title kept

-- wu.Begin: opts do the same
wu.Begin("##drag", { ignored = true })
```

A tag counts anywhere in the name. Put it after a `##` and it never shows in the title.

Older names may still carry a `-wuo` tag. It does nothing and can stay or go.

## Close Button

Pass `true` (or a boolean variable) as `pOpen` to get a close button, the same as with `ImGui.Begin`.

```lua
local open = true

registerForEvent("onDraw", function()
    if not open then return end
    local visible
    open, visible = wu.Begin("Panel", open)
    if visible then
        ImGui.Text("Content")
    end
    wu.End()
end)
```

Mind the order: `open` comes first. Mix the two up and collapsing the window closes it.

Skip the whole `Begin`/`End` block while the window is closed, like the `return` above does. With `pOpen` false nothing is opened, so there's nothing for `wu.End` to close.

## Locking Windows

Ignoring a window from code also locks it in the window browser, so the player can't change its settings there:

```lua
wu.API.IgnoreWindow("##drag")            -- ignored + locked
wu.Begin("##drag", { ignored = true })   -- ignored + locked on first call
```

Locked windows show under "Locked" in the browser with every control greyed out. `ignored` also means WindowUtils doesn't manage or track the window at all.

To pin a window to a spot on screen instead, use [`wu.Windows.Lock`](windows#windowslockname-owner-rect).

## Relationship to Update()

`wu.Begin`/`wu.End` is the way to go and replaces manual `Update()` calls. If you're using the manual pattern, don't mix it with `wu.Begin` on the same window.

For the manual pattern and its rules, see the [Developer Guide](guide#quick-start).
