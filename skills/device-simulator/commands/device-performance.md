Simulate a device's graphics quality and memory, playtest, and measure what streams in compared with no memory simulation.

## What to do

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

## How to read the result

- **Lower `GCDistance` when simulated** → on this device, players see less of the world around them. Look at the screenshot for what's missing in the distance (buildings, terrain, landmarks the player navigates by).
- **Same numbers** → **no effect observed at this spot.** A smaller budget often only shows once the player moves, so say that the place fits this device's budget only if the character moved through the area in both runs. Otherwise report it as "no effect observed at <spot>" and offer to measure along a path, at a lower tier, or with Background High.
- Suggest fixes in streaming terms: `Model.ModelStreamingMode = Persistent` for things players must always see (`Atomic` only keeps a model from streaming in partially; it still streams out), `StreamingMinRadius` / `StreamingTargetRadius`, and reducing what's packed into one area.

## Critical constraints

- Memory only affects **StreamingEnabled** places, in **Play**, read on the **Client** datamodel
- Change settings in **Edit** between playtests; setters error in the Server datamodel
- Measure both runs at the same spot after the same wait
- It does not change Studio's own memory use, textures, frame rate, or CPU — don't report those as simulated
- Settings persist across places and restarts — always restore, including what the user set by hand on the manual path
- See API_spec.md → "Performance Simulator" for control ids, values, and errors
