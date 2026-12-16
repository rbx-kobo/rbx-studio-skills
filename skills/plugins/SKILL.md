---
name: plugins
description: Builds, tests, saves, publishes, installs, uninstalls, and updates Roblox Studio plugins with the plugin authoring API on PluginService and PluginDebugService. Use when the user plans a Studio plugin, or asks to make, change, fix, debug, or test one (including its toolbar buttons and dock widgets), publish a plugin to Roblox, update a published plugin, or uninstall or delete one. Also use when the user asks to install a plugin, whether by name, asset id, or Creator Store link, since insert_asset and InsertService can't install plugins.
---

# Plugin development

You build Studio plugins in place, in four steps:

1. **Pick the plugin.** `CreatePluginAsync` registers a new plugin as an in-memory draft. For an existing one, use its id from `ListLocalPluginsAsync` or `ListCloudPluginsAsync`.
2. **Load it.** `DebugPluginAsync` loads the plugin, and runs it, as a `Plugin` instance under `PluginDebugService`. There's nothing to edit until you do, even for a new plugin.
3. **Edit and rerun.** Change the plugin's instances with ordinary DataModel APIs, then rerun it from them with `ReloadPluginAsync`, which doesn't save.
4. **Keep it.** `SavePluginAsync` writes a local plugin to the user's Plugins folder. `AssetService` publishes a plugin to Roblox, as a new asset or a new version of an existing one.

## Tool call notes

- Run every snippet with `execute_luau` and `datamodel_type: "Edit"`.
- Each `execute_luau` call is a fresh chunk, with no variables from earlier calls. Start it with the service lines below, and paste in the helpers it calls and the helpers those call (`getPluginRoot`, `collectProblemsSince`, `reloadAndCollectProblems`, `getRootToPublish`).
- Keep the `pluginId`, the latest `revision`, and any `assetId` in your notes. Return them from the snippet that produces them.
- `execute_luau` shows only the first value a snippet returns. To see more than one, return a table.

```lua
local PluginService = game:GetService("PluginService")
local PluginDebugService = game:GetService("PluginDebugService")
local AssetService = game:GetService("AssetService")
local LogService = game:GetService("LogService")
```

## Before you start

```lua
if not game:GetEngineFeature("StudioPluginAuthoringApi") then
	error("This Studio build doesn't have the plugin authoring API")
end
```

If this fails, tell the user their Studio doesn't have the plugin authoring API yet, and stop.

## Confirm first

Plugins you write run as local plugins, with every plugin permission granted. A saved local plugin or an installed cloud plugin keeps running in every later Studio session. Studio never asks the user about any of this, so you must. Tell the user what will happen, then end your turn and wait for a clear yes before you do any of the following, unless the user explicitly asked for it:

- **Create a plugin.** Name it and say what it will do. `CreatePluginAsync` adds it to this Studio session, and the moment you load it, its scripts run with those permissions.
- **Publish.** It creates an asset, or a new version of one, on the user's or a group's account.
- **Install or uninstall.** It changes the user's plugin list on every machine they use.
- **Delete** a local plugin, or **overwrite** its file with changes that aren't yours: a file that changed since you read it (`RevisionMismatch`), or a copy that was already loaded when you started (`alreadyLoaded`).

A request to make or change a plugin is a yes to create, test, and save it, but not to publish or install it. A yes covers the action and plugin it was given for, and doesn't carry over to the next task.

## Rules

- Always use the plugin API. Never modify local plugin files on disk directly.
- A new plugin exists only in this Studio session until you save it.

## Ids

- A local plugin is a file in the user's Plugins folder. Its id is `user_` plus that file's path in the folder, such as `user_PartCounter.rbxmx` or `user_Tools/Thing.lua`.
- A cloud plugin is one installed from Roblox, including with `InstallCloudPluginAsync`. Its id is `cloud_<assetId>`, such as `cloud_1234567`.
- A built-in plugin's id is `builtin_<file name>`, or `sabuiltin_<file name>` for a standalone one, such as `builtin_Toolbox.rbxm`. You can list them, but the API won't debug or change them.

## API

Every method yields. When a method that loads the plugin returns, the plugin's scripts have started. Errors inside the plugin's own scripts don't fail the call, so check the output after every reload (see "Check the output").

`PluginService`:

| Method | Returns and does |
|---|---|
| `ListLocalPluginsAsync()` | `{ string }`, the local plugin ids. Unsaved new plugins aren't listed |
| `ListCloudPluginsAsync()` | `{ string }`, the enabled installed cloud plugin ids |
| `ListBuiltInPluginsAsync()` | `{ string }`, the ids of the built-in plugins running in this place |
| `GetLocalPluginRevisionAsync(pluginId)` | `string`, the revision of the plugin's file |
| `CreatePluginAsync(name)` | `string`, the new plugin's id, `user_<name>.rbxmx`. Registers an in-memory draft holding one empty Folder. Writes nothing and loads nothing, so call `DebugPluginAsync` to get instances you can edit |
| `DeleteLocalPluginAsync(pluginId, expectedRevision)` | Moves the file to the Trash and unloads the plugin |
| `InstallCloudPluginAsync(assetId)` | Installs or updates a plugin the user owns or can edit to its latest published version, and waits for that version to load. If you're debugging the plugin, your working copy still runs in place of the new version until you call `DiscardPluginAsync` on it |
| `UninstallCloudPluginAsync(pluginId)` | Uninstalls an installed cloud plugin, enabled or not, and waits for it to unload. Unsaved changes to it are lost |

`PluginDebugService`:

| Method | Returns and does |
|---|---|
| `DebugPluginAsync(pluginId)` | Loads the plugin as a `Plugin` instance under `PluginDebugService`, whose contents you edit. Returns at once if it's already there. A cloud plugin needs edit access, and its current published version is downloaded into memory. If you already have an unsaved working copy of it, Debug reloads that instead of downloading |
| `ReloadPluginAsync(pluginId)` | Reruns the plugin from its current instances without saving |
| `DiscardPluginAsync(pluginId)` | Throws away unsaved changes and reloads the plugin from its file, or a cloud plugin from its installed version. A plugin that was never saved is removed |
| `SavePluginAsync(pluginId, expectedRevision?)` | `(revision, savedId)`. Writes the instances to the plugin's file without restarting it. Keep `revision` for the next save |

`AssetService`, for publishing:

| Method | Returns |
|---|---|
| `CreateAssetAsync(root, Enum.AssetType.Plugin, { Name = string, Description = string })` | `(Enum.CreateAssetResult, assetId or error message)` |
| `CreateAssetVersionAsync(root, Enum.AssetType.Plugin, assetId)` | `(Enum.CreateAssetResult, version number or error message)` |

`CreateAssetAsync` publishes a plugin for the first time, as a new asset. `CreateAssetVersionAsync` publishes a new version of a plugin you already published.

To publish for a group, add `CreatorType = Enum.AssetCreatorType.Group` and `CreatorId = <group id>` to the `CreateAssetAsync` options. Don't add other options.

Both methods need the experience's "Enable Studio Access to API Services" setting, on the Security page of File > Experience Settings. With it off, they return `Enum.CreateAssetResult.PermissionDenied`. They also need the "CreateAssetAsync Lua API" beta, under File > Beta Features. With it off, they raise "CreateAssetAsync and CreateAssetVersionAsync are not available yet".

## Errors

A failed authoring call raises an error string shaped `"Code: message"`.

```lua
local ok, err = pcall(function()
	PluginDebugService:ReloadPluginAsync(pluginId)
end)
if not ok then
	local code = string.match(err, "^(%w+):")
	-- decide using the table below
end
```

| Code | What to do |
|---|---|
| `FeatureDisabled` | The API is off in this Studio. Tell the user and stop |
| `NotEditDataModel` | The call ran outside the Edit DataModel, such as in a playtest's DataModel. Run it with `datamodel_type: "Edit"` |
| `UserPluginsDisabled` | Studio was started with user plugins disabled. Tell the user |
| `InvalidName` | Pick another name. It must be at most 64 bytes of UTF-8 in composed (NFC) form, with no control characters and none of `<>:"/\|?*`. It can't start with a dot, end with a dot or a space, or be a Windows device name such as `CON` or `COM1` |
| `AlreadyExists` | A plugin or unsaved new plugin already has that name, ignoring case, or Studio couldn't check the Plugins folder. Pick another name, or ask whether to edit the existing one |
| `UnsupportedPlugin` | That method doesn't apply to this plugin. Built-ins can't be debugged or changed, Delete only takes a local plugin, and Uninstall only takes `cloud_<assetId>`. Tell the user |
| `NotDebugging`, `NotLoaded` | Call `DebugPluginAsync` first |
| `EmptyPlugin` | There's nothing to save. Add the plugin's instances first. A `.lua` plugin with an empty `Source` fails this way too |
| `LuaPluginShape` | A `.lua` plugin can only be one `Script` with no children, and its `Source` can't contain NUL characters. Fix that and retry |
| `LoadFailed` | The plugin couldn't load, and the message says why. After a failed Reload, the plugin keeps running what it ran before, and your edits stay in `PluginDebugService`. Fix them and reload |
| `RevisionMismatch` | The file changed since you read its revision, maybe because the user edited it. Look at what changed, and ask before overwriting |
| `NoEditAccess`, `NotOwned`, `NotFound` | The user can't edit or install that plugin, or the id is wrong. Tell the user |
| `LoadTimedOut`, `Unavailable`, `DownloadFailed` | Wait a few seconds and retry once. If it fails again, tell the user. After Delete or Uninstall, `LoadTimedOut` means the removal already happened, so don't retry it |
| `WriteFailed` | The file couldn't be written. Tell the user |

## Where the plugin's instances live

Once loaded, the plugin is a `Plugin` instance under `PluginDebugService`, named after its id. The plugin's content is one root instance inside it. For a new plugin, the root is the `Folder` that `CreatePluginAsync` made, named after the plugin. Put every Script, ModuleScript, and other instance inside the root, because publishing uploads only the root. Studio also adds runtime objects to every `Plugin`, which you leave alone. This helper finds the root:

```lua
local function getPluginRoot(pluginId: string): Instance
	local debuggedPlugin = PluginDebugService:FindFirstChild(pluginId)
	assert(debuggedPlugin, `{pluginId} isn't under PluginDebugService. Call DebugPluginAsync first`)
	local roots = {}
	for _, child in debuggedPlugin:GetChildren() do
		local isRuntimeObject = child:IsA("MultipleDocumentInterfaceInstance") or child:IsA("PluginAction") or child:IsA("PluginMenu")
		if child.Archivable and not isRuntimeObject then
			table.insert(roots, child)
		end
	end
	assert(#roots == 1, "expected the plugin to have exactly one root instance")
	return roots[1]
end
```

An existing plugin can have several top-level instances, which makes this helper fail. To edit one, work on the instances in its `Plugin` directly. To publish one, first move its instances into one Folder, because publishing uploads a single root.

## Write the plugin's code

Plugin code goes in `Script` instances inside the root, and each one gets the `plugin` global. A reload destroys the old copy of the plugin, along with its toolbars, buttons, and widgets, then runs its scripts again. Start from this shape:

```lua
-- add a new section to the plugins tab on the ribbon
local toolbar = plugin:CreateToolbar("Part Counter")
-- add a new button to that section of the ribbon
local toggleButton = toolbar:CreateButton("PartCounterToggle", "Show the part counter", "", "Part Counter")
-- enable the toolbar button, even if the viewport is hidden (e.g. behind a script)
toggleButton.ClickableWhenViewportHidden = true

-- create a new dockable panel for the plugin's UI
-- choose any InitialDockState excluding Float, because a floating panel will open on top of whichever window the user is currently trying to use
local widgetInfo = DockWidgetPluginGuiInfo.new(Enum.InitialDockState.Left, false, false, 300, 200, 200, 120)
local widget = plugin:CreateDockWidgetPluginGui("PartCounterWidget", widgetInfo)
widget.Name = "PartCounterWidget"
widget.Title = "Part Counter"

local countButton = Instance.new("TextButton")
countButton.Name = "CountButton"
countButton.Size = UDim2.new(1, 0, 0, 32)
countButton.Text = "Count selected parts"
countButton.Parent = widget

toggleButton.Click:Connect(function()
	widget.Enabled = not widget.Enabled
end)
widget:GetPropertyChangedSignal("Enabled"):Connect(function()
	toggleButton:SetActive(widget.Enabled)
end)
countButton.Activated:Connect(function()
	local partCount = 0
	for _, instance in game:GetService("Selection"):Get() do
		if instance:IsA("BasePart") then
			partCount += 1
		end
	end
	countButton.Text = `{partCount} parts selected`
end)
```

- Give each toolbar button and widget a fixed id string, so a reload replaces it instead of adding another.
- Name each widget and each control you'll click, as above. A widget instance isn't named after its id, so the name you set is how you find it in `PluginGuiService` when you test.
- Wrap every change the plugin makes to the place in a recording, so the user can undo it: `ChangeHistoryService:TryBeginRecording(name)` before the change, which returns `nil` if it can't record, then `FinishRecording(recording, Enum.FinishRecordingOperation.Commit)` after the change.
- Clean up anything the plugin puts outside itself, such as adornments in the world, in `plugin.Unloading`. Otherwise every reload leaves another copy behind.
- Keep the user's preferences with `plugin:SetSetting(key, value)` and `plugin:GetSetting(key)`.
- Color the UI with `settings().Studio.Theme:GetColor(Enum.StudioStyleGuideColor.MainBackground)` and the other style guide colors, and recolor it on `settings().Studio.ThemeChanged`, so it fits both light and dark themes.

## Check the output

The authoring API doesn't tell you whether the plugin's scripts errored, so read the log. `collectProblemsSince` returns the errors and warnings logged since a time, and `reloadAndCollectProblems` reloads the plugin and returns what the reload logged:

```lua
local function collectProblemsSince(since: number): { string }
	local problems = {}
	local inStackTrace = false
	for _, entry in LogService:GetLogHistory() do
		if entry.timestamp < since then
			continue
		end
		if entry.message == "Stack Begin" then
			inStackTrace = true
		elseif entry.message == "Stack End" then
			inStackTrace = false
		elseif inStackTrace or entry.messageType == Enum.MessageType.MessageError or entry.messageType == Enum.MessageType.MessageWarning then
			table.insert(problems, entry.message)
		end
	end
	return problems
end

local function reloadAndCollectProblems(pluginId: string): { string }
	local since = DateTime.now().UnixTimestampMillis / 1000
	PluginDebugService:ReloadPluginAsync(pluginId)
	task.wait(1)
	return collectProblemsSince(since)
end
```

An error's message often doesn't say where it happened, so the problems include the stack lines Studio logs after it, such as `Script 'user_PartCounter.rbxmx.PartCounter.Main', Line 2`. To check an action that doesn't reload the plugin, like a click in its widget, return `DateTime.now().UnixTimestampMillis / 1000` from a snippet just before the action, then pass that time to `collectProblemsSince` after it.

Debug with `print` generously. Add prints to the plugin, then read the `Enum.MessageType.MessageOutput` entries in the log history after a reload or an action. That's faster and more reliable than working out what happened from the UI, so check the plugin's logic this way before you test its UI (UI should still be checked visually as a final pass). Remove or disable the prints before you save or publish.

## Test a plugin's UI

A plugin that opens a widget needs more than a clean reload. After it loads, test the widget with `list_plugin_guis`, `capture_plugin_gui`, `user_mouse_input`, and `user_keyboard_input`. Reading the widget's instances with Luau isn't enough, because it doesn't show what the user would see. If you don't have `capture_plugin_gui`, ask the `screen_capture` subagent to capture the widget. If you can't capture or click the widget at all, say in your report that you couldn't test the UI.

- A widget usually starts hidden, like the one in "Write the plugin's code". Show it first by setting its `Enabled` to `true` in `PluginGuiService` with Luau.
- Find controls by the names you gave them. A reload replaces the widget, so look it up again after each one. If a control is inside a `ScrollingFrame`, check that it's scrolled into view before you click.
- Use the screenshot to check what the user would see, not to choose where to click.

Click a control at the center this returns, passing the widget's `plugin_gui_id` to `user_mouse_input`:

```lua
local widget = game:GetService("PluginGuiService"):FindFirstChild("PartCounterWidget")
local button = widget:FindFirstChild("CountButton", true) -- replace "CountButton" with the unique control name
local center = button.AbsolutePosition + button.AbsoluteSize / 2
return { x = math.round(center.X), y = math.round(center.Y) }
```

After each action, screenshot the widget again and collect the problems logged since just before it. Fix the plugin, reload, and test the widget again until the UI does what you told the user it would.

## Make a new plugin

1. Unless the user asked you to make it, propose it: give the name you'll create it with, like "PartCounter", and say what it will do. Then wait for them to confirm (see "Confirm first"). Don't call `CreatePluginAsync` before that yes.
2. Create it and load it.

   ```lua
   local pluginId = PluginService:CreatePluginAsync("PartCounter") -- "user_PartCounter.rbxmx"
   PluginDebugService:DebugPluginAsync(pluginId)
   return { pluginId = pluginId, root = getPluginRoot(pluginId):GetFullName() } -- the root is the Folder named "PartCounter"
   ```

3. Write the plugin's scripts inside the root, with your script editing tool or with Luau (see "Write the plugin's code").
4. Run it with `reloadAndCollectProblems(pluginId)`, fix what it reports, and repeat until it works. If it opens a widget, test that widget too, screenshot included (see "Test a plugin's UI").
5. Save it. A new plugin takes no revision.

   ```lua
   local revision = PluginDebugService:SavePluginAsync(pluginId)
   return revision
   ```

   Tell the user it's saved as `PartCounter.rbxmx` in their Plugins folder. Keep `revision` for the next save.

## Add features to a local plugin

1. Find the plugin. `ListLocalPluginsAsync()` lists the ids. If the user's description matches more than one, ask.
2. Read its revision before you change anything, then load it.

   ```lua
   local alreadyLoaded = PluginDebugService:FindFirstChild(pluginId) ~= nil
   local revision = PluginService:GetLocalPluginRevisionAsync(pluginId)
   PluginDebugService:DebugPluginAsync(pluginId)
   return { revision = revision, alreadyLoaded = alreadyLoaded }
   ```

   If `alreadyLoaded` is true, Debug didn't reload the plugin. It may hold someone's unsaved changes, or be older than its file, and saving it would silently replace the newer file. Unless you loaded it yourself earlier in this conversation, ask the user whether to keep what's loaded, and wait for the answer before you edit or save (see "Confirm first"). What's loaded doesn't show whether it differs from the file, and a request to change or save the plugin isn't that answer. If they don't want to keep it, call `PluginDebugService:DiscardPluginAsync(pluginId)` to reload it from its file before you edit.

3. Edit the instances, run `reloadAndCollectProblems(pluginId)`, and repeat until it works. If it opens a widget, test that widget too, screenshot included (see "Test a plugin's UI").
4. Save with the revision you read.

   ```lua
   local newRevision = PluginDebugService:SavePluginAsync(pluginId, "<revision you read>")
   return newRevision
   ```

To throw away the unsaved changes instead, call `PluginDebugService:DiscardPluginAsync(pluginId)`.

If something outside Studio edits the plugin's file while you work, your next save fails with `RevisionMismatch`. When Studio's "Reload local plugins on change" setting is on, Studio also drops your unsaved changes and reloads the plugin from the file, with a line in Output. Look at the plugin again before redoing your changes. Your own saves never restart the plugin.

## Publish a plugin

Before publishing, make sure you have the current root instance using the helper below, inside the publish call itself. A reload replaces the plugin's instances, so a root you looked up before a reload is stale, and publishing it uploads an empty Folder, while still reporting `Success`.

```lua
local function getRootToPublish(pluginId: string): Instance
	local root = getPluginRoot(pluginId)
	local instances = root:GetDescendants()
	table.insert(instances, root)
	for _, instance in instances do
		if instance:IsA("Script") and string.find(instance.Source, "%S") then
			return root
		end
	end
	error(`{root:GetFullName()} has no Script with code, so there's nothing to publish`)
end
```

1. Make sure the plugin works. The latest reload should report no problems.
2. Ask the user to confirm the name and description, and whether it belongs to them or to a group.
3. Publish the root.

   ```lua
   local result, assetIdOrError = AssetService:CreateAssetAsync(getRootToPublish(pluginId), Enum.AssetType.Plugin, {
   	Name = "Part Counter",
   	Description = "Counts the parts in the current selection.",
   })
   if result ~= Enum.CreateAssetResult.Success then
   	error(`Publishing failed: {result.Name}: {assetIdOrError}`)
   end
   return assetIdOrError
   ```

   Tell the user the asset id. If the result is `Enum.CreateAssetResult.PermissionDenied`, the Studio setting from the API section is probably still off, or the user can't publish for that creator. Ask the user to turn the setting on, then try once more, and if it fails again, show them the message. If the call raises "not available yet", the beta from the API section is off. Ask the user to turn it on. Studio has to restart to apply it, and a restart loses unsaved changes, so save first if you can. If the call raises an error about a missing capability, the Assistant isn't allowed to publish in this session. Tell the user and stop.

4. With the user's yes, install the published plugin so it runs from Roblox. Its id is `"cloud_" .. assetId`.

   ```lua
   PluginService:InstallCloudPluginAsync(assetId)
   ```

   If this fails with `NotFound` or `DownloadFailed` right after publishing, Roblox may still be processing the asset. Wait about ten seconds and try again.

5. Now two copies run, the local one and the installed one, and both show their toolbars. Ask the user whether to remove the local copy.
   - A plugin you never saved: `PluginDebugService:DiscardPluginAsync(pluginId)` removes it.
   - A saved plugin: `PluginService:DeleteLocalPluginAsync(pluginId, revision)` moves its file to the Trash.

From now on, change the published plugin through its cloud id, as in the next section.

## Update a published plugin

1. Find the plugin. `ListCloudPluginsAsync()` lists the installed cloud plugin ids. To match the user's description, look up names with `MarketplaceService:GetProductInfoAsync(assetId)`.

   ```lua
   for _, id in PluginService:ListCloudPluginsAsync() do
   	local assetId = tonumber(string.match(id, "^cloud_(%d+)$"))
   	local info = game:GetService("MarketplaceService"):GetProductInfoAsync(assetId)
   	print(id, info.Name, info.Creator.Name)
   end
   ```

2. Load it. If it isn't under `PluginDebugService` yet, this downloads the current published version into memory and writes nothing. If you have an unsaved working copy of it from earlier, Debug reloads that copy instead.

   ```lua
   local pluginId = "cloud_" .. assetId
   local alreadyLoaded = PluginDebugService:FindFirstChild(pluginId) ~= nil
   PluginDebugService:DebugPluginAsync(pluginId)
   return alreadyLoaded
   ```

   If `alreadyLoaded` is true, Debug changed nothing, so you'd edit whatever was loaded before: someone's unsaved changes, or a version older than the latest published one. Unless you loaded it yourself earlier in this conversation, ask the user whether to keep it, or to discard it and update to the latest version, and wait for the answer (see "Confirm first"). For the latter, call `PluginService:InstallCloudPluginAsync(assetId)` to get the latest version, then `PluginDebugService:DiscardPluginAsync(pluginId)` to discard local changes and switch the latest version.

3. Edit the instances inside `getPluginRoot(pluginId)`, run `reloadAndCollectProblems(pluginId)`, and repeat until it works. If it opens a widget, test that widget too, screenshot included (see "Test a plugin's UI").
4. With the user's yes, publish the root as a new version. Like `CreateAssetAsync`, this needs "Enable Studio Access to API Services" and the beta, so handle `PermissionDenied` and "not available yet" the same way (see "Publish a plugin").

   ```lua
   local result, versionOrError = AssetService:CreateAssetVersionAsync(getRootToPublish(pluginId), Enum.AssetType.Plugin, assetId)
   if result ~= Enum.CreateAssetResult.Success then
   	error(`Publishing failed: {result.Name}: {versionOrError}`)
   end
   ```

5. Update the installed plugin to the new version.

   ```lua
   PluginService:InstallCloudPluginAsync(assetId)
   ```

   Install installs the latest published version, but it doesn't replace your working copy. The working copy keeps running in place of the installed version until you call `DiscardPluginAsync` on it. Right after publishing, Roblox can also still report the old version as current, and then Install returns without updating. So discard, which drops the working copy and reloads the plugin from its installed version, and check that your change is there.

   ```lua
   PluginDebugService:DiscardPluginAsync(pluginId)
   -- Look for your change in getPluginRoot(pluginId).
   ```

   If your change isn't there, wait about ten seconds, install again, and check again.

Don't call `SavePluginAsync` on a cloud plugin unless the user wants a local copy. It writes a new local plugin named `<name> (Copy).rbxmx`, returns that copy's id as `savedId`, and leaves the cloud plugin running. Publishing a new version is how a cloud plugin's changes are kept.

## Report

When you finish, tell the user:

- the plugin's name and id, and whether it's saved (and as which file), published (with its asset id), or installed;
- what it does and how to use it, such as which toolbar button opens it;
- any problems the last reload or UI test still reported;
- if you left it saved or installed, that it runs in every Studio session until they uninstall or delete it.
