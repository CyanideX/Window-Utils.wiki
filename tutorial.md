# Tutorial

Step-by-step tutorials that spotlight your controls one at a time, dim the rest, and walk the player through your mod's UI.

The module is exposed as `wu.Tutorial`.

## Quick Start

```lua
local wu = GetMod("WindowUtils")
local tutorial = wu.Tutorial

-- 1. Add elementId to your controls
controls.SliderFloat(icon, "brightness", value, 0, 1, { elementId = "my_slider" })
controls.Button("Apply", "active", 0, 0, { elementId = "my_apply_btn" })

-- 2. Register a tutorial
tutorial.register({
    id = "my_intro",
    trigger = { type = "manual" },
    steps = {
        { target = "my_slider", text = "Drag this to adjust brightness.", title = "Brightness" },
        { target = "my_apply_btn", text = "Click Apply to save your changes.", title = "Apply" },
    },
})

-- 3. Start it
tutorial.start("my_intro")
```

WindowUtils does the rest: the dim, the spotlight, placing the popup, the Next and Back buttons, and remembering who's finished what.

## Scoped API

The easy way in. One `forMod` call gives you an object tied to your mod's own group:

```lua
local wu = GetMod("WindowUtils")
local tut = wu.Tutorial.forMod("MyMod")

-- Register (the group is filled in for you)
tut:register({
    id = "intro",
    steps = {
        { target = "my_btn", text = "Click here to get started." },
        { target = "my_slider", text = "Drag to adjust the value." },
    },
})

-- Start/stop
tut:start("intro")
tut:stop("intro")

-- Check state
tut:isActive("intro")
tut:isCompleted("intro")
tut:resetCompletion("intro")
tut:resetTrigger("intro")

-- Turn all of this mod's tutorials on or off
tut:isGroupEnabled()
tut:setGroupEnabled(false)
```

That's the whole scoped object: `register`, `start`, `stop`, `isActive`, `isCompleted`, `resetCompletion`, `resetTrigger`, `isGroupEnabled`, `setGroupEnabled`. Everything else is on `wu.Tutorial`.

How it works:
- `forMod("MyMod")` makes a group with the id `"mymod"` (lowercased)
- Anything you register through it goes in that group. `definition.group` gets overwritten
- WindowUtils' settings don't list other mods' groups, so if players should be able to turn your tutorials off, give them a toggle that calls `setGroupEnabled`
- Calling `forMod` again with the same name gives you the same object
- An empty or non-string name returns `nil`

### Declaring your mod's windows

`forMod` takes an optional second argument with the window names your mod owns:

```lua
local tut = wu.Tutorial.forMod("MyMod", { windows = { "My Mod##MyMod" } })
```

`opts.windows` is a table of window names. It's used for three things: the focus check on automatic triggers, spotting when your windows are hidden off screen, and telling the window hider to leave them alone. Pass `windows` on a later `forMod` call to change the list.

Use the names you pass to `wu.Begin`. Focus is only seen on windows WindowUtils manages, so a window drawn with plain `ImGui.Begin`, or one marked ignored, never counts as focused, and automatic triggers for that group never fire (see [Triggers](#triggers)).

## Adding elementId to Controls

Any WindowUtils control that takes an `opts` table takes an `elementId`:

```lua
-- Buttons
controls.Button("Label", "style", width, height, { elementId = "my_btn" })
controls.HoldButton("id", "Label", { elementId = "my_hold" })

-- Sliders and Drags
controls.SliderFloat(icon, "id", value, min, max, { elementId = "my_slider" })
controls.SliderInt(icon, "id", value, min, max, { elementId = "my_int_slider" })
controls.DragFloat(icon, "id", value, min, max, { elementId = "my_drag" })

-- Inputs and Toggles
controls.Checkbox("Label", value, { elementId = "my_check" })
controls.Combo(icon, "id", index, items, { elementId = "my_combo" })
controls.InputText(icon, "id", text, { elementId = "my_input" })

-- Panels (spotlights the whole panel)
controls.Panel("panel_id", contentFn, { elementId = "my_panel" })

-- Button Rows
controls.ButtonRow(defs, { elementId = "my_row" })
controls.ButtonRow({
    { label = "Save", elementId = "save_btn", onClick = fn },
    { label = "Load", elementId = "load_btn", onClick = fn },
})
```

Keep each `elementId` unique within your mod. It's how the tutorial finds the control on screen.

For a plain ImGui item, call `wu.ReportBounds(elementId)` straight after it:

```lua
ImGui.Button("Do the thing")
wu.ReportBounds("my_imgui_btn")
```

It only does real work when the current step points at that id, or when a `buttonClick` trigger is waiting on it, so it's fine to call every frame.

## Tutorial Definition

```lua
{
    id = "unique_string_id",         -- Required: unique identifier
    steps = { ... },                 -- Required unless welcomeStep is set
    title = "Display Name",          -- Optional: shown on the Continue button
    group = "my_group",              -- Optional: group it belongs to
    window = "Window Name##ID",      -- Optional: window holding the step targets
    category = 1,                    -- Optional: default category for every step
    next = "next_tutorial_id",       -- Optional: offered on the last step
    trigger = { type = "manual" },   -- Optional: what starts it
    keepWindows = { "Other##Mod" },  -- Optional: windows the hider must not hide
    welcomeStep = {                  -- Optional: intro shown before steps[1]
        title = "Welcome Title",     --   Optional: header
        text = "Welcome text.",      --   Required: non-empty string
        category = 1,                --   Optional: fires the category callback like a step
    },
    fadeInDuration = 0.3,            -- Optional: dim fade-in seconds
    fadeOutDuration = 0.2,           -- Optional: dim fade-out seconds
    onStepEnter = function(step, i)  -- Optional: runs as each step starts
        -- Set things up for the step
    end,
}
```

`register` returns false and refuses the tutorial when:
- `id` is missing or not a string
- there are no `steps` and no `welcomeStep` (either one alone is enough)
- a step has missing or empty `text`
- `welcomeStep` isn't a table, or its `text` is missing or empty
- `keepWindows` isn't a table of strings

The same target twice in one tutorial is allowed. Registering an id that already exists replaces it. With WindowUtils' Debug Output on, each of these prints a line to the CET console.

## Step Definition

```lua
{
    target = "elementId_string", -- Optional: control to spotlight (leave out for no spotlight)
    text = "Explanation text.",   -- Required: the popup text
    title = "Step Title",         -- Optional: bold header in the popup
    tab = {                       -- Optional: switch tabs before showing the step
        barId = "##tab_bar_id",
        index = 2,               -- 1-based tab index
    },
    category = 1,                -- Optional: switch category (beats the definition's)
}
```

A step with no `target` has no spotlight and no cutout in the dim. Its popup sits in the middle of the last window a target was found in, or the middle of the screen if there wasn't one yet. Good for a bit of context between steps.

The popup goes to the right of the target, else below, left or above, wherever it fits. If it fits nowhere, it's kept on screen and can cover part of the target. While a [modal](modal) is up, the popup and spotlight wait for it to close.

If a step's target hasn't shown up after 30 frames, a warning goes to the CET console (with Debug Output on). That's usually a typo in the `elementId`, or the control's on a tab or in a window that isn't open.

### Welcome Step

An intro step with no spotlight, shown before the regular steps. Set it with `welcomeStep`:

```lua
tutorial.register({
    id = "my_tutorial",
    welcomeStep = {
        title = "Getting Started",
        text = "This tutorial will walk you through the main controls. Click Start to begin.",
        category = "controls",
    },
    steps = {
        { target = "main_slider", text = "Drag this slider." },
        { target = "apply_btn", text = "Click Apply." },
    },
})
```

- It's separate from `steps`, so you can add one to an existing tutorial without renumbering anything
- `text` is required. `title` and `category` are optional
- It counts as step 0, so `getCurrentStep` returns 0 while it's up
- `onStepEnter` doesn't run for it
- When the tutorial starts on it, the popup is in the middle of the screen
- Buttons are **Skip** (hold to skip) and **Start**. With no `steps`, **Start** becomes **Close**, which finishes the tutorial
- `goToStep(tutorialId, 0)` goes back to it

### Navigation buttons

| Step | Buttons |
|------|---------|
| Welcome | Skip, Start (or Close) |
| First | Skip, Next |
| Middle | Skip, Back, Next |
| Last | Back, Finish |
| Only step | Finish |

Skip needs a half-second hold, so it can't be hit by accident. Skip and Finish both mark the tutorial completed.

---

## Features

### Triggers

A tutorial can start itself when the player does something:

```lua
-- Manual only (default): call tutorial.start() yourself
trigger = { type = "manual" }

-- First time the player switches to tab 2 of this tab bar (once ever)
trigger = { type = "firstTabVisit", target = "##tab_bar_id", tabIndex = 2 }

-- First time the control with this elementId is clicked (once ever)
trigger = { type = "buttonClick", target = "settings_btn" }

-- Every time the player switches to tab 2, until the tutorial's completed
trigger = { type = "onVisible", target = "##tab_bar_id", tabIndex = 2 }

-- Every time the group's windows get focus, until the tutorial's completed
trigger = { type = "onFocus" }
```

The tab triggers watch WindowUtils' own [tabs](tabs). `target` is the id you pass to `tabs.bar` or `tabs.vertical`, and they fire when that bar switches to the tab, whether the player clicked it or your code called `tabs.select`.

`firstTabVisit` and `buttonClick` fire once. That's saved, so they don't fire again next session, even if the player closed the overlay halfway through. `resetTrigger(id)` lets them fire again.

`onVisible` and `onFocus` don't use up anything, so they keep firing until the tutorial is completed. Cancel it by closing the overlay and it comes back next time.

`onFocus` fires when the group's windows go from unfocused to focused. It needs `definition.group` (the scoped API sets it) and the group's windows from `forMod(..., { windows = ... })`. Without both it never fires.

Every automatic trigger also has to get past these checks before it starts anything:
- no other tutorial is running
- it hasn't fired before (for the fire-once kinds) and isn't completed
- its group is on
- the group's windows have focus

That last one applies to `buttonClick` and `firstTabVisit` too. A group with no declared windows always passes it. Right after the overlay opens, groups with windows are held back until those windows lose focus once, so nothing fires off ImGui's own focus on open.

### Groups

Groups turn sets of tutorials on and off together:

```lua
tutorial.registerGroup("my_mod", { enabled = true })

tutorial.register({
    id = "my_intro",
    group = "my_mod",
    steps = { ... },
})

tutorial.setGroupEnabled("my_mod", false)  -- turns off every "my_mod" tutorial
tutorial.isGroupEnabled("my_mod")          -- false
```

How groups behave:
- Group ids ignore case everywhere, so `"MyMod"` and the `"mymod"` that `forMod` makes are the same group
- `tutorial.start()` returns false for a tutorial in a turned-off group
- Automatic triggers skip them too
- Turning a group off doesn't touch completion
- A group nobody registered counts as on
- On/off is saved in `data/tutorials.json`
- `registerGroup` keeps the saved state if there is one, so it won't undo the player's choice

### Category Auto-Switching

A step can carry a `category` to flip your sidebar or nav to the right page. Register a callback that does the switch:

```lua
tutorial.setCategoryCallback(function(category)
    myUi.selectedSection = category
end, "MyMod")
```

Always pass your group. Without one, the callback is the fallback for every mod's tutorials that don't have their own, so another mod's tutorial would switch your pages. There's only one fallback, and the last mod to set it wins.

The category for a step is `step.category or definition.category`. Nothing fires when that's nil, or when it's the same as the last one fired. That memory is cleared when a tutorial starts or ends, so running a tutorial again fires its first category again.

```lua
-- Definition-level: every step uses this category
tutorial.register({
    id = "my_section_tutorial",
    category = 2,
    steps = {
        { target = "ctrl_a", text = "First control." },
        { target = "ctrl_b", text = "Second control." },
    },
})

-- Step-level: for tutorials that move between categories
tutorial.register({
    id = "my_welcome",
    steps = {
        { target = "nav_btn", text = "Sidebar.", category = 1 },
        { target = "grid_ctrl", text = "Grid section.", category = 2 },
    },
})
```

### Cross-Tab Steps

Steps can point at controls on other tabs, and the tutorial switches for you. This needs WindowUtils' [tabs](tabs), and `barId` is the tab bar's id:

```lua
steps = {
    { target = "slider_on_tab1", text = "This is on tab 1." },
    { target = "button_on_tab2", text = "Switched to tab 2 for you.",
      tab = { barId = "##my_tabs", index = 2 } },
}
```

The switch lands next frame, so the spotlight follows a frame later.

### onStepEnter Callback

`onStepEnter` runs whenever a step starts: the first step on start, Next, Back and `goToStep`. Use it for anything categories and tabs don't cover:

```lua
tutorial.register({
    id = "my_tutorial",
    onStepEnter = function(step, stepIndex)
        -- Get the UI ready for this step
    end,
    steps = { ... },
})
```

An error in it is caught and printed to the CET console, and the tutorial carries on.

It gets the step table and its 1-based index. Extra fields you put on a step are passed through untouched, so you can stash your own data there. It doesn't run for the welcome step.

### Auto-Scroll

If a step's target is scrolled out of view, it's scrolled to the middle of its window. Moving to a step with Next, Back or `goToStep` does that too, even when it's already visible.

### Tutorial Chaining

A tutorial can point at the next one. On its last step, a "Continue to X" button shows under the nav buttons.

```lua
tutorial.register({
    id = "intro",
    title = "Introduction",
    next = "advanced",
    steps = { ... },
})

tutorial.register({
    id = "advanced",
    title = "Advanced",
    steps = { ... },
})
```

The button says "Continue to" plus the next tutorial's `title`, or its id if it has none. It only shows when:
- this is the last step (or the welcome step of a tutorial with no steps)
- the `next` tutorial is registered
- the `next` tutorial isn't completed
- the `next` tutorial's group is on

Clicking it marks this tutorial completed and starts the next one straight away, with no fade in between.

### Window Hider

While a tutorial runs, other CET windows can be moved out of the way so the player only sees what's being explained. They go back where they were when the tutorial ends.

- It's the **Hide Windows During Tutorials** option under Experimental (`tutorialHideWindows`, off by default)
- It needs WindowUtilsNative, which comes with WindowUtils and needs RED4ext. Without it the option isn't shown and nothing is hidden
- Never hidden: the current step's window, the tutorial's own `window`, your mod's windows when you declared them with `forMod("MyMod", { windows = ... })`, anything in the definition's `keepWindows`, CET's toasts, ImGui's Debug window, and ignored windows (other mods' chrome, like Window Switcher's taskbar)
- WindowUtils' own windows follow the same rule. During its settings tutorials the Window Browser and Performance window hide, and the browser's own tutorial keeps the browser
- A window another mod hid with [`wu.Windows.Hide`](windows) stays hidden when the tutorial ends
- Windows already mostly off screen are left alone: parked at 9000 or more, or less than a quarter visible
- Windows drawn with `wu.Begin` move on their own next frame. Every other window is moved by name without being opened, so nothing blinks
- Everything comes back once the tutorial finishes fading out, whether it ended, was skipped or the overlay was closed, and when a "Continue to" tutorial fails to start

Names are matched by "###id" too, so `keepWindows = { "###mywin" }` covers a window titled "Anything###mywin".

With WindowUtilsNative's live reader on, the hider works from where windows are right now. If the reader is off (it can't read CET's windows, usually after a CET update), positions come from CET's `layout.ini`, which ImGui saves a few seconds after a window moves. So a window you moved just before the tutorial started can be missed, or come back where it was a few seconds earlier.

The hider also helps the current step's window: if it's collapsed it gets expanded, and if it's mostly off screen it gets moved back into view. It stops doing either once the player collapses or moves that window again.

#### If the game closes mid-tutorial

What was hidden is written to `data/hider_recovery.json` before anything moves. On the next overlay open, those windows are put back:

- A window that isn't back yet gets moved again about once a second until the window list shows it on screen. That covers a mod that doesn't open its window right away.
- The file is only deleted once every window is back.
- A window that still hasn't turned up after 3 sessions is dropped, so an uninstalled mod doesn't keep the file around forever.

### Window Visibility

When a tutorial has a `window`, `tutorial.start()` checks where WindowUtils last saw it. If less than a quarter of it is on screen (another mod shoved it away, it's half off an edge), it's moved to the middle of the screen, expanded and focused before the tutorial begins.

This only works for windows drawn with `wu.Begin`, and only once the window has drawn this session. Use the same name you pass to `wu.Begin`. Other windows are left where they are.

```lua
tutorial.register({
    id = "browser_intro",
    group = "mymod",
    window = "My Browser##MyMod",  -- pulled on screen when the tutorial starts
    steps = {
        { target = "browser_search", text = "Search here." },
    },
})
```

Set `window` when the steps live in a different window from the group's main one. If they're in the same window, you don't need it.

### Offscreen Detection

With WindowUtilsNative installed, a tutorial won't start while all of its group's windows are hidden: parked at 9000 or more (where Window Switcher and `wu.Windows.Hide` put them). A window the list can't find doesn't count as hidden.

A running tutorial checks the same thing every frame. If the group's windows get hidden partway through, it fades out without being marked completed, and its trigger is cleared so it can fire again once the windows are back.

### Completion and Persistence

- A tutorial is marked completed when the player finishes it or skips it
- Closing the CET overlay cancels it and leaves it not completed
- Completion is saved in `data/tutorials.json`
- `isCompleted(id)` checks it, `resetCompletion(id)` clears it
- Handy for showing a "Start Tutorial" button only until it's done

---

## API Reference

### Registration

| Function | Returns | Description |
|----------|---------|-------------|
| `register(definition)` | `boolean` | Register a tutorial |
| `unregister(tutorialId)` | - | Remove one |
| `forMod(modName, opts?)` | `table\|nil` | Get or create your mod's scoped object (`opts.windows`) |

### Lifecycle

| Function | Returns | Description |
|----------|---------|-------------|
| `start(tutorialId)` | `boolean` | Start a tutorial |
| `stop(tutorialId)` | - | Fade it out and mark it completed |
| `goToStep(tutorialId, index)` | - | Jump to a step. 0 is the welcome step when there is one, steps are 1-based |

`start` returns false when another tutorial is running, the id isn't registered, its group is off, or its group's windows are all hidden. Otherwise it returns true, even if none of your windows are open.

`stop` only acts on the tutorial you name, and does nothing if it's already fading out. It marks the tutorial completed even if the player didn't finish it.

`goToStep` does nothing unless that tutorial is the one running, and not already fading out. An index out of range is pulled back to `0..#steps` with a welcome step, or `1..#steps` without.

### Queries

| Function | Returns | Description |
|----------|---------|-------------|
| `isActive(tutorialId)` | `boolean` | That tutorial is running |
| `isAnyActive()` | `boolean` | Any tutorial is running, fade-out included |
| `isAnyPresenting()` | `boolean` | A tutorial is running and not fading out |
| `getCurrentStep(tutorialId)` | `number\|nil` | Current step (0 on the welcome step), nil if not running |
| `isCompleted(tutorialId)` | `boolean` | Completed (saved between sessions) |
| `isWindowFocused(groupId)` | `boolean` | The focus check for a group. True for a group with no declared windows, false while the overlay is closed |

### Completion

| Function | Returns | Description |
|----------|---------|-------------|
| `resetCompletion(tutorialId)` | - | Clear completed |
| `resetTrigger(tutorialId)` | - | Let a fire-once trigger fire again |
| `resetGroup(groupId)` | - | Clear completed and triggers for every tutorial in a group |
| `resetAll()` | - | Clear completed and triggers for everything |

### Groups

| Function | Returns | Description |
|----------|---------|-------------|
| `registerGroup(groupId, opts?)` | `boolean` | Register a group (`opts.enabled`, default true) |
| `isGroupEnabled(groupId)` | `boolean` | True for groups nobody registered |
| `setGroupEnabled(groupId, enabled)` | - | Turn it on or off (saved) |
| `getGroups()` | `table` | Group id (lowercase) to on/off. A fresh table, fine to keep |

### Callbacks

| Function | Description |
|----------|-------------|
| `setCategoryCallback(fn, groupId?)` | Category switch callback, for one group or the fallback |
| `setHider(hiderModule)` | Internal, WindowUtils sets it at init |
| `reportWindowFocused(name)` | Internal, WindowUtils calls it for its managed windows |

### Settings

| Function | Returns | Description |
|----------|---------|-------------|
| `getSettings()` | `table` | Current look settings |
| `setSetting(key, value)` | - | Change one |

> **`getSettings()` hands back the same table every call**, refilled from the live settings each time. Read from it right away and don't keep it or write to it. Writes don't save and get overwritten next call, and `dimColor` in it is the live color table, so changing that changes the setting without saving it. Use `setSetting(key, value)`, which saves. Unknown keys are ignored.

There's one set for everyone, so changing them changes every mod's tutorials, WindowUtils' own included.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| spotlightRounding | number | -1 | Outline corner rounding. Negative follows the UI's frame rounding |
| dimOpacity | number | 0.55 | Dim opacity |
| dimColor | {r,g,b} | {0.122, 0.122, 0.122} | Dim color |
| blurEnabled | boolean | true | Blur the game during tutorials. Does nothing until blur is available, see `API.IsBlurAvailable()` on the [API](api) page |
| strokeMin | number | 1 | Thinnest outline |
| strokeMax | number | 3 | Thickest outline |
| pulseSpeed | number | 4.0 | Pulse speed (radians per second) |
| pulseEasing | string | "easeInOut" | Pulse curve: linear, easeIn, easeOut, easeInOut, bounce |

Those eight are all of them. The other tutorial options are the player's, set in WindowUtils' settings, and you can't reach them here:
- **Tutorial Max Width** (`tutorialMaxWidthPct`, 15): popup text wraps at this percentage of screen width
- **Focus Tutorial Elements** (`tutorialFocusElements`, off): normally the dim sits behind every window, so only the game is darkened. With this on, it's drawn over everything except the spotlight and the popup
- **Hide Windows During Tutorials** (`tutorialHideWindows`, off): see [Window Hider](#window-hider)

Settings save to `data/settings.json`.

```lua
-- Building a settings UI for the tutorial look
local ts = tutorial.getSettings()

local newOpacity = controls.SliderFloat(icon, "tut_opacity", ts.dimOpacity, 0, 1, {
    tooltip = "Dim background opacity",
    default = 0.55,
})
if newOpacity ~= ts.dimOpacity then
    tutorial.setSetting("dimOpacity", newOpacity)
end
```

---

## Complete Example

```lua
local wu = GetMod("WindowUtils")
local tut = wu.Tutorial.forMod("MyMod")
local controls = wu.Controls

-- Register tutorials (they go in the "mymod" group)
tut:register({
    id = "my_mod_intro",
    trigger = { type = "manual" },
    steps = {
        { target = "preset_combo", text = "Choose a preset to get started.", title = "Presets" },
        { target = "intensity_slider", text = "Fine-tune the effect intensity." },
        { target = "apply_btn", text = "Apply saves your changes to disk.", title = "Save" },
    },
})

-- In your draw function
controls.Combo(icon, "preset", idx, presets, { elementId = "preset_combo" })
controls.SliderFloat(icon, "intensity", val, 0, 1, { elementId = "intensity_slider" })
controls.Button("Apply", "active", -1, 0, { elementId = "apply_btn" })

-- Show Tutorials toggle (turns the "mymod" group on and off)
local tutEnabled = tut:isGroupEnabled()
local newEnabled, changed = controls.Checkbox("Show Tutorials", tutEnabled)
if changed then
    tut:setGroupEnabled(newEnabled)
end

-- Start button, only until it's done and only while tutorials are on
if not tut:isCompleted("my_mod_intro") and tut:isGroupEnabled() then
    if controls.Button("Tutorial", "inactive") then
        tut:start("my_mod_intro")
    end
end
```
