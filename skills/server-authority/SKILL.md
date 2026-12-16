---
name: server-authority
description: Builds, audits, converts, explains and debugs Roblox gameplay scripts for Server Authority, the client-side prediction model with rollback and resimulation. Use when the user mentions Server Authority, Workspace.AuthorityMode, client-side prediction, rollback, resimulation, misprediction, RunService:BindToSimulation, GetPredictionStatus, SetPredictionMode, IsResimulating or predicted attributes; when they want server-authoritative or cheat-resistant movement, abilities or combat (stopping speed hacks, fly hacks or teleport exploits); or when a Server Authority game shows rubber-banding, snap-back, jitter, characters teleporting back, input that only works on the server, or errors raised inside a BindToSimulation callback. Do not use for purchases, DevProducts, receipts, DataStores, admin commands, or RemoteEvent validation in a game that does not use Server Authority.
---

# Server Authority

Under Server Authority, the server is the only source of truth, and clients are trusted only to report their input. To hide latency, the client **predicts** a few steps ahead. When the server's result differs (a **misprediction**), the client **rolls back** to the server state and **resimulates** the steps again, all in one frame. Code only works if both sides compute the same result from the same input, which is what the rules below guarantee.

How to use this skill: pick a workflow below, and follow its steps in order. The rules and tables before the workflows apply to all of them. The sections after the workflows are reference material: read the one a step points you to.

## Pick a workflow

| The user wants… | Go to |
|---|---|
| A list of problems in an existing game (read-only) | **Workflow: Audit** |
| A new mechanic (dash, sprint, jetpack, weapon, pickup, platform…) | **Workflow: Create** |
| An existing game changed so it works under Server Authority | **Workflow: Convert** |
| A bug fixed: snap-back, jitter, input ignored, an error, works on server only | **Workflow: Debug** |
| A question answered | **Workflow: Explain** |

If two rows fit, ask the user with {ToolNames.QuestionAnswer}.

## Setup check

Create, Convert and Debug start with this check. When Server Authority is off, nothing is predicted and `BindToSimulation` never resimulates, so a playtest proves nothing. Run with {ToolNames.ExecuteLuau} (`datamodel_type = "Edit"`):

```lua
return tostring(workspace.AuthorityMode)
```

If it returns `Enum.AuthorityMode.Server`, setup is done. Anything else means Server Authority is **off**. To turn it on:

1. Tell the user that Server Authority is off. Explain that turning it on also enables `StreamingEnabled` (far-away parts may not be loaded on the client), `Deferred` signals (events fire slightly later), `NextGenerationReplication`, `UseFixedSimulation` and `PlayerScriptsUseInputActionSystem`, and that any of these can change how existing scripts behave. Recommend trying it in a copy of the place (`File > Save to File As...`).
2. Ask with {ToolNames.QuestionAnswer}: "Turn on Server Authority now?" Change nothing without a yes.
3. If yes, run (`datamodel_type = "Edit"`):
   ```lua
   workspace.AuthorityMode = Enum.AuthorityMode.Server
   return tostring(workspace.AuthorityMode)
   ```
   It must return `Enum.AuthorityMode.Server`. If the script fails, ask the user to select **Workspace** in the Explorer and set **AuthorityMode** to **Server** in the Properties window.
4. If no: the work cannot be verified in a playtest. Tell the user, and ask whether to continue anyway.

A Studio playtest with one client tests the local player only. Remote players and real latency need **Test > Clients and Servers** with 2+ players. Say so in any report that relies on a solo playtest.

## The four rules

1. **Shared simulation.** All gameplay runs from one ModuleScript, `ReplicatedStorage.Simulation`. Under it, a `Script` named `Client` with `RunContext = Client` and a `Script` named `Server` with `RunContext = Server` each contain only `require(script.Parent).Start()`, and `Start()` makes the game's one `RunService:BindToSimulation()` call. Mechanics live in group ModuleScripts under it (`PlayerMovement`, `Enemies`…), with related mechanics together in one file. Gameplay state changes ONLY in **the simulation**:
   - functions bound with `BindToSimulation` (or `BindToAnimation`)
   - `InputAction.StateChanged` handlers, for actions under a Player
   - `BasePart.Touched` handlers used for gameplay
   - any function those call

   Never update gameplay in `Heartbeat`, `RenderStepped`, `Stepped`, `while ... task.wait()` loops, `task.delay` callbacks, or LocalScripts. Cosmetics (particles, sounds, UI, smoothing) stay OUT of the simulation, in client renderers that read attributes. Use the **Simulation template** instead of writing the structure yourself.
2. **Prediction.** On the client, only predicted instances are simulated. Skip an instance when `RunService:GetPredictionStatus(instance) == Enum.PredictionStatus.None`. Anchored parts are never predicted automatically, so force them on. See **Prediction**.
3. **State in attributes.** Luau variables are NOT rolled back. Every value that changes during play and affects gameplay (fuel, stamina, cooldown end times, "is dashing", ammo, health, "was the key held last step") lives in an **Attribute on a predicted instance**. Read it at the start of the step with a default, and write it back at the end, every step. Use the player's HumanoidRootPart for per-player state, and the part itself for per-object state. Constants (`DASH_SPEED = 80`) and service references can be Luau variables. **Never** store state on the Player: `player:SetAttribute` works, but the Player is never predicted, so it never rolls back. See **State and attributes**.
4. **Input through InputActions.** Read gameplay input only with `action:GetState()` (or `StateChanged`) on an `InputAction` inside an `InputContext` parented under the Player. Read it for EVERY player, not only `LocalPlayer`. Never use `UserInputService` or `ContextActionService` for gameplay. See **Input**.

Some events are better left **unpredicted** (a kill, a death, a goal, a round ending), because undoing a wrong prediction looks bad. Guard that code with `if RunService:IsServer() then`. The client sees it one round trip late, but never has to undo it. That code must still follow the table below.

## Inside a simulation callback: what works

This applies to all code in the simulation, on BOTH client and server. These results were measured in Studio 0.748.

| Allowed | Errors (fix: **Doing forbidden things correctly**) | No error, but WRONG (fails silently) |
|---|---|---|
| Reading any property (`Humanoid.Health`, `Name`, `player.Character`…) | Writing `Humanoid.Health`, `Transparency`, `Color` | `math.random()`, `Random.new()` with no seed |
| Writing `Humanoid.WalkSpeed`, `BasePart.CFrame`, `Anchored`, `AssemblyLinearVelocity` | `Humanoid:TakeDamage()` | `tick()`, `os.time()`, `os.clock()`: use `time()` |
| `BasePart:ApplyImpulse()` | `Instance:Destroy()` | `task.wait()`, `wait()`, `task.delay()`, `WaitForChild()`: never yield |
| `SetAttribute` / `GetAttribute` on a part, Humanoid or Model | Writing `Name` or `Parent` on an instance already in the game | `SetAttribute` on a Player (never rolled back) |
| `Instance.new()` / `Clone()`: set properties, then `Parent` it | Writing `Name` after the new instance is parented | |
| `Animator:LoadAnimation()`, `AnimationTrack:Play()` / `Stop()` | `Sound:Play()` | |
| `time()`, `RunService:IsServer()`, `RunService:IsResimulating()` | `RunService:SetPredictionMode()` (wrap it in `task.defer`) | |
| | `RemoteEvent:FireServer()` / `FireClient()` / `FireAllClients()` | |
| | `Humanoid:EquipTool()` / `UnequipTools()` | |

For a member not in this table, check the Roblox engine reference for the **Simulation Access** label. Only labelled members may be written or called. If you cannot check, say the call is unverified. Do not guess.

Code OUTSIDE the simulation (`Start()`, `PlayerAdded`, `RenderStepped` renderers, `PostSimulation`, ordinary Scripts) has none of these limits. Never report outside code as a problem using this table.

## Doing forbidden things correctly

The method is always the same: **inside** the simulation, write the intent or result to an attribute. **Outside** it, read the attribute and do the forbidden thing: on the server in a `RunService.PostSimulation` handler for authoritative changes, or on the client in `RunService.RenderStepped` for cosmetics. Connect those handlers once, in the group's `Start()`.

**Health and damage.** Keep health in a `Health` attribute on the HumanoidRootPart. Change it only in the simulation, and copy it to the Humanoid on the server.

```lua
-- Inside the simulation
local function damage(targetRoot: BasePart, humanoid: Humanoid, amount: number)
	if RunService:GetPredictionStatus(targetRoot) == Enum.PredictionStatus.None then return end
	local health = targetRoot:GetAttribute("Health") or humanoid.MaxHealth -- reading Health is allowed
	targetRoot:SetAttribute("Health", math.max(0, health - amount))
end

-- In the group's Start(), server only, OUTSIDE the simulation
if RunService:IsServer() then
	RunService.PostSimulation:Connect(function()
		for _, player in Players:GetPlayers() do
			local character = player.Character
			local root = character and character:FindFirstChild("HumanoidRootPart")
			local humanoid = character and character:FindFirstChildOfClass("Humanoid")
			if root == nil or humanoid == nil then continue end
			local health = root:GetAttribute("Health")
			if health ~= nil and humanoid.Health ~= health then
				humanoid.Health = health
			end
		end
	end)
end
```

The attribute is now the source of truth. Do healing and regeneration in the simulation as well, or the next `PostSimulation` overwrites them. On the client, other players' characters are usually `None`, so hits on them apply on the server only. That is intended. Death stays server-only.

**Destroying or reparenting.** In the simulation, call `x:SetAttribute("Removed", true)`, and have every simulation loop skip instances where `Removed` is true. A server `PostSimulation` handler then destroys them (or sets `Parent`, with the destination stored in an attribute). The rocket launcher example does this.

**Transparency, Color, sounds, particles.** Write the gameplay state (`coin:SetAttribute("IsPickedUp", true)`). A Client Script renderer compares it each `RenderStepped` with what it last showed, then plays or undoes the effect. If a rollback resets the attribute, the renderer undoes the effect too. See the coin example. For one-off effects such as explosions, see SimulationEvents.

**Random numbers.** Make a fresh seeded `Random` each time, from data both sides share. Measured: the same seed gives the same values on client and server. Never keep a `Random` object between steps.

```lua
local function stepRandom(salt: number): Random
	local step = math.floor(time() * 60 + 0.5) -- time() is synchronized and rolls back
	return Random.new(step * 1000003 + salt) -- salt: player.UserId, or a number stored in an attribute
end
```

**Timers and delays.** Store an end time from `time()` in an attribute, and compare against it each step:

```lua
local now = time()
if dashPressed and now >= (root:GetAttribute("DashReadyAt") or 0) then
	root:SetAttribute("DashEndsAt", now + 0.2)
	root:SetAttribute("DashReadyAt", now + 1.5)
end
local dashing = now < (root:GetAttribute("DashEndsAt") or 0)
```

To find a child that may not exist yet, use `FindFirstChild` and skip this step if it returns nil.

**RemoteEvents.** Never fire them in the simulation. Player input belongs in an InputAction. Server-to-client notices (score changed, round over) are fired outside the simulation, for example in `PostSimulation` after reading an attribute. RemoteEvents are not ordered relative to attribute and property replication.

**SetPredictionMode.** Inside the simulation, use `task.defer(function() RunService:SetPredictionMode(x, Enum.PredictionMode.On) end)`. In startup code, call it directly.

**Creating instances** is allowed (instance stitching: the client's copy merges with the server's). Set every property, including `Name`, BEFORE `Parent`. Parent it in the same step it was created, then make physics calls:

```lua
local rocket = rocketTemplate:Clone()
rocket.Name = "Rocket"
rocket.CFrame = CFrame.new(position, position + direction)
rocket:SetAttribute("SpawnedAt", time())
rocket.Parent = rocketsFolder
rocket:ApplyImpulse(direction.Unit * speed)
```

## Prediction

| Instance | Predicted on the client? |
|---|---|
| The local player's HumanoidRootPart, Humanoid and Animator | Always |
| An **unanchored** part near the local character (`PredictionMode.Automatic`, the default) | Yes, once it is inside the simulation radius. The whole assembly is predicted together: everything joined by welds, joints or constraints, plus its parent Model and any Humanoid in it |
| An **anchored** part (coins, moving platforms, doors, triggers) | **No.** Measured: an anchored coin and platform 3.5 studs away stayed `None`. Force it on |
| Another player's character | No, unless forced on |
| A Folder, Model or other non-BasePart | No, unless forced on |
| A Player, or anything not under Workspace | Never |
| Anything, on the server | The status is always `Authoritative` |

If an instance is not predicted, a correct simulation skips it on the client. The mechanic then runs only on the server, and the client sees it one round trip late. It works, but it does not feel instant.

**Force prediction on** from the client (on the server it does nothing):

```lua
-- In Start() or another startup path, OUTSIDE the simulation: call directly. This is correct; do not flag it.
if RunService:IsClient() then
	RunService:SetPredictionMode(part, Enum.PredictionMode.On)
end
```

Inside the simulation, wrap it in `task.defer` (see above). The modes are `Automatic` (default), `On` and `Off`. Predict as few instances as you can: each one costs client CPU on every resimulation.

**Skip instances that are not predicted.** Check every instance the simulation WRITES to. In a pickup, that means both the player's root and the touched part:

```lua
if RunService:GetPredictionStatus(instance) == Enum.PredictionStatus.None then continue end
```

Whether something is predicted cannot be proven from source. Check it at runtime with probe 1 (in **Workflow: Debug**).

## State and attributes

- An attribute replicates, and so syncs for prediction, only if it is among the **first 64 attributes** on its instance, its name is **50 characters or fewer**, and (for strings) its value is **50 characters or fewer**. Breaking a limit desyncs with no error.
- Adding or removing attributes, or changing their type, costs more bandwidth than changing a value. Create each attribute once and keep its type fixed.
- Write attributes on predicted instances only from inside the simulation.
- `GetState()` returns only the current input state. To detect a new press, store the previous state:

```lua
local held = action:GetState()
local wasHeld = root:GetAttribute("DashWasHeld") == true
root:SetAttribute("DashWasHeld", held)
local justPressed = held and not wasHeld
```

## Input

```
Player
└── InputContext        ("GameplayContext": ONE for the whole game)
    ├── InputAction     (one per intent, e.g. "DashAction"; Type = Bool)
    │   ├── InputBinding  (KeyCode = Enum.KeyCode.Q)
    │   └── InputBinding  (KeyCode = Enum.KeyCode.ButtonB)
    └── InputAction     ("SprintAction", …: every group's actions share this context)
```

The InputContext must be a **descendant of the Player**. That is how the engine knows which client owns it, sends its state to the server, and replays it during resimulation. A context in ReplicatedStorage, StarterGui or Workspace delivers nothing to the simulation.

Exact names. Do not invent others:
- `InputAction.Type`: `Enum.InputActionType.Bool`, `Direction1D`, `Direction2D`, `Direction3D`, `ViewportPosition`. `GetState()` returns a boolean, number, `Vector2` or `Vector3` to match.
- `InputBinding.KeyCode`: for example `Enum.KeyCode.Q`, `LeftShift`, `Space`, `ButtonA`, `ButtonB`, `MouseLeftButton` (NOT `MouseButton1`).
- `InputBinding.Type`: `Enum.InputBindingType.Automatic` (the default; real hardware) or `Scriptable` (only `binding:Fire(value)` from a script drives it).
- For touch buttons, composite WASD bindings or priorities, use the `input-action-system` skill.

**Create the context in code, on the server, for players already in the game AND future players.** The entry module in the **Simulation template** does this, adding every action that the groups declare. Do not create a separate InputContext per mechanic or per group. Without the `GetPlayers()` loop, players who joined before `Start()` ran (often the Studio test player) never get the context, and their input does nothing. If the user prefers to edit bindings in Studio, build the `GameplayContext` template in `ReplicatedStorage.Inputs` yourself with {ToolNames.ExecuteLuau}, and change `ensureInputContext` to `Clone()` it under each player instead. The **Input Action Manager** (`Window > Input > Input Action Manager`) edits it visually. Never end a task with "set up the input yourself" and no steps.

**Built-in actions.** With `PlayerScriptsUseInputActionSystem` on (Server Authority turns it on), the default controls give every player their own actions, including one named **`JumpAction`**. Never give a custom action a built-in name. Never find a custom action with `player:FindFirstChild(name, true)`, because that can return a built-in action. Look it up by path in the shared context: the entry module passes `context` to each group, so use `context:FindFirstChild("DashAction")`. Reading the built-in `JumpAction` on purpose (a double jump, a jetpack on the jump key) is fine. To see which actions exist, use probe 3.

**Computed input** (such as the mouse's world position): use a `Scriptable` binding. A Client Script calls `binding:Fire(value)` each frame, outside the simulation, and the simulation reads `GetState()`. See the RaycastInput example.

**Validate input.** Clients control input values. Reject NaN, infinity and out-of-range values before use:

```lua
local function validMove(v: Vector2): boolean
	local m = v.Magnitude
	return m == m and m <= 1 and math.abs(v.X) <= 1 and math.abs(v.Y) <= 1 -- m == m is false for NaN
end
```

## Simulation template

All Server Authority gameplay goes through **one** entry module, with mechanics in **group** modules under it:

```
ReplicatedStorage
└── Simulation                 (ModuleScript: the entry module below; you rarely edit it)
    ├── Client                 (Script, RunContext = Client): require(script.Parent).Start()
    ├── Server                 (Script, RunContext = Server): require(script.Parent).Start()
    ├── PlayerMovement         (ModuleScript: a group, e.g. sprint + double jump + dash)
    └── Enemies                (ModuleScript: a group, e.g. enemy movement + enemy attacks)
```

- **Group related mechanics in one file.** Mechanics that act on the same things, or are tuned together, share a group: sprint, double jump and dash go in `PlayerMovement`; enemy AI in `Enemies`; weapons in `Combat`. Add a mechanic to an existing group when it fits. Make a new group only for a new area of the game. Do not make a group per mechanic.
- **One InputContext for the whole game**, `GameplayContext`, created under every player by the entry module. Each group declares the actions it needs in its `Actions` list, and the entry module adds them. Action names must be unique across all groups (`SprintAction`, `DashAction`), and never a built-in name such as `JumpAction`.
- **One `BindToSimulation`.** The entry module loops over the predicted players and calls each group in the order of its `GROUPS` list, then calls each group's per-object `Simulate`.

### Entry module (ReplicatedStorage/Simulation)

Copy this as written. Its only line to change is the `GROUPS` list.

```lua
--!strict
-- ReplicatedStorage/Simulation (ModuleScript)
-- The ONE entry point for all Server Authority gameplay. Started by its Client and Server child Scripts.
-- Mechanics do NOT go here: they go in the group modules listed in GROUPS.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local CONTEXT_NAME = "GameplayContext"

-- Every group module, in the order they run each step. To add a group, add one require line.
local GROUPS: { any } = {
	require(script.PlayerMovement), -- REPLACE / extend: require(script.Enemies), ...
}

local module = {}

----------------------------------------------------------------------
-- Input: one shared InputContext per player, holding every group's actions.
-- Runs on the server, OUTSIDE the simulation.
----------------------------------------------------------------------
local function ensureInputContext(player: Player)
	local context = player:FindFirstChild(CONTEXT_NAME)
	local isNew = context == nil
	if context == nil then
		context = Instance.new("InputContext")
		context.Name = CONTEXT_NAME
	end
	assert(context ~= nil)
	for _, group in GROUPS do
		for _, spec in group.Actions or {} do
			if context:FindFirstChild(spec.Name) == nil then
				local action = Instance.new("InputAction")
				action.Name = spec.Name
				action.Type = spec.Type
				for _, key in spec.Keys do
					local binding = Instance.new("InputBinding")
					binding.KeyCode = key
					binding.Parent = action
				end
				action.Parent = context
			end
		end
	end
	if isNew then
		context.Parent = player
	end
end

local function checkActionNames()
	local seen = {}
	for _, group in GROUPS do
		for _, spec in group.Actions or {} do
			assert(not seen[spec.Name], "Two groups declare the action " .. spec.Name .. ": names must be unique")
			assert(spec.Name ~= "JumpAction", "JumpAction is a built-in action name: pick another")
			seen[spec.Name] = true
		end
	end
end

----------------------------------------------------------------------
-- Simulation: runs on client and server, and again on every resimulation.
----------------------------------------------------------------------
function module.Simulate(deltaTime: number)
	for _, player in Players:GetPlayers() do -- every player, not only LocalPlayer
		local character = player.Character
		if character == nil then continue end
		local root = character:FindFirstChild("HumanoidRootPart") :: BasePart?
		local humanoid = character:FindFirstChildOfClass("Humanoid")
		local context = player:FindFirstChild(CONTEXT_NAME)
		if root == nil or humanoid == nil or context == nil then continue end -- not ready yet: skip, never wait
		-- Rule 2: on the client, skip characters that are not predicted (usually other players).
		if RunService:GetPredictionStatus(root) == Enum.PredictionStatus.None then continue end
		for _, group in GROUPS do
			if group.SimulatePlayer then
				group.SimulatePlayer(player, humanoid, root, context, deltaTime)
			end
		end
	end
	for _, group in GROUPS do
		if group.Simulate then
			group.Simulate(deltaTime)
		end
	end
end

----------------------------------------------------------------------
-- Start: runs once on each side. NOT part of the simulation, so it has no restrictions.
----------------------------------------------------------------------
function module.Start()
	checkActionNames()
	for _, group in GROUPS do
		if group.Start then
			group.Start()
		end
	end
	if RunService:IsServer() then
		Players.PlayerAdded:Connect(ensureInputContext)
		for _, player in Players:GetPlayers() do -- players who joined before Start() ran
			ensureInputContext(player)
		end
	end
	-- Optional: pass Enum.StepFrequency.Hz60 as the second argument for fast mechanics. Default is 30 Hz.
	RunService:BindToSimulation(module.Simulate)
end

return module
```

### Group template (ReplicatedStorage/Simulation/PlayerMovement)

**Start every new group from this code.** Replace every line marked `REPLACE`. To add a mechanic to an existing group, add its action to `Actions`, add one `local function`, and call it from `SimulatePlayer` (for player mechanics) or `Simulate` (for everything else).

```lua
--!strict
-- ReplicatedStorage/Simulation/PlayerMovement (ModuleScript): a GROUP of related mechanics.
-- REPLACE the name and contents for other groups (Enemies, Combat, ...).
--
-- A group returns a table with any of these. The entry module calls them:
--   Actions          the input actions this group needs; added to the shared GameplayContext
--   Start()          one-time setup on BOTH sides, OUTSIDE the simulation (force prediction on,
--                    connect PostSimulation handlers). No restrictions here.
--   SimulatePlayer(player, humanoid, root, context, deltaTime)
--                    each step, for each predicted player. INSIDE the simulation.
--   Simulate(deltaTime)
--                    each step, once, for things that are not players (enemies, projectiles,
--                    platforms). INSIDE the simulation: skip instances whose status is None.
--
-- Inside the simulation: no os.time/tick, no math.random, no task.wait/WaitForChild,
-- no Health writes, no Destroy, no Sound:Play, no RemoteEvents. See the table in this skill.

local RunService = game:GetService("RunService")

local group = {}

-- Constants are fine as Luau variables: they never change during play.
local WALK_SPEED = 16
local SPRINT_SPEED = 26        -- REPLACE: tuning values go here
local DASH_COOLDOWN = 1.0      -- REPLACE

-- Input this group needs. Names must be unique across ALL groups, and never "JumpAction".
group.Actions = {
	{ Name = "SprintAction", Type = Enum.InputActionType.Bool, Keys = { Enum.KeyCode.LeftShift, Enum.KeyCode.ButtonL3 } },
	{ Name = "DashAction", Type = Enum.InputActionType.Bool, Keys = { Enum.KeyCode.Q, Enum.KeyCode.ButtonB } }, -- REPLACE
}

-- Look actions up by name in the shared context. Never use a recursive FindFirstChild.
local function getAction(context: Instance, name: string): InputAction?
	return context:FindFirstChild(name) :: InputAction?
end

----------------------------------------------------------------------
-- Mechanic: sprint (HOLD a key).
-- No attribute needed: WalkSpeed is a Simulation Access property on the predicted Humanoid,
-- so it is already synchronized and rolled back.
----------------------------------------------------------------------
local function simulateSprint(humanoid: Humanoid, context: Instance)
	local action = getAction(context, "SprintAction")
	if action == nil then return end
	local sprinting = action:GetState() == true
	humanoid.WalkSpeed = if sprinting then SPRINT_SPEED else WALK_SPEED
end

----------------------------------------------------------------------
-- Mechanic: dash (PRESS a key, with a cooldown).  REPLACE with your mechanic.
-- Changing state (last step's key state, cooldown end time) lives in attributes on the root.
-- Prefix each mechanic's attributes with its name so they never collide.
----------------------------------------------------------------------
local function simulateDash(root: BasePart, context: Instance)
	local action = getAction(context, "DashAction")
	if action == nil then return end

	-- 1. READ input and state. Every changing value comes from an attribute, with a default.
	local held = action:GetState() == true
	local wasHeld = root:GetAttribute("DashWasHeld") == true
	local readyAt = root:GetAttribute("DashReadyAt") or 0
	local now = time() -- synchronized clock; never os.time() or tick()

	-- 2. DECIDE what happens.
	if held and not wasHeld and now >= readyAt then
		-- REPLACE: the effect, using only allowed writes, e.g.
		-- root:ApplyImpulse(root.CFrame.LookVector * root.AssemblyMass * 50)
		readyAt = now + DASH_COOLDOWN
	end

	-- 3. WRITE every changed value back, every step.
	root:SetAttribute("DashWasHeld", held)
	root:SetAttribute("DashReadyAt", readyAt)
end

----------------------------------------------------------------------
-- Called by the entry module.
----------------------------------------------------------------------
function group.SimulatePlayer(player: Player, humanoid: Humanoid, root: BasePart, context: Instance, deltaTime: number)
	simulateSprint(humanoid, context)
	simulateDash(root, context)
	-- Add each new movement mechanic here, one call per mechanic.
end

-- Optional. Uncomment for things that are not players. Example shape for an Enemies group:
-- function group.Simulate(deltaTime: number)
-- 	for _, enemy in workspace.Enemies:GetChildren() do
-- 		local enemyRoot = enemy:FindFirstChild("HumanoidRootPart") :: BasePart?
-- 		if enemyRoot == nil then continue end
-- 		if RunService:GetPredictionStatus(enemyRoot) == Enum.PredictionStatus.None then continue end
-- 		-- read attributes, decide, write attributes
-- 	end
-- end

-- Optional. One-time setup, OUTSIDE the simulation.
function group.Start()
	-- e.g. force prediction on anchored parts this group moves (client only):
	-- if RunService:IsClient() then RunService:SetPredictionMode(somePart, Enum.PredictionMode.On) end
	-- e.g. server-only PostSimulation handlers (see "Doing forbidden things correctly").
end

return group
```

## Anti-patterns

**Scope.** Rows marked **Inside only** are problems only in code that runs in the simulation. Before you flag one, follow the function's callers until you know whether a simulation callback reaches it. If you cannot tell, the finding is **Needs review**.

| # | Bad pattern (search for this) | Scope | Why it breaks | Fix |
|---|---|---|---|---|
| A1 | `UserInputService` / `ContextActionService` changing gameplay state | Anywhere | Not sent to the server, not replayed | An InputAction under the Player. UIS is fine for UI, camera, cosmetics, or feeding a Scriptable binding |
| A2 | Gameplay updated in `Heartbeat`, `RenderStepped`, `Stepped`, or a `while ... task.wait()` loop | Anywhere | Not in the simulation, so not resimulated | `BindToSimulation`. Renderers that only READ attributes are fine |
| A3 | A LocalScript or Client Script writing to the character (`WalkSpeed`, `ApplyImpulse`, `AssemblyLinearVelocity`, `CFrame`) | Anywhere | The server never runs it and the client does not own the character, so the server undoes it | Move it into a group module (**Simulation template**) |
| A4 | Gameplay state in a Luau variable that changes during play | Inside only | Not rolled back | An attribute on a predicted instance |
| A5 | `os.time()`, `tick()`, `os.clock()` | Inside only | Not synchronized. **No error** | `time()` |
| A6 | `math.random()`, unseeded `Random.new()`, or a `Random` kept between steps | Inside only | Different numbers on each side. **No error** | A seeded `Random` made each step |
| A7 | `task.wait`, `wait`, `WaitForChild`, `task.delay` for gameplay timing | Inside only | Yields are not replayed. **No error** | A `time()` timer in an attribute |
| A8 | Writing `Humanoid.Health`, or `TakeDamage()` | Inside only | **Errors** | A `Health` attribute, applied on the server in `PostSimulation` |
| A9 | `Destroy()`, or setting `Parent` on an existing instance | Inside only | **Errors** | A `Removed` attribute, handled on the server in `PostSimulation` |
| A10 | Writing `Transparency`, `Color` or `Name`; `Sound:Play()`; creating particles | Inside only | **Errors**, or replays on every resimulation | An attribute, plus a client renderer |
| A11 | `SetPredictionMode` not in `task.defer` | Inside only | **Errors** | `task.defer`. A startup call is correct: do NOT flag it |
| A12 | `FireServer` / `FireClient` / `FireAllClients` | Inside only | **Errors** | Fire outside the simulation, or use an attribute or InputAction |
| A13 | `OnServerEvent` / `OnClientEvent` handler changing predicted gameplay (moving a character, starting an ability) | Anywhere | Not predicted (input lag), and not ordered with replication | Usually an InputAction. A server-only discrete event (score, round end) is fine: **Needs review** |
| A14 | `EquipTool()` / `UnequipTools()` | Inside only | **Errors** | Weld a model to the character, and track `Equipped` in an attribute |
| A15 | `player:SetAttribute` for simulation state | Inside only | The Player never rolls back | Store it on the HumanoidRootPart |
| A16 | A loop writing to instances without a `GetPredictionStatus` check | Inside only | The client writes to instances it does not predict | Skip `None` |
| A17 | A mechanic on an anchored part with no `SetPredictionMode(..., On)` | Anywhere | Only the server runs it (one round trip late) | Force it on from the client in the group's `Start()` |
| A18 | A custom action found with `FindFirstChild(name, true)`, or named like a built-in (`JumpAction`) | Anywhere | Can get the built-in action | A unique name in `GameplayContext`, looked up by path |

**Traps: do NOT flag these.** Mark them **Compliant**:
- `os.time()` / `tick()` in DataStore, analytics, leaderboard, daily-reward or other non-simulation code.
- `SetPredictionMode` called directly in `Start()`, `PlayerAdded`, `DescendantAdded` or a Client Script.
- `UserInputService` that only feeds a Scriptable binding, moves the camera, or drives UI.
- `RenderStepped` code that only reads attributes and changes cosmetics.
- A server `PostSimulation` handler that destroys instances or writes `Humanoid.Health` from an attribute.
- `task.defer` around `SetPredictionMode` or an effect, inside the simulation.
- Luau variables holding constants, service references, or renderer-only state.

## Workflow: Audit

**This workflow is read-only.** Never edit anything.

1. **List the scripts.** Run with {ToolNames.ExecuteLuau} (`datamodel_type = "Edit"`):
   ```lua
   local lines = {}
   for _, s in game:GetDescendants() do
   	if s:IsA("LuaSourceContainer") then
   		local kind = s.ClassName
   		if s:IsA("Script") and not s:IsA("LocalScript") then
   			kind = "Script(RunContext=" .. s.RunContext.Name .. ")"
   		end
   		table.insert(lines, s:GetFullName() .. "  " .. kind)
   	end
   end
   table.sort(lines)
   return table.concat(lines, "\n")
   ```
   Skip Roblox-provided code (`PlayerModule` and similar) unless the user changed it.
2. **Search.** With {ToolNames.GrepSearch}, search for: `UserInputService`, `ContextActionService`, `Heartbeat`, `RenderStepped`, `Stepped`, `task.wait`, `wait(`, `task.delay`, `WaitForChild`, `LocalPlayer`, `WalkSpeed`, `ApplyImpulse`, `AssemblyLinearVelocity`, `CFrame`, `BindToSimulation`, `StateChanged`, `Touched`, `os.time`, `tick(`, `os.clock`, `math.random`, `Random.new`, `Health`, `TakeDamage`, `Destroy`, `.Parent =`, `Transparency`, `:Play()`, `SetPredictionMode`, `GetPredictionStatus`, `FireServer`, `FireClient`, `OnServerEvent`, `EquipTool`, `SetAttribute`, `Anchored`. Read every script with hits using {ToolNames.ReadFile}. Group the code into **mechanics**: one player-facing feature each (sprint, dash, coin pickup, moving platform, damage, weapon).
3. **Mark each function with hits as Inside, Outside or Unknown.** Inside means it is passed to `BindToSimulation` or `BindToAnimation`, connected to `StateChanged` or a gameplay `Touched`, or called by one of those. Outside is everything else: `Start()`, top-level code, `PlayerAdded`, renderers, `PostSimulation`, DataStore scripts, and any script that never binds to the simulation. Unknown means you could not trace it.
4. **Check each mechanic** against A1–A18. Apply Inside-only rows to Inside code only. Check the Traps list before every finding. Then answer these judgment questions, which you usually cannot prove from source:
   - J1: Is every changing gameplay value read from and written back to an attribute?
   - J2: Is every instance it writes to really predicted on the client (anchored parts never are)?
   - J3: Does every loop skip `None`?
   - J4: Does it write or call anything not in the **Inside a simulation callback** table?
5. **Confidence.** **High**: an A-row match you can see plainly, in code you KNOW is Inside (for Inside-only rows). **Needs review**: J1–J4, anything in Unknown code, and A13. A Traps item is never a finding.
6. **Report.** One row per finding. A mechanic with no findings gets one row saying "Compliant".

   | Mechanic | Script (full path) | Script type | Inside/Outside | Row | What is wrong | Symptom the player sees | Fix | Confidence |
   |---|---|---|---|---|---|---|---|---|

   Under the table, if you already know whether Server Authority is on (from the user, or the one-line check in **Setup check**), say so; if it is off, nothing in the game is predicted yet. List what needs a runtime check (every J2 finding), offer to run probe 1 in a playtest, and offer **Workflow: Convert** to apply the fixes.

## Workflow: Create

1. **Setup.** Do the **Setup check**. If Server Authority is off, turn it on first.
2. **Find the existing structure.** Run with {ToolNames.ExecuteLuau} (`datamodel_type = "Edit"`):
   ```lua
   local sim = game:GetService("ReplicatedStorage"):FindFirstChild("Simulation")
   if sim == nil then return "NO Simulation module yet" end
   local lines = {"ReplicatedStorage.Simulation children:"}
   for _, child in sim:GetChildren() do
   	table.insert(lines, "  " .. child.Name .. " (" .. child.ClassName .. ")")
   end
   return table.concat(lines, "\n")
   ```
   If groups exist, read the entry module and every group with {ToolNames.ReadFile}. Note their action names, which must stay unique, and their attribute names.
3. **Design.** If the user has not described the mechanic, ask. Then show this filled in, and ask "Build it like this?". Wait for a yes.
   ```
   Mechanic:            <one sentence>
   Group:               <existing group it joins, e.g. PlayerMovement> OR <new group name, and why no existing group fits>
   Input:               <ActionName> (<InputActionType>), keyboard <key>, gamepad <button>   (added to GameplayContext)
   State (attributes):  <Name>: <type>, on <instance>, default <value>   (one line each, prefixed with the mechanic name)
   Writes per step:     <allowed properties/methods only>
   Predicted instances: <local character; anchored parts to force On>
   Server-only:         <applying Health, destroying, or "none">
   Cosmetics (client):  <renderer effects, or "none">
   ```
   Pick the group by what the mechanic acts on: player movement abilities go in `PlayerMovement`, enemy behavior in `Enemies`, weapons in `Combat`. Every write must be in the Allowed column. Every item from the Errors column needs its pattern from **Doing forbidden things correctly**.
4. **Write the code.**
   - **No Simulation yet:** use the entry module exactly as written in the **Simulation template**. Write the first group from the group template, replace every `REPLACE` line, and set `GROUPS` to require it.
   - **Joining an existing group:** add the action to that group's `Actions`, add one `local function simulate<Mechanic>`, and call it from `SimulatePlayer` (or from `Simulate` for non-player things). Do not touch the other mechanics in the file.
   - **A new group in an existing Simulation:** write it from the group template, then add `require(script.<GroupName>),` to `GROUPS` in the entry module.
   - In every case: for anchored parts, add a client `SetPredictionMode(..., On)` in the group's `Start()` (see the coin example). Put Health and Destroy in a server `PostSimulation` handler connected in the group's `Start()`, and cosmetics in a separate Client Script renderer.
5. **Self-check every line of the simulation functions.** Fix any failure before continuing:
   - [ ] No `os.time`, `tick`, `os.clock`, `math.random`, or unseeded `Random.new`
   - [ ] No `task.wait`, `wait`, `task.delay`, `WaitForChild`
   - [ ] No `Health` write, `TakeDamage`, `Destroy`, `Parent` change on an existing instance, `Transparency` / `Color` / `Name` write, `Sound:Play`, RemoteEvent fire, `EquipTool`
   - [ ] `SetPredictionMode` in the simulation is in `task.defer`
   - [ ] No Luau variable changes during play, and no `player:SetAttribute`
   - [ ] Every instance written to is skipped when `None`
   - [ ] Player mechanics are called from `SimulatePlayer` (the entry module covers every player)
   - [ ] The action is in `Actions`, has a unique name, and is found with `context:FindFirstChild(name)`
   - [ ] No new InputContext and no new `BindToSimulation`: there is only one of each, in the entry module
6. **Apply.**
   - **Editing an existing group or the `GROUPS` list:** use {ToolNames.MultiEdit}.
   - **Creating modules:** run this with {ToolNames.ExecuteLuau} (`datamodel_type = "Edit"`). It creates `Simulation`, with its Client and Server scripts, only if it is missing, and then adds the group:
   ```lua
   local ReplicatedStorage = game:GetService("ReplicatedStorage")
   local ENTRY_SOURCE = [==[
   -- REPLACE with the entry module source (only used if Simulation does not exist yet)
   ]==]
   local GROUP_NAME = "PlayerMovement" -- REPLACE
   local GROUP_SOURCE = [==[
   -- REPLACE with the group module source
   ]==]

   local sim = ReplicatedStorage:FindFirstChild("Simulation")
   local created = {}
   if sim == nil then
   	sim = Instance.new("ModuleScript")
   	sim.Name = "Simulation"
   	sim.Source = ENTRY_SOURCE
   	for _, side in {"Client", "Server"} do
   		local starter = Instance.new("Script")
   		starter.Name = side
   		starter.RunContext = Enum.RunContext[side]
   		starter.Source = "require(script.Parent).Start()\n"
   		starter.Parent = sim
   	end
   	sim.Parent = ReplicatedStorage
   	table.insert(created, "Simulation (with Client and Server scripts)")
   end
   if sim:FindFirstChild(GROUP_NAME) then
   	return "STOP: Simulation." .. GROUP_NAME .. " already exists. Edit it with MultiEdit instead."
   end
   local group = Instance.new("ModuleScript")
   group.Name = GROUP_NAME
   group.Source = GROUP_SOURCE
   group.Parent = sim
   table.insert(created, "Simulation." .. GROUP_NAME)
   return "Created: " .. table.concat(created, ", ") .. ". If Simulation already existed, add this group to GROUPS."
   ```
   If the result starts with `STOP`, edit the existing group instead. If `Simulation` already existed, add the new group to its `GROUPS` list.
7. **Verify in a playtest.** Do every check. Do not report success without them:
   1. Start with {ToolNames.StartStopPlay}, and wait about 3 seconds.
   2. Read {ToolNames.GetConsoleOutput}. An error from your module is a failure: fix it, stop the playtest, re-insert, and repeat.
   3. Probe 3: your action exists in `GameplayContext` under the player.
   4. Probe 1: the HumanoidRootPart, and every part you forced on, are `Predicted`.
   5. Trigger the mechanic. If a keyboard-input tool is available, press the key with it. Otherwise, ask the user to press it and tell you when they have.
   6. Probe 2 on `"Server"` and `"Client"`: the mechanic's attributes match once the player is idle, and the visible result happened ({ToolNames.ScreenCapture} can help).
   7. Stop the playtest.
8. **Report** what you created or changed (full paths, and which group), the controls, the result of each check in step 7, and what was not verified (remote players, real latency, and anything the user had to trigger but did not confirm). Suggest **Test > Clients and Servers** with 2 players.

## Workflow: Convert

This workflow changes the user's scripts. Edit nothing until the user approves.

1. **Setup.** Do the **Setup check**. If Server Authority is off, turn it on first: a conversion cannot be tested without it.
2. **Audit.** Do steps 1–6 of **Workflow: Audit**.
3. **Approve.** Show the report. List the mechanics to convert, in order (simplest first), with the group each one will go in (for example sprint and double jump → `PlayerMovement`), and the scripts you will create, change and disable. Recommend a copy of the place. Ask with {ToolNames.QuestionAnswer} which mechanics to convert, and wait.
4. **One mechanic at a time.** Finish a–e for one mechanic before starting the next.
   1. Rebuild it in its group, following step 4 of **Workflow: Create** (do step 2 of Create first to find the existing structure). Move the logic into a `simulate<Mechanic>` function called from `SimulatePlayer`, or from `Simulate` for non-player things. Replace UIS/CAS with an action in the group's `Actions`, on the same key. Turn every changing Luau variable into an attribute. Replace `os.time`, `tick`, `task.wait` timers and `math.random` as described in **Doing forbidden things correctly**, and move Health, Destroy and cosmetics out of the simulation. For anchored parts, force prediction on in the group's `Start()`.
   2. Run the self-check from step 5 of **Workflow: Create**.
   3. Apply it with step 6 of **Workflow: Create**. Disable the old script (`Enabled = false`; do not delete it), and tell the user which scripts you disabled.
   4. Verify it with step 7 of **Workflow: Create**. For mechanics on parts (such as a moving platform), probe 1 must show the parts as `Predicted`. `None` means the mechanic runs server-only, which is a failure unless the user chose that.
   5. If the fix is ambiguous, depends on a Needs-review finding, or the playtest fails twice, stop and ask. Do not guess.
5. **Report.** List what was converted and verified (with playtest results), what needs the user, what was skipped and why, and what was not tested (remote players, latency). Offer to delete the disabled scripts once the user is happy.

## Workflow: Debug

1. **Setup.** Do the **Setup check**. If Server Authority is off, that is very likely the bug.
2. **Symptom.** If unclear, ask: which mechanic, how they trigger it, what they see, and whether it happens solo or only with 2+ players. Match it to a row below.
3. **Read the code.** Find the mechanic with {ToolNames.GrepSearch} (search for its attribute names, keys, or `BindToSimulation`), then read it. Check the row's causes in order, and note each one you confirm or rule out.
4. **Confirm at runtime.** Start a playtest and wait about 3 seconds. Read {ToolNames.GetConsoleOutput}: an error from a simulation callback means looking up that call in the **Inside a simulation callback** table. Run the probes for the row. If they don't explain it, add the `[resim]` logging below and ask the user to trigger the mechanic. To measure how often it mispredicts, ask the user to open the visualizer and read you the prediction success rate. Stop the playtest.
5. **Report and fix.** Report the symptom, the confirmed cause (quote the line, with its script path), the evidence (which probe, and its output), and the fix (the matching A-row). If nothing is confirmed, say so, and list what you ruled out. Do not present a guess as the cause. Edit only with approval. Afterwards, repeat step 4 to show the symptom is gone, and remove any logging.

| Symptom | Check in order |
|---|---|
| **Nothing predicted; BindToSimulation seems to do nothing** | 1. `AuthorityMode` is not `Server`. 2. `Start()` never runs: the Client or Server child Script of `Simulation` is missing, disabled, or has the wrong `RunContext`. 3. The group is not in the entry module's `GROUPS` list. 4. A module errors on require, for example from a duplicate action name (check the console) |
| **Input does nothing** | 1. No `GameplayContext` under the Player (the `GetPlayers()` loop is missing). 2. The action is not in its group's `Actions`, or the group is not in `GROUPS`. 3. The context is not under the Player. 4. A recursive `FindFirstChild` finds a built-in action. 5. There is no InputBinding, or it has a wrong `KeyCode`. 6. The simulation reads only `LocalPlayer`'s input |
| **Works, but the client reacts about one ping late** | The client skips it, so only the server runs it. 1. An anchored part is not forced on. 2. The code is inside `if RunService:IsServer()`. 3. The client has no context. Run probe 1 |
| **Snaps back / rubber-bands on every use** | The two sides compute different results. 1. A Luau variable holds state (A4). 2. `os.time` / `tick` / `math.random` (A5, A6). 3. State is on the Player (A15). 4. Something changes predicted state on only one side: an `IsServer` / `IsClient` branch, or a Script or LocalScript outside the simulation (A3). 5. Attribute limits are broken. 6. A yield (A7). Run probe 2 |
| **An error in a BindToSimulation callback** | Look up the call in the **Inside a simulation callback** table, then apply the fix |
| **An effect plays twice, or plays when it shouldn't** | The effect is triggered in the simulation. Move it to a renderer. At minimum, guard it with `RunService:IsClient() and not RunService:IsResimulating()` inside `task.defer` |
| **`Infinite yield possible` warnings** | `WaitForChild` in the simulation, or at the top of a module the client requires |
| **Jitter only near other players** | Expected to a degree: remote input arrives late. Reduce it with smoothing and design. Test with 2 players |
| **Works solo, breaks with 2+ players** | The simulation handles only `LocalPlayer`. Loop over `Players:GetPlayers()` |
| **Input feels delayed, with no snap-back or error** (worse on slow devices or high ping) | The engine is adding input latency because the client cannot afford to predict the whole round trip. See **Resim Steps and input latency** below |

**Probes.** Run each during a playtest with {ToolNames.ExecuteLuau}. Each returns text: read it, don't guess.

Probe 1, what is predicted near the local character (`datamodel_type = "Client"`):
```lua
local RunService = game:GetService("RunService")
local player = game:GetService("Players").LocalPlayer
if player == nil then return "WRONG DATAMODEL: use datamodel_type = \"Client\" during a playtest" end
local character = player.Character
local root = character and character:FindFirstChild("HumanoidRootPart")
if root == nil then return "No character yet: wait and retry" end
local lines = {"HumanoidRootPart: " .. tostring(RunService:GetPredictionStatus(root))}
local params = OverlapParams.new()
params.FilterType = Enum.RaycastFilterType.Exclude
params.FilterDescendantsInstances = {character}
for _, part in workspace:GetPartBoundsInRadius(root.Position, 25, params) do
	table.insert(lines, string.format("%s  anchored=%s  status=%s",
		part:GetFullName(), tostring(part.Anchored), tostring(RunService:GetPredictionStatus(part))))
	if #lines >= 40 then break end
end
return table.concat(lines, "\n")
```

Probe 2, simulation state. Run it on `"Server"` and on `"Client"` while the player is idle, and compare:
```lua
local RunService = game:GetService("RunService")
local lines = {}
for _, player in game:GetService("Players"):GetPlayers() do
	local root = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if root == nil then continue end
	for name, value in root:GetAttributes() do
		table.insert(lines, player.Name .. "." .. name .. " = " .. tostring(value))
	end
	local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
	if humanoid then table.insert(lines, player.Name .. ".WalkSpeed = " .. humanoid.WalkSpeed) end
end
table.sort(lines)
return string.format("[%s] time() = %.2f\n", if RunService:IsServer() then "Server" else "Client", time()) .. table.concat(lines, "\n")
```

Probe 3, the input actions on the local player (`datamodel_type = "Client"`):
```lua
local player = game:GetService("Players").LocalPlayer
local lines = {}
for _, d in player:GetDescendants() do
	if d:IsA("InputAction") then
		table.insert(lines, d:GetFullName() .. " (" .. tostring(d.Type) .. ")")
	end
end
return table.concat(lines, "\n")
```

**Temporary logging.** Add this to the simulation function for one test, then remove it. Many lines while only the local player acts mean the two sides disagree. Tell the user you added it.
```lua
if RunService:IsResimulating() then print("[resim]", time(), root:GetAttribute("YourAttribute")) end
```

**Tools the user opens (you cannot):** the Server Authority visualizer, with **Ctrl+Shift+F6** (Windows) or **⌘+Shift+F6** (Mac) during a playtest. It shows the prediction success rate, input accept rate, client–server step delta, server FPS, the number of predicted instances, and input drop reasons (too old, out of order, buffer full). Dropped inputs point to network problems, not script bugs. Also **Are Regions Enabled** in Studio settings, which shows the automatic-prediction radius.

### Resim Steps and input latency

The visualizer shows three related values:

- **Resim Steps:** how far ahead of the server state the client is currently predicting, counted in 240 Hz engine steps (1 step ≈ 4.2 ms). This rises with network latency: to cover a longer round trip, the client predicts further ahead.
- **Max Resim Steps:** the maximum number of 240 Hz steps the engine believes this client device can predict ahead of the server state. It reflects how much compute the device can spare.
- **Input Latency:** delay the engine injects into the player's input. When the network latency is high enough that Resim Steps would exceed Max Resim Steps, the client trades Resim Steps for Input Latency: it predicts fewer steps ahead and delays input instead. This lowers the compute the client needs.

**What the player feels.** Normally prediction hides the round trip, so input feels instant. When Input Latency is injected, the player feels the delay. It means the device cannot handle the compute load of predicting the game for the entire network round trip. Typical causes are a slow device, high ping, or both.

**How to read it:**
- Input Latency near zero, with Resim Steps below Max Resim Steps: the client can predict the whole round trip, so latency is not being injected.
- Resim Steps at or near Max Resim Steps, with Input Latency rising: the client has hit its compute limit. The fixes below apply.
- A low Max Resim Steps on a device that should be fast: the client is generally slow, for example because of slow scripts or heavy rendering, even outside the simulation.

**How the creator lowers the compute requirement (so less input latency is injected).** Every resimulation re-runs the simulation for each predicted step, so the cost is roughly *the work per step × Resim Steps*. Reduce the work per step:

1. **Predict fewer instances.** Unanchored physics objects near the player are predicted automatically, and they can be expensive (piles of loose parts, debris, ragdolls, props). Check the predicted instance count in the visualizer, and run probe 1. Turn prediction off on the client for objects the player does not need to feel instantly: `RunService:SetPredictionMode(part, Enum.PredictionMode.Off)`. Do this outside the simulation, as with forcing it on. Remove objects you forced on that no longer need it.
2. **Make simulation scripts cheaper.** Slow code in `BindToSimulation` callbacks is multiplied by every resimulated step. Move cosmetics out of the simulation (see **Doing forbidden things correctly**). Avoid scanning the whole Workspace or running large spatial queries every step. Use `Enum.StepFrequency.Hz30` (the default) unless the mechanic needs `Hz60`.
3. **Reduce general client load.** Anything that slows the client (heavy rendering, slow LocalScripts, expensive `RenderStepped` work) leaves less compute for prediction, so more input latency is injected. Profile the client to find it.

When you report on this, give the three values the user read from the visualizer, and say which cause they point to. Then suggest the matching fix. Only the user can open the visualizer, so ask them to read the values to you while reproducing the problem (for example, on the slow device or under high ping).

## Workflow: Explain

1. Find the section of this skill that covers the question, and read it before answering. If the question is about the user's game, read their script with {ToolNames.ReadFile} first. If it is about their game misbehaving ("why does my dash snap back?"), run the **Setup check** first. For a conceptual question, skip it.
2. Answer directly in the first sentence, then explain. For "how do I…" questions, adapt the relevant snippet.
3. Base every claim on this skill. If it doesn't cover something, say so. Do not invent APIs. Point to https://create.roblox.com/docs/projects/server-authority, https://create.roblox.com/docs/projects/server-authority/techniques, and the engine API reference (the **Simulation Access** label).
4. If the answer implies changing their game, offer **Workflow: Create**, **Convert** or **Debug**.

## Other topics

**Animations.** Gameplay animations are part of the prediction: control them in the simulation. These have Simulation Access: `Animator:LoadAnimation()`, `AnimationTrack:Play()`, `Stop()`, `AdjustSpeed()` and `TimePosition`. Never keep an `AnimationTrack` between steps, because a rollback can replace it. Look it up each step instead:
```lua
local track = animator:GetTrackByAnimationId(animation.AnimationId) or animator:LoadAnimation(animation)
```

**Tools.** Not fully supported. `EquipTool` and `UnequipTools` error in the simulation. Reading the equipped Tool (`character:FindFirstChildOfClass("Tool")`) is fine. For items equipped by the simulation, store `EquippedItem` in an attribute, `Clone()` and weld the model to the character in the same step, and remove it with the `Removed` pattern.

**Remote players.** On the client, other characters are not predicted, so they appear slightly in the past. Forcing their HumanoidRootPart, Humanoid and Animator on predicts them, but costs CPU and causes more visible corrections, because their input arrives late. Inputs are not sent from client to client. To predict others better (racing games, for example), the server can copy each player's input state into attributes on that player's HumanoidRootPart, which replicate to every client.

**Smoothing.** To hide a large correction, render a separate anchored, non-colliding, massless visual part that eases toward the hidden simulated part. See the SmoothingModule example.

**Effects that may be wrong.** A client prediction may never happen on the server, so effects must be reversible. Model the mechanic as states in an attribute (for example, a grenade: `Idle`, `Lit`, `Exploded`, `Defused`), and render the current state.

**Game design for latency.** Remote players' inputs are always late, so they always cause some misprediction, and the bigger the instant response to an input, the bigger the visible correction. Prefer slower responses. For example, a button that lights a fuse, rather than one that explodes a bomb instantly: only the lighting is mispredicted, and the explosion itself is predicted exactly. Lower acceleration looks smoother than instant velocity changes.

**Templates.** Roblox publishes Racing, Soccer and Laser Tag Server Authority templates.

## API reference

| API | Notes |
|---|---|
| `RunService:BindToSimulation(fn: (deltaTime: number) -> (), frequency: Enum.StepFrequency?, priority: number?): RBXScriptConnection` | Fixed-rate step that is re-run on resimulation. The default frequency is 30 Hz (measured); `Enum.StepFrequency.Hz60` suits fast mechanics. Lower priority runs first (default 2000). |
| `RunService:BindToAnimation(fn, frequency?, priority?)` | Like `BindToSimulation`, but runs before Animators update. |
| `RunService:GetPredictionStatus(instance): Enum.PredictionStatus` | `Predicted`, `Authoritative` (always on the server) or `None`. |
| `RunService:SetPredictionMode(instance, Enum.PredictionMode)` | `Automatic` / `On` / `Off`. Only has an effect on the client. Errors inside the simulation unless wrapped in `task.defer`. |
| `RunService:IsResimulating(): boolean` | True while the client is replaying steps after a misprediction. Use it to stop effects from replaying. |
| `time(): number` | Seconds since the game started. Synchronized, and rolls back under Server Authority. |
| `Workspace.AuthorityMode` | `Enum.AuthorityMode.Server` turns Server Authority on (see **Setup check**). |

## Worked examples

These are complete samples. Read the one that matches the task. **They predate the group structure:** each is a standalone ModuleScript with its own `Start()`, its own `BindToSimulation`, and (where it has input) its own InputContext. Use them for their simulation logic, not their structure. When you build from one, put its logic in a group module from the **Simulation template**:
- its InputContext's actions → the group's `Actions` (in the shared `GameplayContext`)
- its setup in `Start()` (forcing prediction, `Touched` connections, `PostSimulation` handlers) → the group's `Start()`
- its per-player loop body → a function called from `SimulatePlayer`
- its per-object loop (rockets, coins) → the group's `Simulate`

Do not copy their `PlayerAdded`-only context setup. The entry module already gives every player, including those already in the game, the shared context.

### Jetpack (ReplicatedStorage/JetpackSimulation, ModuleScript)
Movement driven by input, with fuel kept in an attribute.
```lua
-- Jetpack Game Mechanic
-- ReplicatedStorage/JetpackSimulation (ModuleScript)
-- Implemented correctly for the Server Authority Client Side Prediction System
-- Shows how basic movement mechanics can be implemented safely and correctly.
local RunService:RunService = game:GetService("RunService")
local module = {}
---------
-- RULE 1 
-- Simulation must run on both Client and Server.
-- We can do this by calling Start() with a Server Script and a Client Script.
---------
function module.Start()
	---------
	-- RULE 1
	-- Use BindToSimulation() for update logic - not RenderStepped or Heartbeat.
	---------
	-- Add custom JetpackInputContext under each player when they connect.
	if game.RunService:IsServer() then
		game.Players.PlayerAdded:Connect(function (player:Instance)
			local inputContextTemplate:InputContext = game.ReplicatedStorage.Misc.JetpackInputContext
			local newInputContext:InputContext = inputContextTemplate:Clone()
			newInputContext.Parent = player
		end)
	end
	
	-- Simulation callbacks are called multiple times during resimulation.
	-- You can also write to the simulation using InputAction.StateChanged.
	-- InputActions under Players are rolled back and replayed
	RunService:BindToSimulation(module.SimulateJetpacks)
end

function module.SimulateJetpack(player:Player, humanoidRootPart:BasePart, deltaTime:number)
	---------
	-- RULE 3
	-- All data must be synchronized, no raw unsync'd luau data.
	-- Use InputActions under Players for inputs and Attributes for custom outputs.
	---------
	
	---------
	-- Get the Jump Input Action under the Player
	---------
	local jumpAction:InputAction = player:FindFirstChild("JumpAction", true)
	if jumpAction == nil then return end
	
	---------
	-- Use an Attribute for the Jetpack Fuel
	---------
	local fuel = humanoidRootPart:GetAttribute("JetpackFuel") or 100.0
	
	---------
	-- Actual jetpack simulation is simple.
	---------
	if jumpAction:GetState() then
		if fuel > 0 and humanoidRootPart.AssemblyLinearVelocity.Y < 5.0 then
			humanoidRootPart:ApplyImpulse(Vector3.new(0.0, 67.0, 0.0))
		end
		fuel = math.max(0.0, fuel - deltaTime * 33.0)
	else
		fuel = math.min(100.0, fuel + deltaTime * 33.0)
	end
	
	---------
	-- Make sure to write the Fuel back into an Attribute to sync it.
	---------
	humanoidRootPart:SetAttribute("JetpackFuel", fuel)
end

function module.SimulateJetpacks(deltaTime:number)
	for _, player:Player in game.Players:GetPlayers() do	
		if player.Character == nil then continue end
		local humanoidRootPart:BasePart = player.Character:FindFirstChild("HumanoidRootPart")
		if humanoidRootPart == nil then continue end
		
		-- Rule 2 Instance Prediction
		-- GetPredictionStatus() tells us if we are simulating this instance
		-- if GetPredictionStatus() returns None, we dont need to process this players jetpack.
		if RunService:GetPredictionStatus(humanoidRootPart) == Enum.PredictionStatus.None then
			continue
		end
		module.SimulateJetpack(player, humanoidRootPart, deltaTime)
	end	
end

return module
```

### Coin pickup (ReplicatedStorage/CoinPickupSimulation, ModuleScript)
A `Touched` pickup on anchored parts, which are forced predicted on the client.
```lua
-- Picking up a Coin
-- ReplicatedStorage/CoinPickupSimulation (ModuleScript), started by a Client Script and a Server Script
-- like the Mechanic template.
-- This script shows how to use the Touched callback and attributes to do a basic game mechanic,
-- picking up a coin and adding jetpack fuel.
-- Each coin is a BasePart named "Coin" (usually Anchored) somewhere under Workspace.
-- The visual effect for the coin is implemented in a Client Script called CoinVisual (next sample).
local RunService:RunService = game:GetService("RunService")
local module = {}

-- Rule 2: anchored parts are NOT predicted automatically, even right next to the character.
-- Without this, GetPredictionStatus(coin) is None on the client, PlayerTouchedPart returns early,
-- and only the server picks the coin up (the client sees it a round trip late).
-- This runs outside the simulation, so SetPredictionMode is called directly (no task.defer).
local function predictCoin(instance:Instance)
	if instance:IsA("BasePart") and instance.Name == "Coin" then
		RunService:SetPredictionMode(instance, Enum.PredictionMode.On)
	end
end

function module.Start()
	if RunService:IsClient() then
		-- DescendantAdded also catches coins that stream in later (StreamingEnabled is on under Server Authority).
		workspace.DescendantAdded:Connect(predictCoin)
		for _, descendant in workspace:GetDescendants() do
			predictCoin(descendant)
		end
	end
	game.Players.PlayerAdded:Connect(module.PlayerAdded)
	for _, player in game.Players:GetPlayers() do
		module.PlayerAdded(player)
	end
end

function module.CharacterAdded(player:Player, character:Model)
	-- get the humanoid root part
	local humanoidRootPart:BasePart = character:WaitForChild("HumanoidRootPart")
	-- Listen to the touch callback for all players on client and server
	-- In theory, we may only need to listen to predicted players touched callbacks on the client
	-- But making that handle changes to what is and isnt predicted at runtime is challenging
	-- So we take the robust route and listen to all players touched callbacks and check prediction status
	-- inside the callback.
	humanoidRootPart.Touched:Connect(function(otherPart:BasePart)
		module.PlayerTouchedPart(humanoidRootPart, otherPart)
	end)
end

function module.PlayerAdded(player:Player)
	if player.Character ~= nil then
		module.CharacterAdded(player, player.Character)
	end
	player.CharacterAdded:Connect(function(character:Model)
		module.CharacterAdded(player, character)
	end)
end

function module.PlayerTouchedPart(humanoidRootPart:BasePart, otherPart:BasePart)
	-- Rule 2 Instance Prediction: skip anything this client is not predicting.
	-- Both instances are written to below, so both are checked.
	if RunService:GetPredictionStatus(humanoidRootPart) == Enum.PredictionStatus.None then return end
	if RunService:GetPredictionStatus(otherPart) == Enum.PredictionStatus.None then return end
	if otherPart.Name == "Coin" then
		-- use the isPickedUp attribute to see if we've picked up the coin
		local isPickedUp = otherPart:GetAttribute("IsPickedUp")
		if not isPickedUp then
			-- Rule 3 Synchronized data through attributes
			otherPart:SetAttribute("IsPickedUp", true)
			local jetpackFuel = humanoidRootPart:GetAttribute("JetpackFuel") or 0.0
			jetpackFuel = jetpackFuel + 50.0
			humanoidRootPart:SetAttribute("JetpackFuel", jetpackFuel)
		end
	end
end

return module
```

### CoinVisual (Client Script under each Coin)
A renderer: shows and undoes the pickup effect from the attribute.
```lua
local coin = script.Parent
-- Heres the visual effect for the previously shown pickup coin mechanic. Its written in a Client script child of the Coin model.
-- This is a Renderer script, it can (and should) use unsynced luau data to indicate what was previously rendered
-- The pattern in a Renderer effect is to compare the current (predicted) simulation state to what has been rendered
-- and to update the renderer effectively.
local wasPickedUp = false

local pickupSound:Sound = coin:WaitForChild("PickupSound")
local coinMesh:MeshPart = coin:WaitForChild("CoinMesh")
local pointLight:PointLight = coinMesh:WaitForChild("PointLight")
local impactEmitter:ParticleEmitter = coin:WaitForChild("Center"):WaitForChild("ImpactEmitter")
local sparkleEmitter:ParticleEmitter = coin:WaitForChild("SparkleEmitter")

function playPickupEffect()
	coinMesh.Transparency = 0.8
	pointLight.Enabled = false
	impactEmitter:Emit(1)
	sparkleEmitter:Emit(6)
	pickupSound:Play()
end

function stopPickupEffect()
	coinMesh.Transparency = 0
	pointLight.Enabled = true
end

game.RunService.RenderStepped:Connect(function(deltaTime: number) 
	local isPickedUp = coin:GetAttribute("IsPickedUp")
	if wasPickedUp ~= isPickedUp then
		if isPickedUp then
			playPickupEffect()
		else
			-- should only possible if a misprediction occurs
			-- but is good practice
			stopPickupEffect()
		end
		wasPickedUp = isPickedUp
	end	
end)
```

### Rocket launcher (ReplicatedStorage/RocketLauncher, ModuleScript)
Creating instances in the simulation, removing them safely, and Scriptable aim input.
```lua
--!strict
-- Rocket Launcher Game Mechanic Module Script
-- ReplicatedStorage/RocketLauncher (ModuleScript)
-- This example shows creating a new instance and using task.defer to mark it as always predicted.
-- It shows how we can use Simulation Events to render an explosion only on client using data produced by the simulation (See #simulation-events)
-- It also shows how to REMOVE instances safely: Destroy() errors inside the simulation, so rockets are
-- marked with a "Removed" attribute and destroyed by the server in PostSimulation.
--
-- Requires (create these before running):
--   Workspace/Rockets                      Folder that holds live rockets
--   ReplicatedStorage/Misc/RocketTemplate  BasePart with a VectorForce child (and an Attachment for it)
--   A Tool named "RocketLauncher" whose Handle has an Attachment named "MissleSpawnLocation"
--   The RaycastInput Client Script (next sample), which feeds the aim position
--   A collision group named "RocketExplosion"
-- Optional:
--   ReplicatedStorage/Effects/ExplosionEffect  ModuleScript with explode(position, radius) for the client-only effect.
--   If it is missing, rockets still explode; there is just no visual effect.
local module = {}
local RunService:RunService = game:GetService("RunService")
local Players:Players = game:GetService("Players")
local rocketCooldown = 0.5
local rocketsParent:Folder = game.Workspace:WaitForChild("Rockets") :: Folder -- top level, not in the simulation: waiting is fine
local explosionEffect -- renderer-only cache, never read by the simulation
local rocketSpeed = 2.0
local rocketTemplate = game.ReplicatedStorage:WaitForChild("Misc"):WaitForChild("RocketTemplate")

-- Make input action template
local function makeRocketInputContext():InputContext
	local inputContext = Instance.new("InputContext")
	inputContext.Name = "RocketInputContext"

	local fireRocketInputAction = Instance.new("InputAction")
	fireRocketInputAction.Name = "FireRocket"
	fireRocketInputAction.Type = Enum.InputActionType.Bool
	fireRocketInputAction.Parent = inputContext

	local fireRocketBinding = Instance.new("InputBinding")
	fireRocketBinding.Type = Enum.InputBindingType.Automatic
	fireRocketBinding.KeyCode = Enum.KeyCode.MouseLeftButton
	fireRocketBinding.Parent = fireRocketInputAction
	
	local raycastAction = Instance.new("InputAction")
	raycastAction.Name = "RaycastAction"
	raycastAction.Type = Enum.InputActionType.Direction3D
	raycastAction.Parent = inputContext

	local raycastBinding = Instance.new("InputBinding")
	raycastBinding.Type = Enum.InputBindingType.Scriptable
    raycastBinding.Name = "RaycastBinding"
	raycastBinding.Parent = raycastAction
	
	return inputContext
end

local function FireRocket(position:Vector3, direction:Vector3)
	-- Creating instances inside the simulation is allowed (instance stitching).
	-- Set every property BEFORE Parent; writing Name after parenting errors.
	local newRocket:BasePart = rocketTemplate:Clone()
	newRocket.Name = "Rocket"
	newRocket:SetAttribute("age", 0.0)
	newRocket:SetAttribute("Removed", false)
	newRocket.VectorForce.Force = Vector3.new(0.0, newRocket.Mass * workspace.Gravity, 0.0)
	newRocket.CFrame = CFrame.new(position, position + direction)
	-- Parent in the same step it was created.
	newRocket.Parent = rocketsParent
	-- Physics calls after it is in the world.
	newRocket:ApplyImpulse(direction.Unit * rocketSpeed)
	if RunService:IsClient() then
		-- SetPredictionMode errors inside the simulation, so defer it.
		task.defer(function ()
			RunService:SetPredictionMode(newRocket, Enum.PredictionMode.On)
		end)
	end
end

local function ExplodeRocket(rocket:BasePart)
	local r:number = rocket:GetAttribute("ExplosionRadius") or 5.0
	-- Cosmetic effect: client only, never during resimulation, and deferred out of the simulation.
	-- For effects that must be undone on a misprediction, use the SimulationEvents module instead.
	if RunService:IsClient() and not RunService:IsResimulating() then
		local position = rocket.Position
		task.defer(function()
			if explosionEffect == nil then
				local effects = game.ReplicatedStorage:FindFirstChild("Effects")
				local effectModule = effects and effects:FindFirstChild("ExplosionEffect")
				if effectModule == nil or not effectModule:IsA("ModuleScript") then return end
				explosionEffect = require(effectModule)
			end
			explosionEffect.explode(position, r)
		end)
	end
	
	-- Apply a force all parts near the explosion
	local force:number = rocket:GetAttribute("ExplosionForce") or 20.0
	local overlapParams:OverlapParams = OverlapParams.new()
	overlapParams.CollisionGroup = "RocketExplosion"
	local touchingParts:{BasePart} = game.Workspace:GetPartBoundsInRadius(rocket.Position, r, overlapParams)
	for _, part:BasePart in touchingParts do
		if part.Name == "Block" then part.Anchored = false end
		local v:Vector3 = part.Position - rocket.Position
		if part.Name == "Ball" then
			local explosionForce:Vector3 = v.Unit * 2000.0
			part:ApplyImpulse(explosionForce)
			continue
		end
		local explosionForce:Vector3 = v.Unit * force
		explosionForce = explosionForce + Vector3.yAxis * 10.0
		part:ApplyImpulse(explosionForce)
	end
end

-- Destroy() errors inside the simulation. Mark the rocket instead; the server removes it in PostSimulation.
local function RemoveRocket(rocket:BasePart)
	rocket:SetAttribute("Removed", true)
end

local function SimulateRocket(rocket:BasePart, deltaTime:number)
	-- Store a timer on each rocket as an Attribute
	local age = rocket:GetAttribute("age") or 0.0
	age += deltaTime
	rocket:SetAttribute("age", age)
	if age > 3.0 then
		RemoveRocket(rocket)
		return
	end
	local overlapParams:OverlapParams = OverlapParams.new()
	overlapParams.CollisionGroup = "RocketExplosion"
	local touchingParts:{BasePart} = workspace:GetPartsInPart(rocket, overlapParams)
	for _, part:BasePart in touchingParts do
 		-- print("touching", part)
		-- explode
		ExplodeRocket(rocket)
		RemoveRocket(rocket)
		break
	end
end

local function SimulateRocketLauncher(rocketLauncher:Tool?, player:Player, humanoidRootPart:BasePart, deltaTime:number)
	if rocketLauncher == nil then return end
	-- Read all custom state via Attributes on Predicted Instances
	local cooldown:number = humanoidRootPart:GetAttribute("Cooldown") or 0.0
	if cooldown > 0.0 then
		cooldown = math.max(0.0, cooldown - deltaTime)
		humanoidRootPart:SetAttribute("Cooldown", cooldown)
	end
	-- Read input using InputAction under a player
	-- Custom actions are looked up by path so a same-named action elsewhere can't be picked up.
	local rocketContext = player:FindFirstChild("RocketInputContext")
	if rocketContext == nil then return end -- not replicated yet: skip this step
	local fireRocketAction:InputAction? = rocketContext:FindFirstChild("FireRocket") :: InputAction?
	-- RotationAction is not created by this module; it is searched for anywhere under the player.
	local isInFpsAction:InputAction? = player:FindFirstChild("RotationAction", true)
	local isInFps:boolean = isInFpsAction ~= nil and isInFpsAction:GetState()
	local raycastAction:InputAction? = rocketContext:FindFirstChild("RaycastAction") :: InputAction?
	local raycastPosition:Vector3 = if raycastAction ~= nil then raycastAction:GetState() else Vector3.zero
	if fireRocketAction ~= nil and fireRocketAction:GetState() and cooldown == 0.0 then
		local spawnPosition
		local direction
		if isInFps then
			local cameraCframe:CFrame = player:GetCameraState().CFrame
			direction = cameraCframe.LookVector
			local offset = Vector3.new(0.8, -0.5, 0.15)
			spawnPosition = cameraCframe.Position + cameraCframe.RightVector * offset.X + Vector3.yAxis * offset.Y + cameraCframe.LookVector * offset.Z
		else
			local attachment:Attachment = rocketLauncher.Handle.MissleSpawnLocation
			spawnPosition = attachment.WorldPosition
			direction = (raycastPosition - spawnPosition).Unit
		end
		
		FireRocket(spawnPosition + direction, direction)
		-- Reset rocket launcher cooldown by writing into Attributes
		humanoidRootPart:SetAttribute("LastRocket", time())
		humanoidRootPart:SetAttribute("Cooldown", rocketCooldown)
	end
end

local function SimulateAll(deltaTime:number)
	for _, player in game.Players:GetPlayers() do
		local character:Model? = player.Character
		if character == nil then continue end
		local humanoidRootPart:BasePart? = character:FindFirstChild("HumanoidRootPart")
		if humanoidRootPart == nil then continue end
		if RunService:GetPredictionStatus(humanoidRootPart) == Enum.PredictionStatus.None then continue end
		local rocketLauncher:Tool? = module.GetEquippedTool(player)
		SimulateRocketLauncher(rocketLauncher, player, humanoidRootPart, deltaTime)
	end
	
	local rockets:{BasePart} = rocketsParent:GetChildren()
	for _, rocket in rockets do
		if not rocket:IsA("BasePart") then continue end
		-- Rule 2: other players' rockets may not be predicted on this client.
		if RunService:GetPredictionStatus(rocket) == Enum.PredictionStatus.None then continue end
		-- Already removed: treat it as gone until the server destroys it.
		if rocket:GetAttribute("Removed") then continue end
		SimulateRocket(rocket, deltaTime)
	end
end

function module.GetEquippedTool(player:Player):Tool?
	if player.Character == nil then return nil end
	local tool:Tool? = player.Character:FindFirstChildOfClass("Tool")
	if tool and tool.Name == "RocketLauncher" then
		return tool
	end
	return nil
end

local function giveInputContext(player:Player)
	if player:FindFirstChild("RocketInputContext") == nil then
		makeRocketInputContext().Parent = player
	end
end

function module.Start()
	if RunService:IsServer() then
		-- Create the custom input context for every player, including players already in the game.
		Players.PlayerAdded:Connect(giveInputContext)
		for _, player in Players:GetPlayers() do
			giveInputContext(player)
		end
		-- Outside the simulation: actually destroy rockets the simulation marked as removed.
		RunService.PostSimulation:Connect(function()
			for _, rocket in rocketsParent:GetChildren() do
				if rocket:GetAttribute("Removed") then
					rocket:Destroy()
				end
			end
		end)
	end
	RunService:BindToSimulation(SimulateAll, Enum.StepFrequency.Hz60)
end

return module
```

### RaycastInput (Client Script)
Feeds the mouse's world position into the rocket launcher's Scriptable binding.
```lua
-- Client Script in ReplicatedStorage that pumps the raycast info into an InputAction.
-- This script is necessary to get the Raycast info into an InputAction for RocketLauncherSimulation to know 
-- in what direction to fire the Rocket.
local Players:Players = game:GetService("Players")
local UserInputService:UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")

local player:Player = Players.LocalPlayer
local inputBinding:InputBinding = player:WaitForChild("RocketInputContext"):WaitForChild("RaycastAction"):WaitForChild("RaycastBinding")
local camera:Camera = Workspace.CurrentCamera

if player.Character == nil then
	player.CharacterAdded:Wait()
end

local raycastParams = RaycastParams.new()
raycastParams.FilterType = Enum.RaycastFilterType.Exclude
raycastParams.FilterDescendantsInstances = {player.Character}

local maxDistance = 1000

local function getMouseWorldPosition(): Vector3
	local mouseLocation = UserInputService:GetMouseLocation()
	local unitRay = camera:ViewportPointToRay(mouseLocation.X, mouseLocation.Y)
	local raycastResult = Workspace:Raycast(unitRay.Origin, unitRay.Direction * maxDistance, raycastParams)
	if raycastResult then
		return raycastResult.Position
	end
	return unitRay.Origin + (unitRay.Direction * maxDistance)
end

game.RunService.RenderStepped:Connect(function(deltaTime: number) 
	local raycastPosition:Vector3 = getMouseWorldPosition()
	inputBinding:Fire(raycastPosition)
end)
```

### SimulationEvents (ReplicatedStorage/SimulationEvents, ModuleScript)
Client-only effects driven by short-lived, predicted event instances.
```lua
-- !strict
-- Simulation Events Module Script
-- ReplicatedStorage/SimulationEvents (ModuleScript)
-- By decoupling the renderer from the simulation we gain greater power over the rendering, allowing us to hide network artifacts.
-- See #smoothing section for one example of smoothing out visual artifacts from sudden unpredicted movement.
-- Another technique is to have the simulation produce 'Simulation Events' that are then rendered client side.
-- Simulation Events are simply small chunks of server authoritative data that are predicted to have happened, and ultimately confirmed by server data or deleted.
-- The insight in this design is that SimulationEvents are just more State.
-- This system is a way you can procedurally write _more state_ into the simulation with an ergonomic API.
-- It can be used to capture data from a moment in the simulation so that it can be rendered effectively on the client.
-- An example is a rocket exploding. We want to render an explosion effect on the clients. We dont want to use server authority for the cosmetic effect of the explosion, the server doesnt need to know
-- where each chunk of visual debris is. The explosion _effect_ is just cosmetic, it doesnt affect the simulation. So instead of creating all the explosion pieces inside the simulation and using server authority to correct it,
-- we encapsulate just the right subset of data that the renderer needs to be able to show an explosion effect. We do this through the SimulationEvents module script.
local module = {}
local CollectionService = game:GetService("CollectionService")
local RunService = game:GetService("RunService")

-- Usage:
--   In the simulation:      SimulationEvents.CreateEvent("Explosion", { Position = rocket.Position, Radius = 5 })
--   In a Client Script:     SimulationEvents.RenderEvents("Explosion", function(args)
--                               if args.type == SimulationEvents.RenderEventType.New then
--                                   playExplosion(args.attributes.Position, args.attributes.Radius)
--                               end
--                           end)
-- Keep attribute values small: names and string values must be 50 characters or fewer.

-- Create a shared instance on the server, and wait for it to replicate on the client.
-- (From GameKit's Utils.sharedInstance; inlined so this module has no dependencies.)
local function sharedInstance(parent:Instance, className:string, name:string):Instance
	if RunService:IsServer() then
		local instance = parent:FindFirstChild(name)
		if instance ~= nil then
			assert(instance:IsA(className))
			return instance
		end
		local newInstance = Instance.new(className)
		newInstance.Name = name
		newInstance.Parent = parent
		return newInstance
	end
	return parent:WaitForChild(name)
end

local frameCount = 0
local clientInitialized = false
local eventsParent = sharedInstance(game.Workspace, "Folder", "SimulationEvents")
assert(eventsParent ~= nil)
local eventDestroyTime = 3.0

type EventData = {[string]:any}
type EventDataMap = {
	[Instance]:EventData
}

module.RenderEventType = table.freeze({
	New = 1,
	Change = 2,
	Delete = 3,
})
export type RenderEventType = number

export type RenderEventArgs = {
	instance:Instance,
	attributes:any,
	attributesPrevious:any,
	attributesDiff:any,
	type:RenderEventType,
}

export type RenderEventCallback = (RenderEventArgs)->()

local renderingEvents:EventDataMap = {}
local callbackMap:{[string]:RenderEventCallback} = {}
local destroyedEvents:{Instance} = {}

function module.CreateEvent(tag:string, data:any)
	local event = Instance.new("Folder")
	assert(eventsParent ~= nil)
	event.Name = string.format("%s_%d", tag, math.round(time() * 60))
	event.Parent = eventsParent
	for key, value in data do
		event:SetAttribute(key, value)
	end
	
	event:SetAttribute("tag", tag)
	
	if RunService:IsServer() then
		-- task.delay only schedules cleanup; the callback runs outside the simulation and changes no gameplay
		-- state, so Destroy is allowed there. Do not use task.delay for gameplay timers.
		task.delay(eventDestroyTime, function()
			event:Destroy()
		end)
	else
		task.defer(function()
			game.RunService:SetPredictionMode(event, Enum.PredictionMode.On)
		end)
	end
	return event
end

function module.RenderEvents(tag:string, callback:RenderEventCallback)
	assert(RunService:IsClient())
	if not clientInitialized then
		clientInitialized = true
		module.InitializeClient()
	end
	callbackMap[tag] = callback
end

function module.InitializeClient()
	assert(RunService:IsClient())
	
	local function tableDiff(a:any, b:any):any
		local diff:any = nil
		if b == nil then return a end
		for k, v in a do
			if b[k] ~= v then
				if diff == nil then
					diff = {}
				end
				diff[k] = v
			end
		end
		return diff
	end

	local function render(deltaTime:number)
		frameCount = frameCount + 1
		
		-- Look for new events
		for _, event:Instance in eventsParent:GetChildren() do
			if renderingEvents[event] == nil then
				local attributes = event:GetAttributes()
				renderingEvents[event] = attributes
				local tag:string = attributes["tag"]
				local callback:RenderEventCallback = callbackMap[tag]
				if callback ~= nil then
					callback({
						instance = event,
						attributes = attributes,
						attributesPrevious = nil,
						attributesDiff = attributes,
						type = module.RenderEventType.New
					})
				end
			end
		end
		
		-- Look for changed and deleted events
		for event:Instance, previousAttributes:EventData in renderingEvents do
			local attributes = event:GetAttributes()
			local tag = attributes["tag"]
			local callback:RenderEventCallback = callbackMap[tag]
			if callback == nil then
				continue
			end
			
			if event.Parent == nil then
				-- deleted event
				callback({
					instance = event,
					attributes = nil,
					attributesPrevious = previousAttributes,
					attributesDiff = {},
					type = module.RenderEventType.Delete
				})
				renderingEvents[event] = nil
			else
				local diff = tableDiff(attributes, previousAttributes)
				if diff ~= nil then
					-- changed event
					callback({
						instance = event,
						attributes = attributes,
						attributesPrevious = previousAttributes,
						attributesDiff = diff,
						type = module.RenderEventType.Change
					})
					renderingEvents[event] = attributes
				end
			end
		end
	end
	
	RunService:BindToRenderStep("renderEvents", Enum.RenderPriority.Character.Value, render)
end

return module
```

### SmoothingModule (ReplicatedStorage/SmoothingModule, ModuleScript) and SmoothMe (Client Script)
Eases a visual copy toward the simulated part, to hide corrections.
```lua
-- ReplicatedStorage.SmoothingModule
-- Can be used to improve the visual appearance of client side prediction
-- by smoothing out the position jumps associated with mispredictions.
-- ie: it turns sudden movements into smooth movements.
-- This can be used by placing SmoothMe Client Script under a Part and setting the Target attribute
-- on that script to the part to smoothly track.
-- The smoothing engages if the difference in position the rendered object and the target object
-- is between 'SmoothEngageMin' and 'SmoothEngageMax'
-- This means it will usually be disabled, and the parent object will be in the exact
-- same location as the target object.
-- Tune EngageMin, EngageMax, Time and Disengage to values correct for your game
-- (based on the speed and acceleration of the movement).
-- Smoothing can be disabled for one frame via 'DisableForNextFrame'
-- in order to not smooth intentional jumps like teleports or respawns.
-- Default values are provided.
local TweenService:TweenService = game:GetService("TweenService")

export type SmoothData = {
	velocity:Vector3,
	position_offset:Vector3,
	is_smoothing:boolean,
	params:SmoothParams,
	last_target:Vector3,
	target_delta:Vector3,
	projected_delta:Vector3,
}

export type SmoothParams = {
	DisableOneFrame:boolean,
	Always:boolean,
	Never:boolean,
	VisualizeDebug:boolean,
	EngageMin:number,
	EngageMax:number,
	ReEngageMin:number,
	ReEngageMax:number,
	Disengage:number,
	Time:number,
}
export type SmoothParameters = {
	DisableOneFrame:boolean?,
	Always:boolean?,
	Never:boolean?,
	VisualizeDebug:boolean?,
	EngageMin:number?,
	EngageMax:number?,
	ReEngageMin:number?,
	ReEngageMax:number?,
	Disengage:number?,
	Time:number?,
	Fancy:boolean?,
}

local smoothDefaults:SmoothParams = {
	DisableOneFrame = true,
	Always = false,
	Never = false,
	VisualizeDebug = false,
	EngageMin = 1.0,
	EngageMax = 30.0,
	ReEngageMin = 10.0,
	ReEngageMax = 30.0,
	Disengage = 0.05,
	Time = 0.1,
	Fancy = true,
}

local module = {}

function module.new(parameters:SmoothParameters?):SmoothData
	local s:SmoothData = {
		velocity = Vector3.zero,
		position = Vector3.zero,
		position_offset = Vector3.zero,
		is_smoothing = false,
		smooth_velocity = Vector3.zero,
		params = table.clone(smoothDefaults),
		last_target = Vector3.zero
	}
	if parameters ~= nil then
		for k,v in parameters do
			s.params[k] = v
		end
	end
	return s
end

local function projectVector(vectorA:Vector3, vectorB:Vector3):Vector3
	local dotProduct = vectorA:Dot(vectorB)
	local bMagnitudeSquared = vectorB.Magnitude^2
	if bMagnitudeSquared == 0 then
		return Vector3.new(0, 0, 0)
	end
	local projection = (dotProduct / bMagnitudeSquared) * vectorB
	return projection
end

function module.SmoothPosition(position:Vector3, targetPosition:Vector3, data:SmoothData, deltaTime:number):Vector3
	local position_delta = (position - targetPosition)
	local position_delta_magnitude = position_delta.Magnitude
	local target_delta = data.last_target - targetPosition
	if data.params.DisableOneFrame then
		data.is_smoothing = false
		data.params.DisableOneFrame = false
	elseif data.params.Always then
		data.is_smoothing = true
		data.position_offset = position_delta
	elseif data.params.Never then
		data.is_smoothing = false
	elseif not data.is_smoothing and position_delta.Magnitude >= data.params.EngageMin and position_delta.Magnitude < data.params.EngageMax then
		data.is_smoothing = true
		data.position_offset = position_delta
		data.last_target = targetPosition
	elseif data.is_smoothing then
		if target_delta.Magnitude >= data.params.ReEngageMin then
			data.is_smoothing = true
			data.position_offset = position_delta
			data.last_target = targetPosition
		end
	end
	target_delta = data.last_target - targetPosition
	
	if data.is_smoothing then
		if data.params.Fancy then
			if target_delta.Magnitude > 0.0 and target_delta:Dot(data.position_offset) > 0 then
				local projected_delta = projectVector(target_delta, data.position_offset.Unit)
				data.position_offset = data.position_offset - projected_delta
			end
		end
		
		data.position_offset, data.velocity = TweenService:SmoothDamp(data.position_offset, Vector3.zero, data.velocity, data.params.Time, 1000.0, deltaTime)
		position = targetPosition + data.position_offset		
		if not data.params.Always and data.position_offset.Magnitude < data.params.Disengage then
			--print("DISENGAGE", data.position_offset.Magnitude)
			data.is_smoothing = false
		end
	end

	if not data.is_smoothing then
		data.velocity = Vector3.zero
		data.position_offset = Vector3.zero
		position = targetPosition
	end
	data.last_target = targetPosition
	
	return position
end
return module
```
```lua
-- Client Script (Script with RunContext=Client)
-- That uses ReplicatedStorage/SmoothingModule to dampen out the visual
-- impact of mispredictions on the position of an object
-- Using the smoothing module script involves adding this Client Script under a Renderer object that is made Anchored, Not Collidable and Visible in the Workspace and setting a "Target" Instance Attribute on the Script that points at the Simulated object.
local smoothingModule = require(game.ReplicatedStorage.SmoothingModule)

local smoothData = smoothingModule.new({
	Time=0.15,
	EngageMin=3.0,
	EngageMax=20.0,
	Disengage=1.0,
})

local render:Part = script.Parent

local function getTargetPosition()
	local targetHandle:InstanceHandle? = script:GetAttribute("Target")
	if targetHandle == nil or typeof(targetHandle) ~= "InstanceHandle" then
		return nil, nil
	end
	local target = targetHandle:Get()
	if target == nil then
		return nil, nil
	end
	return target.Position, target.Rotation
end

render.CanCollide = false
render.Anchored = true
render.CanQuery = false
render.CanTouch = false

game.RunService.RenderStepped:Connect(function(deltaTime: number)
	local targetPosition, targetRotation = getTargetPosition()
	if targetPosition == nil then
		targetPosition = smoothData.last_target
	end
	
	smoothData.position = script.Parent.Position
	render.Position = smoothingModule.SmoothPosition(render.Position, targetPosition, smoothData, deltaTime)
	if targetRotation ~= nil then
		render.Rotation = targetRotation
	end
end)
```
