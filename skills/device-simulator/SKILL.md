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
