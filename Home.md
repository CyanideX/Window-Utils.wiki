# WindowUtils

ImGui window management for Cyber Engine Tweaks mods: grid snapping, snap animations, windows that keep their size through a collapse, a library of styled controls, and one settings window that drives all of it.

<img alt="WUBanner" src="https://github.com/user-attachments/assets/543f2fb4-c865-4031-b75e-c897fdacca5b" />

## Features

- **Grid Snapping** - Windows snap to a grid when you let go of them
- **Snap Animations** - Linear, easeIn, easeOut, easeInOut or bounce
- **Collapse-Safe Sizing** - Windows open back up at the size they had before you collapsed them
- **Expand Panels** - Toggle panels that grow and shrink the window, with three size modes
- **Controls Library** - Styled buttons, sliders, drags, checkboxes, combos, color pickers, search, tabs, modals, notifications, drag-drop, lists, a seek bar and a graph that stacks on it
- **Master Settings GUI** - One settings window for every mod that uses WindowUtils
- **Window Browser** - Browse, search, ignore and hide every CET window WindowUtils can see
- **Performance Window** - What each window, scope and counter costs per frame, plus game frame times and memory
- **Per-Window Configuration** - Different grid, animation or easing settings for one window
- **Tutorial System** - Step-by-step tutorials with a spotlight and saved progress
- **Override All Windows** - Grid snap every CET window, not just your own. WindowUtilsNative reads them straight from ImGui, so nothing flickers ([guide](guide#override-all-windows))
- **CET Overrides** - Turn docking off, hide or restyle CET's top bar, and close the overlay with Escape ([guide](guide#cet-settings))
- **WindowUtilsNative** - A small RED4ext plugin that ships with WindowUtils: the window list, a microsecond clock, game frame times and memory ([native](native))

## Installation

Extract the archive into the game folder. Two things land:

- `bin/x64/plugins/cyber_engine_tweaks/mods/WindowUtils/` - the mod itself
- `red4ext/plugins/WindowUtils/WindowUtilsNative.dll` - the native plugin, which needs [RED4ext](https://github.com/WopsS/RED4ext)

The settings window shows up when the CET overlay opens.

WindowUtils works without RED4ext. Your windows still snap, animate and use every control. What you lose is anything that has to see other mods' windows: Override All Windows, the Window Browser, hiding windows during tutorials and the `wu.Windows` list. The Performance window also drops to CET's millisecond clock and has no game frame times or memory.

## Quick Start

Swap `ImGui.Begin`/`ImGui.End` for `wu.Begin`/`wu.End`. That's it.

```lua
local wu = nil

registerForEvent("onInit", function()
    wu = GetMod("WindowUtils") or ImGui
end)

registerForEvent("onDraw", function()
    if wu.Begin("My Window") then
        ImGui.Text("Content here")
    end
    wu.End()
end)
```

`wu.Begin` registers the window, snaps it, animates it and tracks its collapsed size. There's no separate `Update()` call.

### Optional Dependency

The `or ImGui` fallback keeps your mod working when WindowUtils isn't installed: `wu.Begin` and `wu.End` just become `ImGui.Begin` and `ImGui.End`.

### Options Table

Pass an opts table as the last argument:

```lua
-- Skip grid management while docked (e.g. a full-width bottom panel)
wu.Begin("Timeline", true, flags, { skip = isDocked })

-- Never manage this window
wu.Begin("##overlay", { ignored = true })
```

| Option | Type | Description |
|--------|------|-------------|
| `skip` | boolean | Skip snapping this frame, window stays registered. Only the literal `true` skips |
| `ignored` | boolean | Ignore and lock the window for good. Read on the first call, saved to `windows.json` |
| `size` | `{w, h}` | Size the first time the window ever opens. After that the saved or dragged size wins |
| `cacheKey` | string | Name splitters and toggles inside save under, so a renamed or translated title keeps its layout |

### Locking Windows

Ignoring a window also locks it in the Window Browser, so players can't change it there:

```lua
wu.API.IgnoreWindow("##drag")           -- ignored + locked
wu.Begin("##drag", { ignored = true })  -- ignored + locked on first call
```

Locked windows show under "Locked" in the browser with every control greyed out. To pin a window to a spot on screen instead, use `wu.Windows.Lock` ([windows](windows)).

### Window Tags

Put a tag anywhere in a window's name to change how WindowUtils treats it. Works with `wu.Begin` and plain `ImGui.Begin`, inside ImGui's `##` ID part too.

| Tag | Effect |
|-----|--------|
| `-wui` | Ignored: never managed, listed under Locked in the browser |

```lua
-- Ignored utility overlay
ImGui.Begin("##drag-wui")

-- Ignored with a visible title
ImGui.Begin("Depth Selection##wb-wui")
```

See [begin](begin#window-tags) for details.

### Manual Control (Advanced)

If you want size constraints or per-call `Update` options, use the long form. `Update` goes after your content, right before `End`:

```lua
local wu = GetMod("WindowUtils")

wu.SetConstraints(200, 150, 600, 800, "My Window")

if ImGui.Begin("My Window") then
    ImGui.Text("Content here")
end
wu.Update("My Window")
ImGui.End()
```

The [guide](guide#manual-update) covers why the order matters.

## Public API

### Core Window Management

| Function | Description |
|----------|-------------|
| `wu.Begin(name, ...)` | `ImGui.Begin` with grid management |
| `wu.End()` | `ImGui.End` to match |
| `wu.Update(name, opts?)` | Manual snap, animation and drag handling for one window |
| `wu.SetConstraints(minW, minH, maxW, maxH, name?)` | Size limits, grid-aligned |
| `wu.SetConstraintsPct(minW%, minH%, maxW%, maxH%, name?)` | Size limits as a percent of the display |
| `wu.SnapToGrid(value, name?)` | Nearest grid point |
| `wu.GridAlignMin(value, name?)` | Lowest value that still snaps up to a grid point |
| `wu.GridAlignMax(value, name?)` | Highest value that still snaps down to a grid point |
| `wu.Lerp(a, b, t)` | Linear interpolation |
| `wu.ApplyEasing(t, name?)` | `t` through the window's easing function |

### State Queries

| Function | Description |
|----------|-------------|
| `wu.IsAnimating(name)` | Snap animation playing |
| `wu.GetExpandedSize(name)` | Remembered open size, or nil |
| `wu.CompleteAnimation(name)` | Jump to the end of the snap |
| `wu.ResetWindow(name)` | Forget everything about the window |
| `wu.InvalidateGridCache(name?)` | Drop cached grid sizes |
| `wu.isShowcaseOpen()` | Showcase test window turned on |
| `wu.isDevToolsOpen()` | Style editor turned on |

### Constraint Animations

| Function | Description |
|----------|-------------|
| `wu.AnimateConstraint(name, prop, target, opts?)` | Start a constraint transition |
| `wu.UpdateConstraint(prop, normal, expanded, isExpanded)` | Current value, call every frame |
| `wu.IsConstraintAnimating(prop)` | That property is moving |
| `wu.IsAnyConstraintAnimating()` | Any property is moving |
| `wu.IsWindowConstraintAnimating(name)` | Any of the window's properties is moving |

### Configuration

| Function | Description |
|----------|-------------|
| `wu.SetDefaults(config)` | Change the defaults |
| `wu.SetWindowConfig(name, config)` | Settings for one window |
| `wu.ClearWindowConfig(name)` | Drop that window's settings |
| `wu.GetConfig(name, key)` | The value the window actually uses |

**Priority chain:** Master Override > Per-Window Config > Defaults. Master Override is off until the player turns it on in the settings window, so your own per-window settings apply until then.

### Sub-Modules

| Module | Description | Docs |
|--------|-------------|------|
| `wu.API` | Settings, ignore list, drag-end callback, other mods' window state | [api](api) |
| `wu.Begin` / `wu.End` | Drop-in Begin/End with registration, grid snap and collapse tracking | [begin](begin) |
| `wu.Controls` | Styled controls (buttons, sliders, drags, inputs, layout) | [controls](controls/controls) |
| `wu.Styles` | ImGui style push/pop helpers | [styles](styles) |
| `wu.Tooltips` | Tooltip helpers | [tooltips](tooltips) |
| `wu.Utils` | Shared helpers (truncation, color conversion, key state) | [utils](utils) |
| `wu.Splitter` | Draggable panel dividers (2-panel, multi, toggle) | [splitter](splitter/splitter) |
| `wu.Expand` | Window resizing for toggle panels | [expand](expand) |
| `wu.Tabs` | Styled tab bars with badges, and vertical icon tabs for narrow panels | [tabs](tabs) |
| `wu.DragDrop` | Drag and drop helpers | [dragdrop](dragdrop) |
| `wu.Notify` | Toast notifications | [notifications](notifications) |
| `wu.Search` | Multi-word search state | [search](search) |
| `wu.Modal` | Centered popup dialogs | [modal](modal) |
| `wu.Lists` | Scrollable lists with drag reorder and content between rows | [lists](lists) |
| `wu.Popout` | Panels that pop out into their own window and remember it | [popout](popout) |
| `wu.IconBrowser` | Icon glyph browser | [iconbrowser](iconbrowser) |
| `wu.Tutorial` | Step-by-step tutorials | [tutorial](tutorial) |
| `wu.Hint` | Pulsing element hints | [hint](hint) |
| `wu.Profiler` | Frame costs per window and scope, counters, the Performance window | [profiler](profiler) |
| `wu.Native` | WindowUtilsNative's clock, game frame times and memory | [native](native) |
| `wu.Windows` | Every CET window WindowUtils can see, and shared hide, lock and place | [windows](windows) |
| `wu.CET` | Open and close CET's own windows, and its top bar | [cet](cet) |

### Other Exports

| Name | Description |
|------|-------------|
| `wu.ReportBounds(elementId, padRight?)` | Report an element's screen rect for tutorial spotlights and hints. Does nothing unless a tutorial step or hint points at that id, or a click target is waiting on it |
| `wu.NAME`, `wu.ICON`, `wu.VERSION` | Display name, icon glyph and version string |
| `wu.runtimeData` | `{ cetOpen = boolean }`, flips when the overlay opens and closes |

## Configuration Keys

The keys `SetDefaults`, `SetWindowConfig` and `GetConfig` work with:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| gridUnits | number | 2 | Grid size, in 20px units |
| gridEnabled | boolean | true | Grid snapping on |
| snapCollapsed | boolean | true | Snap collapsed windows too |
| animationEnabled | boolean | true | Animate the snap |
| animationDuration | number | 0.2 | Animation length in seconds |
| easeFunction | string | "easeOut" | Easing function name |

## Structure

```
WindowUtils/
├── init.lua              # Entry point and public API
├── data/                 # Written at runtime
│   ├── settings.json     # Master settings
│   ├── windows.json      # Hidden, ignored and locked windows
│   ├── window_cache.json # Remembered window sizes
│   └── cache/            # Splitter and toggle state, one file per mod
├── core/
│   ├── core.lua          # Window state, grid snap, animations, constraints
│   ├── settings.lua      # Configuration and saving
│   ├── override.lua      # Override All Windows
│   ├── override/         # Its drag and snap tracking, and the fallback for when the live reader is off
│   ├── placement.lua     # Hide, lock and place for wu.Windows and the API
│   ├── parking.lua       # Where hidden windows go (10000, 10000), and what counts as hidden
│   ├── windowkey.lua     # "Title###id" windows go by "###id"
│   ├── effects.lua       # Dim, grid overlay, blur
│   ├── discovery.lua     # Window list from WindowUtilsNative
│   ├── native.lua        # wu.Native
│   ├── bounds.lua        # UI element bounds tracking
│   └── framecontext.lua  # Per-frame timing
├── modules/
│   ├── begin.lua         # Begin/End wrapper (registration, update, ignore)
│   ├── controls/         # Control sub-modules (buttons, sliders, drags, etc.)
│   ├── splitter/         # Splitter sub-modules (core, split, toggle)
│   ├── expand.lua        # Expand panel window resizing
│   ├── styles.lua        # ImGui style helpers
│   ├── tooltips.lua      # Tooltip helpers
│   ├── tabs.lua          # Tab bars
│   ├── modal.lua         # Modal dialogs
│   ├── notifications.lua # Toast notifications
│   ├── search.lua        # Search state
│   ├── tutorial.lua      # Tutorial engine
│   ├── hint.lua          # Element hints
│   ├── hider.lua         # Hides other windows during tutorials
│   ├── profiler.lua      # wu.Profiler
│   ├── windows.lua       # wu.Windows
│   └── ...               # Other modules
└── ui/
    ├── ui.lua            # Settings window
    ├── uidefs.lua        # Setting labels and tooltips
    ├── browser.lua       # Window browser
    ├── profilerwindow.lua # Performance window
    └── iconwindow.lua    # Icon browser window
```

The native plugin lives outside the mod folder, at `red4ext/plugins/WindowUtils/WindowUtilsNative.dll`.

## Optional Dependencies

- **RED4ext** - Loads WindowUtilsNative, which comes with WindowUtils. It gives Override All Windows, the Window Browser, tutorial window hiding and `wu.Windows` their window list, and the Performance window its microsecond clock, game frame times and memory. See [native](native)

The blur settings are there, but blur itself isn't available yet. `wu.API.IsBlurAvailable()` says when it is ([api](api)).

## License

Copyright (c) 2026 CyanideX
https://next.nexusmods.com/profile/theCyanideX/mods
