---
name: device-simulator-lua
description: Control the Studio Device Simulator to test UI across device form factors and to simulate a device's graphics quality and memory. Use when switching devices, testing orientations, running multi-device comparisons, verifying UI layout, or checking how a place looks and streams on a low-end or low-memory device (graphics quality, device RAM, streaming) via MCP tools (execute_luau + screen_capture).
---

# Device Simulator Skill

## When to Use

- User asks to test UI on a device, switch devices, change orientation, compare devices, or verify layout
- User asks how the place looks or streams on a low-end / low-memory device, or wants to set graphics quality or simulate a device's RAM
- Keywords: `device simulator`, `emulate`, `iPhone`, `iPad`, `Xbox`, `Quest`, `mobile`, `portrait`, `landscape`, `StudioDeviceSimulatorService`, `Performance Simulator`, `graphics quality`, `QualityLevel`, `memory`, `RAM`, `low-end device`, `streaming`

## Tips

- **Start with `/device-test` on iPhone** to get a quick first look, then expand to `/device-compare` if you need multi-device coverage.
- **Portrait is where bugs hide** — most UI is built landscape-first. Run `/device-orientation` to catch portrait-specific issues.
- **Play mode shows the real UI** — many places create UI dynamically at runtime. If `/device-test` in Edit mode shows almost nothing, use `/device-playtest` to see the actual in-game layout.
- **Memory only shows up in Play on a StreamingEnabled place** — it limits how much content streaming keeps, nothing else. Use `/device-performance` and measure it on the Client.

## Commands

| Command | Use when |
|---------|----------|
| `/device-test` | Test UI on a single device |
| `/device-compare` | Compare UI across multiple devices side by side |
| `/device-orientation` | Test portrait vs landscape |
| `/device-playtest` | Test in-game UI with Play mode |
| `/device-performance` | Simulate a device's graphics quality and memory, and measure what streams in during Play |

---

## How It Works

The agent uses three MCP tools in sequence:

1. **`execute_luau`** — call DeviceSimulatorService API (switch device, orientation, resolution, performance)
2. **`screen_capture`** — take screenshot, analyze with vision to find UI issues
3. **`get_console_output`** — check for runtime errors/warnings

Screenshots are the primary verification method. The agent looks at them and reports what it sees — clipping, overlap, truncated text, missing elements.

**Datamodels:** every `execute_luau` call takes a `datamodel_type`.
- **Not playing:** `"Edit"`. StarterGui is here; there is no `PlayerGui`.
- **During a playtest:** the Edit datamodel is not available. Use **`"Client"`** for what the player sees — `Players.LocalPlayer.PlayerGui`, live `AbsolutePosition`/`AbsoluteSize`, streaming stats. Use `"Server"` only for server-side inspection: **all StudioDeviceSimulatorService setters error there.**

**Multi-Studio:** If multiple instances are open, call `list_roblox_studios` + `set_active_studio` once at the start.

### Step 0: Determine what to test

Run the StarterGui tree crawl to understand the UI structure. Then decide whether to proceed or ask:

**Just proceed (don't ask) when:**
- The user already specified what to test ("test my HUD", "check the leaderboard")
- There's only one ScreenGui (nothing ambiguous)
- The viewport already has visible UI — take the screenshot and analyze it

**Ask the user when:**
- StarterGui is empty or all UI is Visible=false — a screenshot would show an empty scene, which is useless. Say: "Your UI appears to be runtime-created. I'll need play mode — which screen should I test (HUD, menu, lobby)?"
- There are clearly multiple distinct pages (e.g., MenuGui + GameplayGui + ShopGui) AND the user just said "test my UI" without specifying which one

The goal is to minimize round-trips. Most of the time, the user wants to see whatever is currently on screen across different devices — just do it.

### Step 1: Read game settings

Before any device switching or testing, run this via `execute_luau`:

```lua
local sg = game:GetService("StarterGui")
local results = {}
table.insert(results, "game.Name: " .. game.Name)
table.insert(results, "ScreenOrientation: " .. tostring(sg.ScreenOrientation))

for _, child in sg:GetChildren() do
    if child:IsA("ScreenGui") then
        local props = {}
        for _, prop in {"IgnoreGuiInset", "ScreenInsets", "SafeAreaCompatibility", "ClipToDeviceSafeArea"} do
            local ok, v = pcall(function() return child[prop] end)
            if ok then table.insert(props, prop .. "=" .. tostring(v)) end
        end
        table.insert(results, "ScreenGui: " .. child.Name .. " [Enabled:" .. tostring(child.Enabled) .. "] " .. table.concat(props, " | "))
    end
end
return table.concat(results, "\n")
```

This tells the agent:

**Game-level:**

| Setting | What it means for testing |
|---------|--------------------------|
| `ScreenOrientation = LandscapeSensor` | Landscape only — **skip portrait tests** |
| `ScreenOrientation = Sensor` | All orientations — **test both** |
| `ScreenOrientation = Portrait` | Portrait only — **skip landscape tests** |

**Per-ScreenGui:**

| Setting | What it means |
|---------|---------------|
| `IgnoreGuiInset = true` | UI starts at y=0 (under top bar) — watch for elements hidden behind status bar |
| `IgnoreGuiInset = false` | UI pushed down ~36px — normal, but less screen space on small devices |
| `ScreenInsets = DeviceSafeInsets` | Respects notch + home indicator — UI won't go under hardware insets |
| `ScreenInsets = CoreUISafeInsets` | Only respects top bar inset — UI may go under notch on sides/bottom |
| `ScreenInsets = None` | Full screen, no inset — UI may be hidden behind notch |
| `ClipToDeviceSafeArea = true` | UI clipped at safe area — elements won't render under the notch |
| `ClipToDeviceSafeArea = false` | UI can render under the notch — check if interactive elements are reachable |

**Always include game settings in your output** so the user understands the context of your findings.

---

## Disambiguation & Defaults

### Fuzzy Term → Device

**Device list is dynamic — always read it fresh via `GetDeviceListAsync()` + `GetDeviceInfoAsync()`.** The table below is a fallback guide for name matching. If a newer device is in the list (e.g., a newer iPhone), prefer it over older ones.

| User says | How to pick | Example |
|-----------|------------|---------|
| "iPhone" / "phone" / "mobile" | Latest iPhone — highest generation number | iPhone 17 Pro > iPhone 16 Pro Max > iPhone 16 |
| "iPad" / "tablet" | Latest iPad — highest generation number | iPad Pro M5 (13in) > iPad Air 5th Gen > iPad 10th Gen |
| "Xbox" / "console" | Match "Xbox" in name | Xbox One |
| "PlayStation" / "PS" | Match "PS" in name, highest number | PS5 > PS4 |
| "VR" / "Quest" / "headset" | Match "Quest" or "Meta", highest number | Meta Quest 3 > Meta Quest 2 |
| "laptop" / "desktop" / "PC" | Match "Laptop" or "Average" in name | Average Windows, Average MacBook |
| "handheld" / "Steam Deck" | Match "Handheld" in name | Generic Handheld HD 720 |
| "small screen" / "worst case" | Lowest resolution in the entire list | (oldest/smallest device) |
| "large screen" / "best case" | Highest resolution in the entire list | (largest device) |

**How to pick the "latest" device:** When multiple devices match (e.g., 5 iPhones), pick the one with the **highest generation number in the name** (e.g., "17" > "16" > "14"). This is the most reliable proxy for "newest" since the device list has no release date field. If two devices have the same generation (e.g., "iPhone 16" vs "iPhone 16 Pro"), prefer the "Pro" variant.

**No preset match?** If the user gave an exact resolution (e.g. "1440x900"), use `CreateDeviceAsync` to create a custom device — see API_spec.md. If the user gave a vague description, ask before guessing.

### Device-specific UI characteristics

When analyzing screenshots, be aware of each device's physical traits:

| Device type | What to watch for |
|-------------|-------------------|
| **iPhone X+ (16 Pro, 17 Pro, XR, etc.)** | Notch/Dynamic Island on left edge in landscape. If `ScreenInsets=CoreUISafeInsets`, UI may go under the notch. Home indicator at bottom reduces usable space. |
| **Low-end phones (Galaxy A06, etc.)** | Narrow viewport (~360px height in landscape). Fixed-pixel UI takes a huge proportion. Touch targets may be too small. |
| **iPad** | Wide aspect ratio, lots of space. UI designed for phone may look sparse. Text that was fine on phone may be too small on tablet at arm's length. |
| **Xbox / Console** | TV overscan — TVs cut off 5-10% at each edge. UI elements placed at the very edge may not be visible. Text must be large enough to read from couch distance (~3m). |
| **PS5** | Same as Xbox but 1920x1440 (4:3-ish). Unusual aspect ratio may break layouts expecting 16:9. |
| **Meta Quest / VR** | Non-standard aspect ratio (688x736, nearly square). UI designed for wide screens may not fit. Users focus on the center — peripheral elements may be missed. |
| **Laptop / Desktop** | Standard aspect ratios. UI usually works fine here. Check that mouse-oriented UI (hover states, small buttons) is accessible. |

Use these when reporting findings — e.g., "On Xbox, the timer text is only 8% of viewport width. At couch viewing distance on a TV, this would be hard to read."

### Defaults

- **Orientation:** Always Landscape. Only Portrait if user explicitly asks. Orientation only applies to phones and tablets — `SetOrientationAsync` errors on other devices and when no device is active.
- **Device lookup:** name match → fuzzy match → resolution match → create custom via `CreateDeviceAsync` (last resort)

### Before and after a UI test

`/device-test`, `/device-compare`, `/device-orientation` and `/device-playtest` put Studio back the way it was. Switching devices can change three things the user set:
- **Graphics quality:** while Graphics is *Selected device*, each device sets its own level, and going back to no device can leave Edit and Play quality and the in-experience graphics step at Automatic instead of the user's own levels.
- **Memory:** while Memory is *Manual*, switching to a device that doesn't offer that Device RAM sets Memory to *Selected device*, and switching back doesn't undo it.
- **Orientation:** it is one setting shared by all phones and tablets, kept across `SetDeviceAsync` and `StopSimulationAsync`, so a Portrait set on a test phone comes back on the next phone or tablet. On other devices and with no device, `GetOrientationAsync` returns a landscape value, not that setting.

`/device-performance` restores in its own step 9.

**Before the first device switch** (`"Edit"`), read and keep the result:

```lua
local svc = game:GetService("StudioDeviceSimulatorService")
local rendering = settings().Rendering
local device = svc:GetDeviceAsync()
local lines = {
    "Device: " .. device,
    "EditQualityLevel: " .. tostring(rendering.EditQualityLevel),
    "QualityLevel: " .. tostring(rendering.QualityLevel),
}
local savedOk, saved = pcall(function() return UserSettings():GetService("UserGameSettings").SavedQualityLevel end)
table.insert(lines, "SavedQualityLevel: " .. (savedOk and tostring(saved) or "unreadable"))
if device ~= "default" then
    local info = svc:GetDeviceInfoAsync(device)
    table.insert(lines, "DeviceForm: " .. tostring(info.DeviceForm))
    table.insert(lines, "Resolution: " .. tostring(svc:GetResolutionAsync()) .. " (preset " .. info.Width .. ", " .. info.Height .. ")")
    table.insert(lines, string.format("PixelDensity: %.1f (preset %.1f)", svc:GetPixelDensityAsync(), info.PixelDensity / info.ResolutionScale))
    if info.DeviceForm == Enum.DeviceForm.Phone or info.DeviceForm == Enum.DeviceForm.Tablet then
        table.insert(lines, "Orientation: " .. tostring(svc:GetOrientationAsync()))
    end
end
local ok, state = pcall(function() return svc:GetSimulatorStateAsync("Performance") end)
if ok then
    table.insert(lines, "graphics-mode: " .. tostring(state.Values["graphics-mode"]))
    if state.Values["memory-mode"] then
        local isMasked = table.find(state.DisabledControls or {}, "memory-mode") ~= nil
        if device == "default" then
            table.insert(lines, "Toolbar: " .. (isMasked and "open" or "closed"))
        elseif isMasked then
            table.insert(lines, "Memory: masked, this device can't simulate memory")
        end
        if not isMasked then
            table.insert(lines, "Memory: " .. tostring(state.Values["memory-mode"]) .. " | " .. tostring(state.Values["memory-tier"]) .. " | " .. tostring(state.Values["memory-load"]))
        end
    end
end
return table.concat(lines, "\n")
```

- `Toolbar: closed` → switching to a device opens the toolbar, which also turns back on any Network simulation the user had set. Tell the user before switching.
- No `graphics-mode` line → this Studio can't read the Performance Simulator from Luau (`GetSimulatorStateAsync` errors, e.g. "is not yet enabled"). Run the rest as written; where the restore sets Memory, the user does it on the Performance pill (3).

**At every device switch during the test and the restore below**, `print("ui-test: switching")` in the same `execute_luau` before `SetDeviceAsync`, then call `get_console_output` and look only at the lines after the **last** `ui-test: switching`. Among those lines, keep the first one this test produces of the form "Performance Simulator: <tier> of RAM isn't available on "<device>", so Memory is now set to <tier> …" (worded in Studio's language). It means the user's Memory was *Manual* at the **first** tier in that line, and Memory is now *Selected device*. This also covers starts where the Memory values above are hidden (`Toolbar: open`, `Memory: masked`). Lines before that marker come from earlier switches or earlier sessions; ignore them. Check after each switch: Output can drop older lines. `StopSimulationAsync` doesn't need a marker.

If the start read has no `Orientation:` line (no device, or not a phone or tablet), then after the **first** switch onto a phone or tablet, read `GetOrientationAsync()` before setting anything and keep it: that is the user's stored orientation.

**After the test** (`"Edit"`, after stopping Play), each call in `pcall`:

1. **Before leaving the test device:**
   - **Orientation**, if the start read had no `Orientation:` line and the test called `SetOrientationAsync`: set the stored orientation you kept back with `SetOrientationAsync` while a phone or tablet is active. `SetOrientationAsync` errors on other devices, so if the test ended on one, switch to a phone or tablet first.
   - **Memory**, if you kept an "isn't available" line and the original device is `"default"` or printed `Memory: masked`: restore it now, as in 3, on a device whose `GetSimulatorStateAsync("Performance").Options["memory-tier"]` lists that tier: the test device if it does, otherwise one that does (e.g. `Xbox One` for 8–16 GB, a Windows preset for 32 GB, a Mac preset for 24 GB; if the state can't be read, pick by these examples). Then go straight to 2. With no device, or on a device that can't simulate memory, Memory can't be set, but both keep it. Don't switch to a device that lacks the tier on the way: that sets Memory back to *Selected device*. If no device offers the tier, report it.
2. **Device.** Original device `"default"` → `StopSimulationAsync()`. Otherwise `SetDeviceAsync(<original id>)`, `task.wait(0.2)`, then set back what differed from the preset: `SetResolutionAsync(x, y)` / `SetPixelDensityAsync(dpi)`, and, on a phone or tablet, `SetOrientationAsync(<original>)` if the orientation now differs.
3. **Memory**, if you kept an "isn't available" line and didn't restore it in 1 (you are on the original device, which offers that tier): `SetSimulatorControlAsync("Performance", "memory-mode", "Manual")`, then `"memory-tier"` = that line's first tier. Switching devices doesn't change Background (`memory-load`), so don't write it. Read the state right after writing: `memory-mode` should be Manual and `memory-tier` that tier.
   - If `SetSimulatorControlAsync` errors (in 1 or here), ask the user to open the Performance pill, set Memory to *Manual* and Device RAM to that tier, and wait for them to confirm. If the pill on this device doesn't list the tier or its Memory is greyed out, switch to a device that offers it (as in 1), have them set it there, and then go to the original device. The user's confirmation is the check in 4.
4. **Check memory.** If the start printed a `Memory:` values line, read the state now: unless `memory-mode` is in `DisabledControls`, mode, tier and load should match that line. Otherwise (the values were masked at the start or are masked now), the read right after the write in 1 or 3 is the check.
5. **Graphics.** Wait ~1s, read `EditQualityLevel`, `QualityLevel` and `SavedQualityLevel` again and compare with the start.
   - `EditQualityLevel` or `QualityLevel` differs, no device is active now, and the start read showed `graphics-mode: Selected device` → write the start value directly (`settings().Rendering.EditQualityLevel` / `.QualityLevel`), wait ~1s and read again. With the toolbar open (it is now, even if it started closed), no device and Graphics on *Selected device*, the simulator doesn't follow quality, so the write sticks and Graphics stays *Selected device*.
   - Any other difference, or `graphics-mode` wasn't readable → don't write: it could switch Graphics to Manual or change its stored Manual level. Report the start and current level; the user can set Editor Quality Level back in Studio Settings.
   - `SavedQualityLevel` differs → it can't be written from the Assistant. Report it; the user can set Graphics Quality back in the in-experience Settings menu during a playtest.
6. **If you created a device** with `CreateDeviceAsync`, it stays in the user's device list. Ask whether to keep it; if not, `RemoveDeviceAsync(<id>)` now, after 2: removing the active device stops the simulation, which can reset quality the same way.
7. **If the toolbar was closed at the start,** it is still open. While it is open, the simulator applies the levels it has stored, so step 5 can show differences that aren't really changes. Closing the toolbar puts Edit and Play quality, the in-experience step and the Memory display back the way they were at the start. Ask the user to close it with the Device Simulator button, then read the start values again and compare: this replaces step 5's report. If the start read had no `graphics-mode` line and no device was active, you can't tell whether it was closed: don't ask them to close it (if it was open, closing it can reset quality). Say instead: "If the Device Simulator toolbar was closed before this test, close it now to put things back."

Tell the user "Studio restored to how it was." only if nothing differs, including Memory and Orientation; otherwise list each difference. After `/device-performance`, say "Performance settings restored." instead, but only if step 9's re-read and graphics check match; otherwise list each difference.

### Recommended archetypes for multi-device comparison

Pick dynamically from the device list:

| Archetype | How to pick | Why |
|-----------|------------|-----|
| Phone | Latest `Phone` (highest generation number) | Most common form factor, likely has notch |
| Tablet | Latest `Tablet` (highest generation number) | Widest aspect ratio |
| Console | Any `Console` device | TV overscan + couch distance |
| VR | Latest "Quest" or "Meta" device | Non-standard aspect ratio stress test |
| Low-end | Lowest resolution in the entire list | Stress test boundary |

Limit to ~4-5 devices unless user asks for exhaustive coverage.

---

## Performance Simulator (graphics quality and memory)

The toolbar's **Performance** pill simulates the active device's **graphics quality** and **memory**. Full details, control ids, and errors: `API_spec.md` → "Performance Simulator".

- **Graphics:** Edit and Play quality are separate levels. Set them with `SetSimulatorControlAsync("Performance", "graphics-quality" or "graphics-play-quality", "<1–21 or Automatic>")` in `pcall`. If the controls API is unavailable, write `settings().Rendering.EditQualityLevel` (Edit) or `.QualityLevel` (Play) instead; the pill follows it as Manual, with exceptions in API_spec.md. **Never** write `UserSettings().GameSettings` — it is not writable from the Assistant (`/device-performance` only reads `SavedQualityLevel` to check its restore).
- **Memory:** `StudioDeviceSimulatorService:SetSimulatorControlAsync("Performance", controlId, value)`. Set `memory-mode` first, then `memory-tier` (from `GetSimulatorStateAsync("Performance").Options["memory-tier"]`) and `memory-load`. Only the Assistant can call these methods, and they may not exist or be enabled in the user's Studio yet: call them in `pcall`; if they fail, ask the user to set Memory on the Performance pill, then continue measuring. They are ephemeral APIs, so an "is an ephemeral API" warning in Output after a call is expected.
- **What memory does:** it only limits how much content streaming keeps around the player. It has an effect only on a **StreamingEnabled** place, in **Play**, read on the **Client**. It does not change Studio's memory use, textures, frame rate, or CPU. Don't tell the user it makes Studio "run like" the device.
- **How to tell it worked:** compare `GCDistance` / `CurrentRadius` in `Stats` → "Received Stream Data" (Client datamodel) at the same spot, simulated vs not simulated. No change only means the place fits that device's budget if the character moved through the area in both runs; otherwise it is "no effect observed at this spot".
- **Settings persist** across places and Studio restarts — read the state first and restore it at the end.

### Picking a device for performance checks

| User says | Device | Memory |
|-----------|--------|--------|
| "low-end phone" / "budget Android" / "worst case" | A budget Android `Phone`: a Galaxy A-series preset (e.g. Samsung Galaxy A06), not an S / Ultra / Pro model. Skip `IsCustom` devices. Resolution doesn't tell budget phones apart: flagships are listed at similar sizes | Manual, lowest tier in `Options["memory-tier"]`, Background High |
| "typical phone" / "mobile" | Latest `Phone` | Selected device |
| "console" / "Xbox" | `Xbox One` | Selected device |
| "VR" / "Quest" | Latest Quest | Selected device |

---

## API Reference

**Full API documentation is in `API_spec.md`** (same directory). It covers: what device simulation is, the lifecycle, all methods with examples, enum values, DeviceConfiguration table, ConfigurationChanged event, state persistence, known limitations, and error handling.

**Quick reference for common operations:**

### Switch to a device

```lua
local svc = game:GetService("StudioDeviceSimulatorService")
local devices = svc:GetDeviceListAsync()
for _, id in devices do
    local info = svc:GetDeviceInfoAsync(id)
    if info.Name == "iPhone 17 Pro" then
        svc:SetDeviceAsync(id)
        task.wait(0.2)  -- MUST wait for viewport update
        break
    end
end
```

### Set orientation

```lua
svc:SetOrientationAsync(Enum.ScreenOrientation.Portrait)  -- use full enum path
task.wait(0.2)
```

### Create custom device

```lua
local id = svc:CreateDeviceAsync({
    Name = "Custom_1440x900", Width = 1440, Height = 900, PixelDensity = 96
})
svc:SetDeviceAsync(id)
task.wait(0.2)
```

### Key rules

- **Always search by name** — device IDs are internal strings like `"iphone_17_pro"`, not display names
- **Always `task.wait(0.2)` after any setter** — viewport updates are async; 0.1s is sometimes too short
- **Always use `pcall`** — all methods can error (no active device, PlayServer blocked, etc.)
- **Getters require active device too** — `GetResolutionAsync`, `GetPixelDensityAsync`, `GetScalingModeAsync` error if no device active

---

## UI Discovery & Layout Understanding

Before analyzing screenshots, the agent should **discover the UI structure** via `execute_luau`. This lets the agent predict behavior, explain WHY something looks a certain way, and catch things screenshots can't show (disabled ScreenGuis, invisible elements).

### StarterGui tree crawl

Run via `execute_luau` in Edit mode. Ignore `AbsoluteSize`/`Position` (they'll be zero) — read `Size` (UDim2) instead:

```lua
local root = game:GetService("StarterGui")
local results = {}
local function crawl(obj, depth, path)
    if not obj:IsA("GuiBase2d") and not obj:IsA("ScreenGui") then return end
    local entry = path .. " [" .. obj.ClassName .. "]"
    if obj:IsA("ScreenGui") then
        entry = entry .. " Enabled:" .. tostring(obj.Enabled)
    end
    if obj:IsA("GuiObject") then
        entry = entry .. " Size:" .. tostring(obj.Size) .. " Vis:" .. tostring(obj.Visible)
    end
    local layout = obj:FindFirstChildWhichIsA("UIListLayout")
    if layout then entry = entry .. " Layout:" .. tostring(layout.FillDirection) end
    local aspect = obj:FindFirstChildWhichIsA("UIAspectRatioConstraint")
    if aspect then entry = entry .. " Aspect:" .. tostring(aspect.AspectRatio) end
    table.insert(results, string.rep("  ", depth) .. entry)
    for _, child in obj:GetChildren() do
        crawl(child, depth + 1, path .. "." .. child.Name)
    end
end
for _, sg in root:GetChildren() do
    crawl(sg, 0, sg.Name)
end
return table.concat(results, "\n")
```

This tells the agent:
- **What ScreenGuis exist** and whether they're enabled
- **How elements are sized** — Scale (responsive) vs Offset (fixed)
- **What layout constraints exist** — UIListLayout direction, aspect ratio constraints
- **What's invisible** — elements that exist but won't show in screenshots

### Scale vs Offset sizing

`GuiObject.Size` is `UDim2.new(xScale, xOffset, yScale, yOffset)`:
- **Scale** (0–1): fraction of parent → **responsive** — resizes with viewport
- **Offset** (pixels): fixed → **not responsive** — may overflow on small screens

When the agent sees `Size:{0.5, 0},{1, 0}` → "half parent width, responsive."
When it sees `Size:{0, 200},{0, 50}` → "always 200×50 pixels, will overflow if viewport < 200px wide."

### Layout components

| Component | What it does | Why it matters for device testing |
|-----------|-------------|-----------------------------------|
| `UIListLayout` | Auto-arranges children | Check `FillDirection` — if Horizontal, elements may overflow on narrow screens |
| `UIGridLayout` | Grid arrangement | May reflow on narrower viewports |
| `UIAspectRatioConstraint` | Locks width:height ratio | Element won't distort but may shrink significantly |
| `UISizeConstraint` | Min/max bounds | Element won't shrink below min — may clip on tiny screens |
| `UIScale` | Programmatic scaling | Element may resize with viewport |

---

## Verification

### What the agent can do

| Capability | Tool | Works in |
|-----------|------|----------|
| Switch device / orientation / performance | `execute_luau` | Edit, or Client during Play |
| Take screenshot of live viewport | `screen_capture` | Edit + Play |
| Check runtime errors | `get_console_output` | Play mode |
| Read StarterGui structure | `execute_luau` (Edit) | Edit mode |
| Read live PlayerGui positions and sizes | `execute_luau` (Client) | Play mode |
| Read streaming stats | `execute_luau` (Client) | Play mode, StreamingEnabled places |

### What the agent CANNOT do

- Use the Edit datamodel during Play — switch `datamodel_type` to `"Client"`.
- Change the device from the Server datamodel — setters error there.

### Screenshot checklist

After each device/orientation change, look for these in the screenshot. **Use the game settings from Step 0 and the device characteristics table to inform your analysis** — e.g., if device is iPhone 17 Pro and `ScreenInsets=CoreUISafeInsets`, check if UI near the left edge (Dynamic Island area) is affected.

| # | Check | What it looks like |
|---|-------|--------------------|
| 1 | **Off-screen / clipping** | UI element cut off at viewport edge |
| 2 | **Overlap** | Two elements stacked on top of each other unintentionally |
| 3 | **Text truncation** | Text cut off mid-word or with "..." |
| 4 | **Missing elements** | Element visible on larger device but gone on smaller |
| 5 | **Too small** | Buttons/text too tiny to read or tap on small screens |
| 6 | **Layout break** | Elements that should be side-by-side are now overlapping instead of stacking |
| 7 | **Inset / safe area issue** | On notched devices (iPhone X+): interactive UI at screen edges that may be under the notch. On console: UI too close to edges (TV overscan). Cross-reference with Step 0 `ScreenInsets` value. |

### What to suggest when you find an issue

Don't just report problems — suggest how to fix them:

| Issue found | Suggested fix |
|-------------|---------------|
| **Off-screen / clipping** | Switch from Offset to Scale sizing, or add `UISizeConstraint` with a max that fits the viewport |
| **Text truncation** | Use `TextScaled = true`, reduce text length, or increase the TextLabel size |
| **Touch target too small** | Increase button size to at least 44×44; consider using `UISizeConstraint` with `MinSize` |
| **Overlap** | Check if siblings need a `UIListLayout` to auto-arrange, or adjust `Position`/`Size` to not collide |
| **Missing element on small screen** | Check if a script hides it based on viewport size — if unintentional, use Scale sizing instead |
| **Layout break (elements pile up)** | Add `UIListLayout` with `FillDirection` and `Wraps`, or use script-driven responsive layout |

### Tone

Frame findings as **opportunities, not problems**. Be helpful and collaborative:

- Say "BottomBar extends 20px below viewport on iPhone — switching to Scale sizing would let it adapt automatically"
- Not "Your UI is broken on iPhone"
- Say "Text gets truncated on Galaxy A06 — TextScaled or a shorter label would fix this"
- Not "TextLabel is too small"

### When to flag vs accept changes across devices

Not every layout change is a bug. Use this judgment table:

| Observation | Verdict |
|-------------|---------|
| Elements reflow from horizontal → vertical when viewport narrows | **Expected** if parent has `UIListLayout` or script-driven layout |
| Element shrinks proportionally with viewport | **Expected** if using Scale-based sizing |
| Element stays same pixel size on all devices | **Expected** if using Offset-only sizing — but **flag if it overflows** |
| Element disappears on small screen | **Could be intentional** (responsive hiding) — report to user, don't judge |
| Elements overlap that didn't overlap before | **Likely a bug** unless one is a designed overlay (higher ZIndex) |
| Text truncates on smaller device | **Flag as warning** — may need font scaling or wrapping |

### Screenshots

Use the `screen_capture` MCP tool to capture the viewport. The agent sees the image via vision and analyzes it directly. Screenshots are NOT saved to disk — the agent's visual analysis is the primary output.


### Getting accurate element positions

**Never guess positions by eyeballing the screenshot.** Always query actual GUI element positions via Luau first.

**Step 1: Query element positions after switching device** (works in Edit mode for StarterGui elements).

The screenshot captures exactly what `workspace.CurrentCamera.ViewportSize` describes. `AbsolutePosition` for StarterGui elements is already in viewport-pixel space — no manual offset calculation needed.

```lua
local sg = game:GetService("StarterGui")
local vpSize = workspace.CurrentCamera.ViewportSize
local results = {}
table.insert(results, "VIEWPORT|" .. string.format("%.0fx%.0f", vpSize.X, vpSize.Y))

for _, screenGui in sg:GetChildren() do
    if screenGui:IsA("ScreenGui") and screenGui.Enabled then
        local function collect(obj, path)
            if obj:IsA("GuiObject") and obj.Visible then
                local p = obj.AbsolutePosition
                local s = obj.AbsoluteSize
                table.insert(results, path .. "|" .. string.format("%.0f,%.0f,%.0f,%.0f", p.X, p.Y, p.X + s.X, p.Y + s.Y))
            end
            for _, child in obj:GetChildren() do
                if child:IsA("GuiBase2d") then collect(child, path .. "." .. child.Name) end
            end
        end
        collect(screenGui, screenGui.Name)
        break
    end
end
return table.concat(results, "\n")
```

This returns lines like:
```
VIEWPORT|734x372
RaceHUD.BottomBar|0,329,734,372
RaceHUD.BottomBar.BestLap|0,329,170,372
```

The first line gives the viewport size (from `workspace.CurrentCamera.ViewportSize`). Subsequent lines are `name|x1,y1,x2,y2` in **viewport-pixel space**.

**Why this works:** `AbsolutePosition` is relative to the viewport origin, and the screenshot captures the viewport. No offset needed. Elements with negative coords or coords beyond ViewportSize are off-screen (clipping issues).

**How to report:** Include the exact overflow values in your text output, e.g., "Rank label extends to x=754, viewport width is 748 — overflows by 6px right."

**In Play mode**, run the same query with `datamodel_type = "Client"`, replacing `game:GetService("StarterGui")` with `game:GetService("Players").LocalPlayer.PlayerGui`, and **remove the `break`** so every enabled ScreenGui is collected. In Play, `AbsolutePosition` is measured from below the top bar for **every** ScreenGui, whatever its `IgnoreGuiInset`: an element at the very top of a ScreenGui with `IgnoreGuiInset = true` reads a negative Y (e.g. -58). Add the first value `game:GetService("GuiService"):GetGuiInset()` returns (X and Y) to every element's position before comparing with the viewport. Runtime-created UI is only there. PlayerGui also holds ScreenGuis the engine adds, such as `TouchGui` (touch controls on a phone or tablet) and `Freecam`: leave those out of the report and measure the game's own ScreenGuis.

### Verification output format

```
UI Verification: <Device Name>

  Device: <name> (<width>x<height>)
  Viewport: <viewport_size>
  Console: no errors

  Observations:
  - Timer label ("00:00") centered at top, fully visible
  - Score panel fits within viewport
  - No clipping or overlap detected
```

For multi-device comparison, include a summary table:

```
| Device            | Resolution | Viewport   | Issues                    |
|-------------------|-----------|------------|---------------------------|
| iPhone 17 Pro     | 874x402   | 750x362    | None                      |
| iPad Pro M5 (13in)| 1376x1032 | 1376x1012  | None                      |
| Xbox One          | 1920x1080 | 1920x1080  | Score text slightly small  |
```

---

## Advanced: Pre-placed verification script

For test places where you want checks to run automatically on every playtest, place this LocalScript in `StarterPlayerScripts`. It runs on play and prints structured data to console — the agent reads it via `get_console_output`. For a one-off check, running the same logic with `execute_luau` in the Client datamodel is simpler and leaves nothing in the place.

```lua
-- StarterPlayerScripts._DeviceVerifier (LocalScript)
task.wait(2)
local player = game:GetService("Players").LocalPlayer
local pg = player:WaitForChild("PlayerGui", 5)
if not pg then print("[VERIFY] ERROR: No PlayerGui") return end

local vp = workspace.CurrentCamera.ViewportSize
local issues = 0

local function check(obj, path)
    if not obj:IsA("GuiObject") or not obj.Visible then return end
    local pos = obj.AbsolutePosition
    local size = obj.AbsoluteSize
    print("[VERIFY] " .. path .. "|" .. string.format("%.0f,%.0f|%.0f,%.0f", pos.X, pos.Y, size.X, size.Y))

    if pos.X + size.X > vp.X + 2 or pos.Y + size.Y > vp.Y + 2 or pos.X < -2 or pos.Y < -2 then
        issues += 1
        print("[VERIFY] ISSUE OFF-SCREEN: " .. path)
    end
    if (obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox")) and not obj.TextFits then
        issues += 1
        print("[VERIFY] ISSUE TEXT-TRUNCATED: " .. path)
    end
    if (obj:IsA("TextButton") or obj:IsA("ImageButton")) and (size.X < 44 or size.Y < 44) then
        issues += 1
        print("[VERIFY] ISSUE SMALL-TARGET: " .. path .. " " .. tostring(size))
    end
    for _, child in obj:GetChildren() do
        check(child, path .. "." .. child.Name)
    end
end

for _, sg in pg:GetChildren() do
    if sg:IsA("ScreenGui") and sg.Enabled then
        for _, child in sg:GetChildren() do
            check(child, sg.Name .. "." .. child.Name)
        end
    end
end
print("[VERIFY] DONE vp:" .. tostring(vp) .. " issues:" .. issues)
```

The agent reads results via `get_console_output`, filters for `[VERIFY]` lines.

> This is optional — most verification works fine with screenshots alone. Use this when you need precise numbers (AbsolutePosition, AbsoluteSize) rather than visual judgment.

---

---

## Example: What a `/device-compare` run looks like

User: "Compare my UI on phone, tablet, and console"

Agent output (Racing template):

```
Game Settings: LandscapeSensor | ScreenInsets=CoreUISafeInsets | IgnoreGuiInset=false

UI Structure:
  RaceGui [ScreenGui] — RaceInfoFrame (lap counter + timers), CountdownLabel,
  CheckpointFrame, FinishFrame (600px fixed width), LeaderboardFrame (700px header)

| Device              | Resolution | Viewport   | Issues                              |
|---------------------|-----------|------------|-------------------------------------|
| Samsung Galaxy A06  | 800x360   | 705x338    | HUD covers ~99% of screen width     |
| iPhone 17 Pro       | 874x402   | 750x362    | None                                |
| iPad Pro M5 (13in)  | 1376x1032 | 1376x1012  | HUD text getting small              |
| Xbox One            | 1920x1080 | 1920x1080  | Timer text too small for TV/couch   |

Findings:
  ⚠️ Galaxy A06: HUD covers nearly full width — consider scaling down on small viewports
  ❌ Xbox One: Timer labels hard to read at couch distance — consider UIScale for console
  ⚠️ CoreUISafeInsets doesn't handle notch — consider DeviceSafeInsets for iPhone X+
  ❌ FinishFrame.ImageLabel is 600px fixed — will overflow on Galaxy A06 (705px viewport)

```

---


## StudioDeviceSimulatorService — API Specification

Full API reference for the Device Simulator Lua API. This document is for agent reference — for behavior instructions and workflows, see `SKILL.md`.

### What is device simulation?

Roblox Studio has a **Device Simulator** that resizes the game viewport to match a real device's screen resolution. It doesn't run on a real phone — it changes how Studio renders the viewport so you can preview how your game would look on that device.

When you activate a device (e.g., iPhone 17 Pro at 874x402), Studio:
1. Resizes the viewport to that resolution
2. The game's UI re-layouts based on the new `Camera.ViewportSize`
3. You see what a player on that device would see

When you stop simulation, the viewport goes back to Studio's default size.

### The lifecycle

```
No simulation ("default")
  │
  ├── SetDeviceAsync(id) ──→ Device active (viewport = device resolution)
  │                              │
  │                              ├── SetOrientationAsync() ──→ viewport rotates (phone or tablet only)
  │                              ├── SetResolutionAsync() ──→ override device resolution
  │                              ├── SetPixelDensityAsync() ──→ override DPI
  │                              └── SetScalingModeAsync() ──→ change how viewport fits in Studio
  │
  └── SetDeviceAsync("default") or StopSimulationAsync() ──→ back to no simulation
```

### Device presets vs overrides

- **Device preset** = a named device with fixed Width, Height, PixelDensity (e.g., "iPhone 17 Pro" = 874x402 @ 460dpi)
- **Overrides** = you can change resolution and DPI after activating a device
- `SetDeviceAsync` **clears** resolution and DPI overrides (resets to device native)
- `SetOrientationAsync` does **NOT** clear overrides
- `SetScalingModeAsync` **persists forever** — never cleared by anything

### Typical flow

```lua
local svc = game:GetService("StudioDeviceSimulatorService")

-- 1. Get the list of available devices (IDs are dynamic, never hardcode)
local devices = svc:GetDeviceListAsync()

-- 2. Find the device by display name
for _, id in devices do
    local info = svc:GetDeviceInfoAsync(id)
    if info.Name == "iPhone 17 Pro" then

        -- 3. Activate the device (viewport resizes)
        svc:SetDeviceAsync(id)
        task.wait(0.2)  -- MUST wait for viewport to update

        -- 4. Read the result
        print(workspace.CurrentCamera.ViewportSize)  -- e.g., 750, 362
        break
    end
end
```

Key rules:
- **Always search by name** — device IDs are internal strings like `"iphone_17_pro"`, not display names
- **Always `task.wait(0.2)` after any setter** — viewport updates are async
- **Check `GetDeviceAsync()` to verify** — returns the active device ID, or `"default"` if not simulating

---

### Service

```lua
local svc = game:GetService("StudioDeviceSimulatorService")
-- SECURITY: Plugin context only (call via execute_luau MCP tool)
```

#### Core pattern: find device by name, then activate

Device IDs are internal strings (e.g., `"iphone_17_pro"`) — NOT the display name. Always search by `Name`:

```lua
local svc = game:GetService("StudioDeviceSimulatorService")
local devices = svc:GetDeviceListAsync()
for _, id in devices do
    local info = svc:GetDeviceInfoAsync(id)
    if info.Name == "iPhone 17 Pro" then
        svc:SetDeviceAsync(id)
        task.wait(0.2)
        break
    end
end
```

#### Important: all methods are async

Every method yields the calling coroutine (device state lives on a different thread from Lua). Always use `pcall` for methods that can error:

```lua
local ok, err = pcall(function()
    svc:SetDeviceAsync("nonexistent_id")
end)
if not ok then warn(err) end
```

---

### Methods

| Method | Returns | Notes |
|--------|---------|-------|
| `GetDeviceListAsync()` | `{string}` | Array of device ID strings (see example below) |
| `GetDeviceInfoAsync(id)` | `table` | Device metadata (see example below) |
| `SetDeviceAsync(id)` | — | `"default"` stops sim. **Clears resolution + DPI overrides.** |
| `GetDeviceAsync()` | `string` | Active ID or `"default"` |
| `StopSimulationAsync()` | — | Stop simulation (recommended over `SetDeviceAsync("default")`) |
| `SetOrientationAsync(ori)` | — | See enum values below. **Requires an active phone or tablet** (errors with no device, or on desktop, console, and VR devices). |
| `GetOrientationAsync()` | `Enum.ScreenOrientation` | |
| `SetResolutionAsync(w, h)` | — | 1–7680 × 1–4320. Landscape-canonical: w = longer dimension. **Requires active device.** |
| `GetResolutionAsync()` | `Vector2` | **Requires active device** (errors if no device active). |
| `SetPixelDensityAsync(dpi)` | — | 72–10000. Controls widget physical size, NOT Camera.ViewportSize. **Requires active device.** |
| `GetPixelDensityAsync()` | `number` | **Requires active device.** Same unit as `SetPixelDensityAsync`: a preset reads `PixelDensity / ResolutionScale` from `GetDeviceInfoAsync` (iPhone 17 Pro: 460 / 3 ≈ 153.3). |
| `SetScalingModeAsync(mode)` | — | See enum values below. **Requires active device. Persists across SetDeviceAsync.** |
| `GetScalingModeAsync()` | `Enum.DeviceSimulatorScalingMode` | **Requires active device.** |
| `CreateDeviceAsync(config)` | `string` | Returns DeviceId = Name. See config below. |
| `UpdateDeviceAsync(id, config)` | — | Custom devices only. If active, changes take effect immediately. |
| `RemoveDeviceAsync(id)` | — | Custom devices only. If active, auto-deactivates first. |

---

### Enum values (use these exact paths in Luau)

**Orientation:**
```lua
Enum.ScreenOrientation.LandscapeLeft   -- default landscape
Enum.ScreenOrientation.LandscapeRight
Enum.ScreenOrientation.Portrait
```

**Scaling mode:**
```lua
Enum.DeviceSimulatorScalingMode.FitToWindow        -- scale viewport to fit Studio widget (default, most common)
Enum.DeviceSimulatorScalingMode.ActualResolution    -- 1:1 pixel mapping, may be larger than widget
Enum.DeviceSimulatorScalingMode.ScaleToPhysicalSize -- uses DPI to calculate physical size on your monitor
```

| Mode | When to use |
|------|------------|
| `FitToWindow` | Default. Viewport scaled to fit Studio. Good for most testing. |
| `ActualResolution` | See exact pixels. Useful for pixel-perfect UI checks. May overflow Studio widget on high-res devices. |
| `ScaleToPhysicalSize` | Simulates physical device size on your monitor using DPI. Only mode where `SetPixelDensityAsync` has visual effect. |

**DeviceForm:**
```lua
Enum.DeviceForm.Phone    -- default for CreateDeviceAsync
Enum.DeviceForm.Tablet
Enum.DeviceForm.Desktop
Enum.DeviceForm.Console
Enum.DeviceForm.VR
```

---

### Return value examples (verified)

#### GetDeviceListAsync

Returns an array of internal ID strings — NOT display names:
```lua
{"iphone_XR", "iphone_11", "iphone_13", "iphone_16", "iphone_17_pro", "ipad_10th_generation", "ipad_pro_M4_11in", "ipad_pro_M5_13in", "samsung_galaxy_a06", "samsung_galaxy_s25_ultra", "meta_quest_3", "xbox", ...}
```

#### GetDeviceInfoAsync

```lua
{
    DeviceId = "iphone_17_pro",        -- internal ID (used for SetDeviceAsync)
    Name = "iPhone 17 Pro",            -- display name (use this for matching)
    Width = 874,
    Height = 402,
    PixelDensity = 460,
    ResolutionScale = 3,
    DeviceForm = Enum.DeviceForm.Phone, -- Phone, Tablet, Desktop, Console, VR
    IsCustom = false,
    PortraitKeyboardHeight = 306,
    LandscapeKeyboardHeight = 181,
}
```

> **Note:** `SafeAreaInsets` is NOT a field on this table (confirmed via testing).

---

### DeviceConfiguration table

Used by `GetDeviceInfoAsync` (read), `CreateDeviceAsync` (create), and `UpdateDeviceAsync` (update):

| Field | Type | Create/Update | Description |
|-------|------|---------------|-------------|
| `DeviceId` | string | Read-only | Unique identifier (= Name for custom devices) |
| `Name` | string | Required | Display name, 1–200 chars, not `"default"` |
| `Width` | number | Required | Screen width in pixels, 1–7680 |
| `Height` | number | Required | Screen height in pixels, 1–4320 |
| `PixelDensity` | number | Required | DPI, 72–10000 |
| `DeviceForm` | Enum.DeviceForm | Optional (default: Phone) | `Phone`, `Tablet`, `Desktop`, `Console`, or `VR` |
| `IsCustom` | boolean | Read-only | Whether the device is user-created |
| `ResolutionScale` | number | Optional (default: 1.0) | Resolution scaling factor, > 0, max 10.0 |
| `PortraitKeyboardHeight` | number | Optional (default: 0) | Keyboard height in portrait mode |
| `LandscapeKeyboardHeight` | number | Optional (default: 0) | Keyboard height in landscape mode |

Example — create and update a custom tablet:
```lua
local id = svc:CreateDeviceAsync({
    Name = "My Custom Tablet",
    Width = 2560,
    Height = 1600,
    PixelDensity = 300,
    DeviceForm = Enum.DeviceForm.Tablet,
})
svc:SetDeviceAsync(id)

-- Update it later
svc:UpdateDeviceAsync(id, {
    Name = "My Custom Tablet",  -- all required fields must be present
    Width = 2732,
    Height = 2048,
    PixelDensity = 264,
    DeviceForm = Enum.DeviceForm.Tablet,
})

-- Clean up
svc:StopSimulationAsync()
svc:RemoveDeviceAsync(id)
```

Notes:
- `"default"` is reserved — `CreateDeviceAsync` will error
- Built-in presets are immutable — `UpdateDeviceAsync`/`RemoveDeviceAsync` only work on custom devices
- Custom devices are persisted to disk (survive Studio restart)

---

### ConfigurationChanged event

```lua
svc.ConfigurationChanged:Connect(function()
    -- No parameters passed to callback
    -- Fires on: SetDeviceAsync, SetOrientationAsync, SetResolutionAsync,
    --           SetPixelDensityAsync, SetScalingModeAsync, StopSimulationAsync,
    --           RemoveDeviceAsync (on active device),
    --           AND user interaction with the Device Simulator UI
    -- Does NOT fire on: CreateDeviceAsync, UpdateDeviceAsync/RemoveDeviceAsync on inactive device
    -- Note: getter calls inside the handler are async and will yield
    local deviceId = svc:GetDeviceAsync()
    if deviceId ~= "default" then
        local res = svc:GetResolutionAsync()
        print(string.format("Device: %s @ %dx%d", deviceId, res.X, res.Y))
    end
end)
```

---

### Call ordering

```
SetDeviceAsync       → anytime (activates device, clears resolution + DPI overrides)
SetOrientationAsync  → REQUIRES an active phone or tablet (errors otherwise)
SetResolutionAsync   → REQUIRES active device (errors otherwise)
SetPixelDensityAsync → REQUIRES active device (errors otherwise)
SetScalingModeAsync  → REQUIRES active device (persists independently, never auto-cleared)
```

**Recommended sequence:** `SetDeviceAsync` → `SetOrientationAsync` (phone or tablet only) → `SetResolutionAsync` (if needed)

---

### State Persistence

| Property | Cleared by SetDeviceAsync? | Cleared by StopSimulationAsync? |
|----------|---------------------------|-------------------------------|
| Resolution override | Yes | Yes |
| DPI override | Yes | Yes |
| Orientation | No (preserved) | No |
| Scaling mode | **No (persists forever)** | **No** |
| Custom devices | No (persisted to disk) | No |

---

### Known Limitations

1. **All methods are async** — every call yields the calling coroutine. Device state lives on a different thread from Lua. Always wrap in `pcall` if the call might fail.
2. **`"default"` is magic** — `SetDeviceAsync("default")` stops simulation. Never call `GetDeviceInfoAsync("default")`.
3. **Device IDs are dynamic** — always `GetDeviceListAsync()` + search by name. Never hardcode.
4. **`task.wait(0.2)` after any setter** — viewport updates are async.
5. **Getters require active device too** — `GetResolutionAsync`, `GetPixelDensityAsync`, `GetScalingModeAsync` all error when no device active.
6. **PlayServer blocks all setters** — `SetDeviceAsync`, `StopSimulationAsync`, `SetOrientationAsync`, `SetResolutionAsync`, `SetPixelDensityAsync`, `SetScalingModeAsync` all error. Getters and CRUD on non-active devices are not affected. Work in Edit mode and PlayClient (`execute_luau` with `datamodel_type = "Edit"` or `"Client"`).
7. **Resolution + DPI overrides are session-level** — not persisted, cleared on `SetDeviceAsync`.
8. **ScalingMode persists** — never auto-cleared by anything, not even `SetDeviceAsync`.
9. **Built-in presets are immutable** — `UpdateDeviceAsync`/`RemoveDeviceAsync` only work on custom devices.
10. **Resolution is landscape-canonical** — `SetResolutionAsync(w, h)`: w = longer dimension, h = shorter, regardless of current orientation.
11. **DPI controls widget size, not viewport** — `SetPixelDensityAsync` changes the physical size of the viewport widget on your monitor, NOT `Camera.ViewportSize`. Only visible in `ScaleToPhysicalSize` mode.
12. **Camera.ViewportSize ≠ GetResolutionAsync()** — ViewportSize is affected by orientation, scaling mode, and safe area. Use `GetDeviceAsync()` for deterministic verification.
13. **Orientation is phone and tablet only** — `SetOrientationAsync` errors when no device is active and on desktop, console, and VR devices. Activate the device first.

---

### Error Handling

Always use `pcall` — all methods can error:

```lua
local ok, err = pcall(function()
    svc:SetResolutionAsync(1920, 1080)
end)
if not ok then
    warn("SetResolutionAsync failed:", err)
end
```

| Error | Cause | Fix |
|-------|-------|-----|
| "service not enabled" | API not available | Tell user to check their Studio build |
| "no active device" | Called setter/getter without activating a device | Call `SetDeviceAsync` first |
| "orientation can only be set on mobile (phone or tablet) devices" | `SetOrientationAsync` with no device, or on a desktop, console, or VR device | Activate a phone or tablet first; skip orientation tests for other devices |
| setter error in play mode | Called from PlayServer context | Set device before entering play, or switch to PlayClient tab |
| "default" is not a valid device | Tried `GetDeviceInfoAsync("default")` | Check `GetDeviceAsync() ~= "default"` before calling |

---

### Performance Simulator

The Device Simulator toolbar's **Performance** pill simulates two things for the active device. If the pill isn't on the toolbar, this Studio doesn't have the Performance Simulator enabled.

- **Graphics** — the graphics quality level (1–21, or Automatic), set separately for editing (**Edit quality**) and for playtests (**Play quality**). *Selected device* uses the level that device typically runs at for both; *Manual* pins the levels.
- **Memory** — how much memory the device leaves for the experience, from its RAM (*Device RAM*) and how much other apps use (*Background*: Low, Mid, High). The only thing this changes is **how much content streaming keeps around the player**, so it only has an effect on a **StreamingEnabled** place, in **Play**, on the **Client**. It does not change Studio's process memory, texture resolution, frame rate, or CPU/GPU speed.

Settings are stored on the user's machine and kept across places and Studio restarts, so always restore what you changed.

#### Graphics quality: `settings().Rendering` (fallback when the controls API is unavailable)

```lua
local rendering = settings().Rendering
print(rendering.EditQualityLevel, rendering.QualityLevel) -- Edit quality, Play quality
rendering.EditQualityLevel = Enum.QualityLevel.Level04      -- Edit quality: Automatic, or Level01–Level21
rendering.QualityLevel = Enum.QualityLevel.Level04          -- Play quality
```

- `EditQualityLevel` is the Edit quality and `QualityLevel` is the Play quality. The Performance pill picks a write up within about a second: Graphics switches to Manual, and the other level stays as it is. If the toolbar is closed, this opens it (except for a `QualityLevel` write of Automatic or of the in-experience menu's level, which is just taken as the new baseline); a toolbar the user has hidden stays hidden.
- While the simulator follows quality (toolbar open, with a device active or Graphics on Manual), writing `QualityLevel` to Automatic, or to the level of the in-experience menu's current graphics step, is treated as the menu's own change and put back. Read the value again after about a second. `Values["graphics-play-quality"]` is the level playtests run at, which is not `QualityLevel` while that is Automatic.
- On a Studio version with one shared level (no `graphics-play-quality` in `Values`, below), writing either field changes both.
- **Never write `UserSettings().GameSettings`** (`SavedQualityLevel`, the in-experience menu's graphics step) — it can't be written from the Assistant. Reading it may also be blocked, so read it in `pcall`.
- Setting quality this way lands on Manual (except with the toolbar open, no device and Graphics on *Selected device*, where the simulator doesn't follow quality). To return to *Selected device*, use `SetSimulatorControlAsync("Performance", "graphics-mode", "Selected device")` (below), or ask the user to pick it on the pill.

#### Simulator controls: `GetSimulatorStateAsync` / `SetSimulatorControlAsync`

These read and set a toolbar simulator (here `"Performance"`) through the same path as the toolbar panel, with the same validation, side effects and saved settings. Only the Assistant can call them (not the command bar or plugins). **They may not exist or be enabled in the user's Studio yet** — always call them in `pcall` and fall back (see errors below).

Both are **ephemeral APIs**: a call can print a warning starting with `StudioDeviceSimulatorService.<Method> is an ephemeral API.` to Output. That warning is expected, so don't report it as an error. Never write these calls into the user's scripts or plugins.

| Method | Returns | Notes |
|--------|---------|-------|
| `GetSimulatorStateAsync(simulatorName)` | `table` | Current state (see below). |
| `SetSimulatorControlAsync(simulatorName, controlId, value)` | — | Same as changing that control in the panel. Works in `"Edit"` and `"Client"`; errors in `"Server"` and `"Standalone"`. |

```lua
local svc = game:GetService("StudioDeviceSimulatorService")
local ok, state = pcall(function() return svc:GetSimulatorStateAsync("Performance") end)
-- state = {
--     Label = "Q13 - 4 GB",                                  -- the pill text
--     Values = { ["graphics-mode"] = "Manual", ["graphics-quality"] = "13", ["graphics-play-quality"] = "13",
--                ["memory-mode"] = "Manual", ["memory-tier"] = "4 GB", ["memory-load"] = "Low" },
--     Options = { ["memory-tier"] = { "2 GB", "3 GB", "4 GB", "6 GB", "8 GB", "12 GB" } }, -- only narrowed controls
--     DisabledControls = {},                                   -- only controls disabled right now
--     -- With memory Not simulated, Label is just "Q13" and memory-tier / memory-load are in DisabledControls.
-- }
```

**Performance controls** (all values are strings):

| controlId | Values |
|-----------|--------|
| `graphics-mode` | `"Selected device"`, `"Manual"` |
| `graphics-quality` | Edit quality: `"Automatic"`, `"1"` … `"21"` (setting it switches Graphics to Manual) |
| `graphics-play-quality` | Play quality, same values (setting it switches Graphics to Manual). Not in `Values` on a Studio version with one shared level; there `graphics-quality` is that level. |
| `memory-mode` | `"Selected device"`, `"Manual"`, `"Not simulated"` |
| `memory-tier` | One of `state.Options["memory-tier"]` — the tiers the active device's platform has (e.g. `"2 GB"` … `"12 GB"` on phones, `"8 GB"` … `"16 GB"` on Xbox). Setting it switches Memory to Manual. |
| `memory-load` | `"Low"`, `"Mid"`, `"High"` (most free memory → least) |

Rules (disabling and masking need a current Studio version):
- **Activate a device first** (`SetDeviceAsync`). With no device and the toolbar open, memory can't be simulated: its controls are in `DisabledControls` and setting them errors. With no device and the toolbar closed, the values are stored but have no effect until a device is active.
- **Set `memory-mode` before `memory-tier` and `memory-load`.** While memory is Not simulated, tier and load are disabled, and changing them errors on current Studio versions. `Values["memory-tier"]` then shows the nearest tier the active device offers, which may not be the stored one.
- Pick `memory-tier` from `state.Options["memory-tier"]`. A tier another platform has (e.g. `"16 GB"` on a phone) is not an error: it is moved to the nearest tier this device has, so read `Values["memory-tier"]` after setting. A value no platform has errors. Switching to a device whose platform lacks the pinned tier moves Memory back to Selected device (Output explains why).
- Don't parse `Label` — read `Values`.
- No `memory-*` keys in `Values` → memory simulation isn't available in this Studio; only graphics can be simulated.

#### Measuring the memory effect (Play, Client datamodel)

```lua
local stream = game:GetService("Stats"):FindFirstChild("Received Stream Data", true)
if not stream then return "no streaming stats: not on the Play client, or the place isn't StreamingEnabled" end
return string.format("GCDistance=%d regions  CurrentRadius=%d studs  NumRegions=%d",
    stream.GCDistance:GetValue(), stream.CurrentRadius:GetValue(), stream.NumRegions:GetValue())
```

- One region = 64 studs. `GCDistance` is how far content is kept — memory simulation lowers it. `CurrentRadius` is how far content is fully streamed in right now. `CurrentRadius ≈ GCDistance × 64` means the memory limit is what stops streaming.
- Compare at the **same spot** under different settings. After a change, the radius grows about one ring every ~2s (and the server still has to send the content); a smaller budget often only shows once the player moves.
- No change can be a normal result, but only say the place fits the device's budget if the character moved through the area under both settings; otherwise report "no effect observed at this spot".
- `game:GetService("Stats"):GetTotalMemoryUsageMb()` is Studio's own memory and is **not** affected by the simulation.

#### Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `GetSimulatorStateAsync is not a valid member` / "...is not yet enabled" | This Studio can't set simulators from Luau yet | Use `settings().Rendering` for graphics; ask the user to set Memory on the Performance pill, then measure |
| "simulator not found: Performance" / "simulator controls are not available" | This Studio doesn't have the Performance Simulator (no pill either) | Graphics only, through `settings().Rendering`; memory can't be simulated |
| "device simulator not available" (older Studio: "device emulator not available") | No place is open in that datamodel | Run in `"Edit"` or `"Client"` with a place open |
| "cannot change simulator controls in current game state" | Called from the `"Server"` or `"Standalone"` datamodel | Use `"Edit"` or `"Client"` |
| "...device RAM cannot be changed while memory is not simulated" / "...background load cannot be changed while memory is not simulated" | Tier/load set while `memory-mode` is Not simulated | Set `memory-mode` to `"Manual"` first |
| "...memory cannot be simulated for this device" | No device is active while the toolbar is open, or the device has no platform with memory tiers | `SetDeviceAsync` first, or pick another device |
| "...device RAM is not one of the offered options" | The tier was this computer's RAM (offered only with no device) | Pick a tier from `Options["memory-tier"]` with a device active |
| "...must match a Dropdown option" | Value isn't one of the control's options | Use the values above / `state.Options` |
| "...expects a string" | A number or boolean was passed (e.g. `4` instead of `"4"`) | Pass every Performance value as a string |
| "...has no control with Id ..." | Wrong `controlId` | Use the ids in the table above |
| "the request was cancelled" | Studio is shutting down | Stop; don't retry |

---


## Command Workflows

The sections below describe example workflows the user may invoke as slash commands (e.g. `/scene-health`, `/vi-click`). Each section is a reference for one specific use case of this skill — read the matching section when the user invokes that command, otherwise treat them as background context. They are not mandatory steps for every interaction with this skill.

### `/device-test`

Test UI on a specific device using the Studio Device Simulator.

#### What to do

1. Connect to Studio — if multiple instances are open, call `list_roblox_studios` and `set_active_studio` first

2. **Determine what to test** — run the StarterGui tree crawl (see SKILL.md "UI Discovery").
   - **Just proceed** if: user already specified, there's only one ScreenGui, or UI is visible in the viewport.
   - **Ask only if:** StarterGui is empty/all Visible=false, or there are multiple distinct pages and user didn't specify.

3. **Find the right device** — read the device list (see SKILL.md "Switch to a device") and pick based on user's request:
   - Specific device name → match by name
   - "iPhone" / "phone" / "mobile" → latest `Phone` (highest generation number)
   - "tablet" / "iPad" → latest `Tablet`
   - "console" / "Xbox" → match "Xbox" in name
   - "VR" / "Quest" → match "Quest" or "Meta"
   - If no match, **ask the user**

4. **Read the starting state** — run the "Before the first device switch" read in SKILL.md "Before and after a UI test" and keep the result. Follow its "At every device switch" check for each switch in this workflow.

5. **Switch device** via `execute_luau` (see SKILL.md code snippet). Always `task.wait(0.2)` after.

6. **Take screenshot** via `screen_capture` MCP tool. Analyze visually for: clipping, overlap, text truncation, missing elements, buttons too small to tap.

7. **If issues found, get precise positions** — use the viewport coordinate query from SKILL.md "Getting accurate element positions" section. Report element positions that overflow the viewport.

8. Check `get_console_output` for errors.

9. **Report to user:**

```
Device: <name> (<width>x<height>)
Viewport: <viewport_size>
Console: no errors

Observations:
- ...
```

If issues were found, include fix suggestions.

10. **Restore** — follow "After the test" in SKILL.md "Before and after a UI test", and tell the user what it says.

#### Defaults

- **Orientation:** Always Landscape unless user explicitly asks for Portrait
- **Device selection:** Always read device list dynamically — pick highest generation number in matching DeviceForm
- See SKILL.md for full Luau code snippets and API details

### `/device-compare`

Compare UI across multiple devices by cycling through each one, taking screenshots, and presenting results side by side.

#### What to do

1. Connect to Studio — if multiple instances are open, call `list_roblox_studios` and `set_active_studio` first

2. **Determine what to test** — run the StarterGui tree crawl (see SKILL.md "UI Discovery").
   - **Just proceed** if: user already specified, there's only one ScreenGui, or UI is visible in the viewport.
   - **Ask only if:** StarterGui is empty/all Visible=false, or there are multiple distinct pages and user didn't specify.
   - If all UI is runtime-created, use `/device-playtest` pattern instead.

3. **Read the device list** — use the device list query from SKILL.md "Switch to a device" section. Pick ~4-5 devices:
   - **Phone:** latest `Phone` (highest generation number)
   - **Tablet:** latest `Tablet` (highest generation number)
   - **Console:** any `Console` device
   - **VR:** match "Quest" or "Meta" (if available)
   - **Low-end:** lowest resolution in the entire list
   - If user named specific devices, use those instead.

4. **Read the starting state** — run the "Before the first device switch" read in SKILL.md "Before and after a UI test" and keep the result. Follow its "At every device switch" check for each switch in this workflow.

5. **For each device:** switch via `execute_luau`, `task.wait(0.2)`, then `screen_capture`. Analyze visually.

6. **If issues found, get precise positions** — use the viewport coordinate query from SKILL.md "Getting accurate element positions" section. Report elements that overflow the viewport with exact pixel values.

7. **Report to user** — summary table:

```
| Device          | Resolution | Viewport   | Issues                    |
|-----------------|-----------|------------|---------------------------|
| <Phone>         | ...       | ...        | ...                       |
| <Tablet>        | ...       | ...        | ...                       |
| <Console>       | ...       | ...        | ...                       |
| <Low-end>       | ...       | ...        | ...                       |
```

8. Describe each issue found with a fix suggestion.
9. **Restore** — follow "After the test" in SKILL.md "Before and after a UI test", and tell the user what it says.

#### Important

- Device list is dynamic — always read it fresh, pick by DeviceForm + resolution
- `SetDeviceAsync` clears resolution/DPI overrides but `SetScalingModeAsync` **persists** across switches
- Default orientation is **Landscape** for all devices
- See SKILL.md for full workflow details, Luau code snippets, and element position reference

### `/device-orientation`

Test UI in both landscape and portrait orientations on a device, capturing screenshots for comparison.

#### What to do

1. Connect to Studio — if multiple instances are open, call `list_roblox_studios` and `set_active_studio` first

2. **Check if the game supports portrait** — read `StarterGui.ScreenOrientation`:
   - `LandscapeSensor` / `LandscapeLeft` / `LandscapeRight` → **Tell the user this game is landscape-only.** Ask if they still want to proceed.
   - `Sensor` → Both orientations supported, proceed.
   - `Portrait` → Portrait only, skip landscape.

3. **Read the starting state** — run the "Before the first device switch" read in SKILL.md "Before and after a UI test" and keep the result. Follow its "At every device switch" check for each switch in this workflow. If no device is active, pick the latest `Phone` (highest generation number) from the device list. Switch via `execute_luau`. Orientation only works on phones and tablets: if the user asked for a desktop, console, or VR device, tell them it has no portrait mode and stop. If a device is already active, check its form first with `svc:GetDeviceInfoAsync(svc:GetDeviceAsync()).DeviceForm`; if it isn't `Enum.DeviceForm.Phone` or `Enum.DeviceForm.Tablet`, tell the user and offer to switch to a phone.

4. **Capture both orientations:**

   a. Set **Landscape** via `execute_luau`:
   ```lua
   local svc = game:GetService("StudioDeviceSimulatorService")
   svc:SetOrientationAsync(Enum.ScreenOrientation.LandscapeLeft)
   task.wait(0.2)
   return "Orientation: " .. tostring(svc:GetOrientationAsync()) .. " | Viewport: " .. tostring(workspace.CurrentCamera.ViewportSize)
   ```
   b. `screen_capture` — analyze landscape layout

   c. Set **Portrait** via `execute_luau`:
   ```lua
   local svc = game:GetService("StudioDeviceSimulatorService")
   svc:SetOrientationAsync(Enum.ScreenOrientation.Portrait)
   task.wait(0.2)
   return "Orientation: " .. tostring(svc:GetOrientationAsync()) .. " | Viewport: " .. tostring(workspace.CurrentCamera.ViewportSize)
   ```
   d. `screen_capture` — analyze portrait layout

5. Check `get_console_output` for errors.

6. **Report:**

```
Orientation Test: <Device Name>

| Orientation | Viewport  | Issues |
|-------------|-----------|--------|
| Landscape   | WxH       | ...    |
| Portrait    | WxH       | ...    |
```

7. Report any visual differences with fix suggestions.

8. **Restore** — follow "After the test" in SKILL.md "Before and after a UI test", and tell the user what it says. Orientation is kept across `SetDeviceAsync` and `StopSimulationAsync`, so if the original device isn't a phone or tablet, its step 1 sets back the orientation the test phone opened in, while the test phone is still active; otherwise the next phone or tablet would open in portrait.

#### Key facts

- `SetOrientationAsync` errors unless the active device is a phone or tablet — activate the device first
- `SetOrientationAsync` does NOT clear resolution/DPI overrides
- `Camera.ViewportSize` axes swap in portrait: X < Y
- `GetResolutionAsync()` always returns landscape-canonical values — don't assert it matches ViewportSize
- Use `LandscapeLeft` by default; only `LandscapeRight` if user explicitly asks
- See SKILL.md for full API reference

### `/device-playtest`

Test UI on a device in Play mode — verify that the game's runtime UI works at the target device resolution.

#### What to do

1. Connect to Studio — if multiple instances are open, call `list_roblox_studios` and `set_active_studio` first

2. **Read the starting state** — run the "Before the first device switch" read in SKILL.md "Before and after a UI test" and keep the result. Follow its "At every device switch" check for each switch in this workflow.

3. **Set the device BEFORE entering Play mode** — if user specified a device, use that. Otherwise pick the latest `Phone` (highest generation number) from the device list. Switch via `execute_luau` (see SKILL.md "Switch to a device").

4. Enter Play mode via `start_stop_play`.

5. Wait for game to initialize (~5-8 seconds), then take screenshot via `screen_capture`. Analyze visually. For exact positions, run the viewport coordinate query from SKILL.md with `datamodel_type = "Client"` against `Players.LocalPlayer.PlayerGui`, without its `break` (see the Play mode note there).

6. Check `get_console_output` for runtime errors.

7. (Optional) If the user asks for interaction testing:
   - `user_mouse_input` to click buttons — **add a wait (100-200ms) between moveTo and click**
   - `user_keyboard_input` to test input flows
   - Take another screenshot after interaction

8. Stop Play mode via `start_stop_play`.

9. **Restore** — follow "After the test" in SKILL.md "Before and after a UI test", and tell the user what it says.

10. **Report:**

```
Play Mode Test: <Device> (<width>x<height>)

  Viewport: <viewport_size>
  Console: no errors

  Observations:
  - ...
```

If issues found, include fix suggestions.

#### Critical constraints

- **Set the device before entering Play mode.** During Play, setters only work with `datamodel_type = "Client"`; they ERROR on `"Server"`
- Getter methods work in all game states
- During Play the Edit datamodel is not available — use `"Client"` to read `PlayerGui` and live `AbsolutePosition`/`AbsoluteSize`
- **user_mouse_input**: add wait between moveTo and click to avoid mis-targeting
- See SKILL.md for full API reference and pre-placed verification script (Advanced section)

### `/device-performance`

Simulate a device's graphics quality and memory, playtest, and measure what streams in compared with no memory simulation.

#### What to do

1. Connect to Studio — if multiple instances are open, call `list_roblox_studios` and `set_active_studio` first

2. **Check the place** (`datamodel_type = "Edit"`):
   ```lua
   return "StreamingEnabled: " .. tostring(workspace.StreamingEnabled)
   ```
   - `false` → **memory simulation has no effect on this place.** Tell the user, and offer graphics quality only (or the `convert-to-streaming` skill); then skip steps 5 and 8 and the streaming stats in step 7 (still playtest and `screen_capture` so the user sees the graphics level).

3. **Read the starting state** (`"Edit"`) — you restore it at the end:
   ```lua
   local svc = game:GetService("StudioDeviceSimulatorService")
   local rendering = settings().Rendering
   local device = svc:GetDeviceAsync()
   local lines = {
       "Device: " .. device,
       "EditQualityLevel: " .. tostring(rendering.EditQualityLevel),
       "QualityLevel: " .. tostring(rendering.QualityLevel),
   }
   local savedOk, saved = pcall(function() return UserSettings():GetService("UserGameSettings").SavedQualityLevel end)
   table.insert(lines, "SavedQualityLevel: " .. (savedOk and tostring(saved) or "unreadable"))
   if device ~= "default" then
       local info = svc:GetDeviceInfoAsync(device)
       table.insert(lines, "Resolution: " .. tostring(svc:GetResolutionAsync()) .. " (preset " .. info.Width .. ", " .. info.Height .. ")")
       table.insert(lines, string.format("PixelDensity: %.1f (preset %.1f)", svc:GetPixelDensityAsync(), info.PixelDensity / info.ResolutionScale))
   end
   local ok, state = pcall(function() return svc:GetSimulatorStateAsync("Performance") end)
   if not ok then
       table.insert(lines, "Performance controls unavailable: " .. tostring(state))
   else
       for id, value in state.Values do table.insert(lines, id .. " = " .. tostring(value)) end
       table.insert(lines, "memory-tier options: " .. table.concat(state.Options["memory-tier"] or {}, ", "))
       if state.Values["memory-mode"] then
           local isMasked = table.find(state.DisabledControls or {}, "memory-mode") ~= nil
           if device == "default" then
               table.insert(lines, "Toolbar: " .. (isMasked and "open, memory values masked" or "closed"))
           elseif isMasked then
               table.insert(lines, "Memory: masked, this device can't simulate memory")
           end
       end
   end
   return table.concat(lines, "\n")
   ```
   - The state was read but has no `memory-mode` line → memory can't be simulated in this Studio. Offer graphics only and skip steps 5 and 8 and the streaming stats in step 7 (still playtest and `screen_capture` so the user sees the graphics level).
   - "simulator not found: Performance" → this Studio has no Performance Simulator (and no pill). This is also what "simulator controls are not available" means. Offer graphics only through `settings().Rendering`, skip steps 5 and 8 and the streaming stats in step 7 (still playtest and `screen_capture` so the user sees the graphics level), and don't ask about the pill. The in-experience menu sets Play quality when a playtest starts, so for a Play level set `settings().Rendering.QualityLevel` with `datamodel_type = "Client"` a few seconds after Play starts and read it back; the Edit level can be set in `"Edit"`. In step 9 write the step 3 levels back directly and read them again.
   - Any other "Performance controls unavailable" (e.g. "is not yet enabled") → you are on the **manual path** for the rest of this workflow: the user reads and changes the Performance pill for you in steps 4, 5, 6, 8 and 9. Ask the user now whether the Device Simulator toolbar is open (if they say there is no Performance pill, follow the "simulator not found" bullet above). If a device is active, also ask them to open the Performance pill and say whether the Memory **mode** dropdown itself is greyed out (it will read Not simulated). Device RAM and Background being greyed out on their own doesn't count: that also happens under Not simulated. If the mode is greyed out, the device can't simulate memory: treat it as `Memory: masked` for the rest of this workflow, and ask them to read Device RAM now — on such a device it shows the stored one.
   - `Toolbar: closed` (or the user says so on the manual path) → step 4 opens the toolbar, which also turns back on any Network simulation the user had set. Tell the user before the playtests, because it applies to both runs.
   - Device `"default"` → tell the user before going on: going back to no device at the end can leave Edit and Play quality and the in-experience graphics step at Automatic, and you'll list anything that differs.

   Keep from this step: the device, Resolution and PixelDensity, `EditQualityLevel`, `QualityLevel`, `SavedQualityLevel`, and whether it printed `Toolbar: closed` or `Memory: masked`. If it printed `Toolbar: closed` or `Memory: masked`, also keep `memory-tier` (API path only): with no device and the toolbar closed, or on a device that can't simulate memory, that is the stored Device RAM. The other Performance values are read in step 4.

4. **Set the device, then read the Performance values to restore.** Use the device the user named, or pick one with the "Picking a device for performance checks" table in SKILL.md. In one `execute_luau`, `print("device-performance: switching")` first, then switch (SKILL.md "Switch to a device") and `task.wait(0.2)`; then call `get_console_output` and look only at the lines after the **last** `device-performance: switching`. Then read the Performance state (the step 3 `pcall` part). **These are the restore values**, because on the test device the simulator shows almost everything it has stored. On the manual path, ask the user to read the Performance pill now: Graphics mode, Edit and Play quality, Memory mode, Device RAM, Background.
   - An Output line after that marker that names the device you just activated, "Performance Simulator: <tier> of RAM isn't available on "<device>", so Memory is now set to <tier> …" (worded in Studio's language), means the stored Memory was Manual at the **first** tier in that line. Record Manual and that tier as the original Memory; on the manual path this overrides what the pill shows.
   - If step 3 printed `Toolbar: closed` or `Memory: masked`, the original Device RAM is step 3's `memory-tier` (on the manual path: what the user read on the greyed-out pill), not this read's. On the manual path with the toolbar closed and no device, the user can't read it in step 3, so Device RAM is readable only if the pill shows Memory *Manual*.
   - Note which values you **can't** read, because the simulator hides them:
     - Edit and Play quality, unless `graphics-mode` is Manual (otherwise they show the device's level, and step 9 doesn't need them).
     - Device RAM, unless `memory-mode` is Manual, or one of the cases above gave it (otherwise it shows the nearest tier this device offers).

     If the test later changes a value you can't read, you can't put it back: report it instead (step 9).

5. **Set memory** (`"Edit"`), mode first. Read `Options["memory-tier"]` again after switching device — tiers depend on the platform — and put the tier you picked from it in `tier`:
   ```lua
   local svc = game:GetService("StudioDeviceSimulatorService")
   local tier = "2 GB" -- one of GetSimulatorStateAsync("Performance").Options["memory-tier"]
   local ok, err = pcall(function()
       svc:SetSimulatorControlAsync("Performance", "memory-mode", "Manual")
       svc:SetSimulatorControlAsync("Performance", "memory-tier", tier)
       svc:SetSimulatorControlAsync("Performance", "memory-load", "High")
   end)
   local state = svc:GetSimulatorStateAsync("Performance")
   local now = state.Label .. " | " .. tostring(state.Values["memory-mode"]) .. " " .. tostring(state.Values["memory-tier"]) .. " " .. tostring(state.Values["memory-load"])
   return (ok and "Set: " or "Failed: " .. tostring(err) .. "\nNow: ") .. now
   ```
   - "Failed" → a call errored partway; the `Now` line is what is actually set. Fix the cause (API_spec.md → "Performance Simulator" → Errors) and run it again.
   - For the device's own RAM, set only `memory-mode = "Selected device"`.
   - **Manual path:** ask the user to set Memory on the Performance pill to the mode, Device RAM and Background you picked, and wait for them to confirm. Don't guess that it's set.

6. **Graphics** (only if the user asked; if they didn't name a level, use the device's typical level below). The playtest uses the **Play quality**, the Edit viewport the Edit quality:
   - A specific level: `pcall` `SetSimulatorControlAsync("Performance", "graphics-play-quality", "4")` for the playtest and `"graphics-quality"` for the Edit viewport (`"Edit"`). If `graphics-play-quality` isn't in `Values`, set `graphics-quality`: it is the one shared level.
   - **Manual path:** write `settings().Rendering.QualityLevel = Enum.QualityLevel.Level04` (playtest) or `.EditQualityLevel` (Edit viewport), wait ~1s and read it again. The simulator can put a direct `QualityLevel` write back (API_spec.md → "Graphics quality"). If it still shows the old level, don't write again: ask the user to set Play quality on the pill and confirm.
   - The device's typical level: `pcall` `SetSimulatorControlAsync("Performance", "graphics-mode", "Selected device")`. **Manual path:** ask the user to set Graphics to *Selected device* on the pill and wait for them to confirm.

7. **Playtest, simulated** — `start_stop_play`, then move the character to the spot you will measure at: the area the user named, or a short walk away from spawn. Wait 15s there, read the streaming stats with `datamodel_type = "Client"` (API_spec.md → "Measuring the memory effect") and `screen_capture`. Also read `settings().Rendering.QualityLevel` on the Client and report that as the Play level actually in use.

8. **Playtest, baseline** — `start_stop_play` to stop, set `memory-mode = "Not simulated"` (`"Edit"`; **manual path:** ask the user to set Memory to *Not simulated* on the pill and wait for them to confirm), start again, move the character to the **same spot**, wait the **same 15s**, read the stats and `screen_capture` again. The radius grows about one ring every ~2s, so a different wait or a different spot makes the two runs incomparable.

9. **Stop Play and restore** (`"Edit"`, each call in `pcall`). "Memory was touched" means step 5 set a tier or Background, or step 4 printed an "isn't available" line.
   1. **Pick the device to restore on.** If the original device isn't `"default"` and step 3 didn't print `Memory: masked` (manual path: the user didn't say Memory was greyed out), switch back to it now: `SetDeviceAsync(<original id>)`, `task.wait(0.2)`. Otherwise stay on the test device: with no device and the toolbar open, or on a device that can't simulate memory, Memory can't be set. `SetDeviceAsync` resets resolution and DPI to the preset, so if step 3 showed a Resolution or PixelDensity different from its preset, set it back with `SetResolutionAsync(x, y)` / `SetPixelDensityAsync(dpi)` once you are on the original device.
   2. **Memory**, by the original `memory-mode` (modes last — setting a tier switches the mode to Manual):
      - *Manual* → `memory-mode = "Manual"` → original `memory-tier` → original `memory-load` → `"Manual"`.
      - *Not simulated*, not touched → only `memory-mode = "Not simulated"`.
      - *Not simulated*, touched → `memory-mode = "Manual"` → original `memory-tier` if you could read it → original `memory-load` → `"Not simulated"`. If you couldn't read the tier, report "Device RAM under Not simulated may have changed".
      - *Selected device* → if you have the original tier (step 4's cases above) and step 5 set a tier: `memory-mode = "Manual"` → original `memory-tier` → original `memory-load` → `"Selected device"`. Otherwise `memory-mode = "Selected device"` → original `memory-load`, never a tier; if step 5 set one, report "Device RAM under Selected device may have changed".
      - A tier must be in the active device's `Options["memory-tier"]`, or it moves to the nearest one. If it isn't, switch to a device whose options list it (e.g. `Xbox One` for 8–16 GB, a Windows preset for 32 GB, a Mac preset for 24 GB), restore Memory and Graphics there, do the check in 4 there, and then go straight to the original device in 5. Don't switch back to the test device: while Memory is Manual, switching to a device that lacks that tier sets Memory back to Selected device. No device, or a device that can't simulate memory, keeps it. If no device offers the tier, report it.
   3. **Graphics**, by the original `graphics-mode`:
      - *Manual* → original `graphics-quality` → original `graphics-play-quality` (if listed) → `graphics-mode = "Manual"`.
      - *Selected device* → only `graphics-mode = "Selected device"`. Nothing else to restore or report: whenever Graphics goes back to Manual, both levels start from the ones shown, so the levels step 6 left behind are never used.
   4. **Check** with `GetSimulatorStateAsync`: the modes, Background, and every value you could read and restored should match. Under Selected device the shown tier is the device's own, so don't compare it; when you restore a tier and then set Selected device or Not simulated, check `memory-tier` right after writing it, before the final mode write. If step 3 printed `Memory: masked` and you are still on the test device, this is the Memory check.
   5. **Finish the device.** If you aren't on the original device, now `SetDeviceAsync(<original id>)` (then restore Resolution / PixelDensity as in 1), or `StopSimulationAsync()` if the original was `"default"`. The toolbar stays open: `SetDeviceAsync` opened it.
   6. **Check graphics:** wait ~1s, read `settings().Rendering.EditQualityLevel`, `.QualityLevel` and `SavedQualityLevel` (as in step 3) and compare with step 3.
      - `EditQualityLevel` or `QualityLevel` differs → if this Studio has no Performance Simulator, or the toolbar is open, no device is active and Graphics is *Selected device*, write it directly (the simulator doesn't follow quality then), wait ~1s and read again. Otherwise don't write — it would change the stored Manual level or reopen the toolbar — and report the difference.
      - `SavedQualityLevel` differs → it can't be written from the Assistant. Report it. If the toolbar stays open, no device is active and Graphics is *Selected device*, tell the user they can set Graphics Quality back in the in-experience Settings menu during a playtest. In any other state that menu change switches Graphics to Manual (and reopens a closed toolbar), so say that instead.
   7. **If the toolbar was closed at the start,** ask the user whether to close it now. Closing it pauses the Network simulation again, can reset Edit and Play quality and the in-experience graphics step that the simulator set back to Automatic, and the next time the toolbar opens it starts with no device. If they close it, wait ~1s, read the three levels again and compare with step 3. This read replaces the check in 6: drop differences it no longer shows, and report new ones.

   **Manual path:** follow the same order; the user does 2 and 3 on the pill and confirms each:
   - Memory: *Manual* → Memory Manual, then Device RAM, then Background. *Not simulated* and not touched → only confirm it shows Not simulated. *Not simulated* and touched → Manual, then Device RAM (if you could read it) and Background, then Not simulated; Device RAM and Background are greyed out under Not simulated but still saved. *Selected device* → Selected device, then Background, never Manual or a Device RAM. The same "may have changed" reports apply. If the Device RAM isn't on the pill's list, switch to a device that offers it, restore there, and then go straight to the original device (as in 2).
   - Graphics: *Selected device* → only pick Selected device, don't touch Edit or Play quality (setting either switches Graphics to Manual). *Manual* → set Edit and Play quality. Ask the user to confirm the Graphics mode on the pill.
   - Don't write quality levels yourself, except as the check in 6 allows.

   Tell the user "Performance settings restored." only if nothing differs and there is no "may have changed" report. Otherwise list each setting that differs from the start (and what the user can do), plus anything the user still has to set back.

10. **Report:**

```
Performance Test: <Device> — Memory <tier>, Background <load>, Graphics <level>

  StreamingEnabled: true
  Measured at: <spot>, 15s after arriving

  | Run           | GCDistance (regions) | CurrentRadius (studs) | NumRegions |
  |---------------|----------------------|-----------------------|------------|
  | Simulated     | ...                  | ...                   | ...        |
  | Not simulated | ...                  | ...                   | ...        |

  Observations:
  - ...
```

#### How to read the result

- **Lower `GCDistance` when simulated** → on this device, players see less of the world around them. Look at the screenshot for what's missing in the distance (buildings, terrain, landmarks the player navigates by).
- **Same numbers** → **no effect observed at this spot.** A smaller budget often only shows once the player moves, so say that the place fits this device's budget only if the character moved through the area in both runs. Otherwise report it as "no effect observed at <spot>" and offer to measure along a path, at a lower tier, or with Background High.
- Suggest fixes in streaming terms: `Model.ModelStreamingMode = Persistent` for things players must always see (`Atomic` only keeps a model from streaming in partially; it still streams out), `StreamingMinRadius` / `StreamingTargetRadius`, and reducing what's packed into one area.

#### Critical constraints

- Memory only affects **StreamingEnabled** places, in **Play**, read on the **Client** datamodel
- Change settings in **Edit** between playtests; setters error in the Server datamodel
- Measure both runs at the same spot after the same wait
- It does not change Studio's own memory use, textures, frame rate, or CPU — don't report those as simulated
- Settings persist across places and restarts — always restore, including what the user set by hand on the manual path
- See API_spec.md → "Performance Simulator" for control ids, values, and errors
