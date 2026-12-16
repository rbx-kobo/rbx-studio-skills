---
name: rbx-generate-3d
description: How to generate a 3D mesh with AI in Roblox Studio - GenerationService through execute_luau, or the generate_mesh tool - including paid models and their prices. Read before generating, and whenever the user asks to generate, create, make, model, or sculpt a 3D object, prop, or mesh.
---

# Generating 3D Meshes

This skill covers generating a mesh (a `Model` of `MeshPart`s) from a text prompt or an image. Not covered here: textures (`generate_texture`), materials (`generate_material`), procedural models (`generate_procedural_model`), splitting an existing mesh (`segment_mesh`), animations, avatars, whole scenes (`generate_scene`), and finding existing assets (`search_asset`, read `rbx-search-asset`).

## 1. When to use it

- The user wants an existing asset ("find", "insert", "get me a free tree from the store", "use my model"): don't generate. Use `search_asset` and `insert_asset`.
- The user wants to change an object that already exists: this skill doesn't apply.
- Otherwise, for a new detailed or organic object, or when the user asks for a mesh, generate one as below.

Make one call per object. For "a table with four chairs", generate the table and the chair (once, then copy it with Luau), not one object containing everything. For a whole room, area, or level, use `generate_scene`.

Generation takes from tens of seconds to a few minutes. Jobs started through `GenerationService` run in the background. If the `generate_mesh` tool has an `async` argument, set it to `true` when you have other work to do, then call `wait_job_finished` with the returned `jobId` only when you need the result.

## 2. Generate the mesh

Generate meshes through `GenerationService` with `execute_luau` when Studio offers it, and fall back to the `generate_mesh` tool otherwise (step 5). Either way, start by writing a good request.

### Step 1: Write the request

**Prompt:** describe one object, not a scene. Keep the user's words and add what helps: shape, materials, colors, style, condition. Leave out the background, the ground, the lighting, and other objects.

| User says | Better prompt |
| --- | --- |
| "a sword" | "a medieval steel longsword with a leather-wrapped grip and a gold crossguard" |
| "a tree in the park" | "a large oak tree with a thick trunk and full green canopy" |
| "low poly cartoon mushroom" | "a cartoon red mushroom with white spots, low poly style" |

**Size:** estimate the object's bounding box in studs (`x` width, `y` height, `z` depth) whenever you can. One stud is about 0.28 m. Reference sizes: a character is about 5 studs tall, a door about 7 × 4 studs, a car about 6 × 5 × 14 studs. If the user gives a size, convert it to studs and use it exactly.

**Triangles:** 12 to 20000. Leave it out unless the user asks for low poly, a triangle budget, or better performance.

**Parts:** if the user names parts ("a car with a body and four wheels"), you'll need them split, at most 8 names (step 5).

### Step 2: Choose the model

Use the registry's free model unless the user asks for a specific or higher-quality model. Every model, free or paid, is a registry model: find it with `ListGenerationModelsAsync` and pass its `modelId`.

A paid model costs the user credits. The charge is made when the generation completes, and a started generation can't be canceled. So before you start one:

1. Find a model with `ListGenerationModelsAsync`. It returns JSON text; return it from `execute_luau` so you can choose a model:

```lua
local GenerationService = game:GetService("GenerationService")
return GenerationService:ListGenerationModelsAsync({ query = "image to 3d" })
```

   `ListGenerationModelsAsync` takes `query`, `category`, `limit`, `cursor` and `tags` (an array), all optional. Then get the selected model's schema in a separate call; `schema.input.properties` lists the fields to send:

```lua
local GenerationService = game:GetService("GenerationService")
return GenerationService:GetGenerationModelSchemaAsync("<model id>")
```

2. Get its price, passing the `Input` you'll send, and the user's balance:

```lua
local GenerationService = game:GetService("GenerationService")
local pricingJson = GenerationService:GetGenerationPricingAsync(
	{ "<model id>" },
	{ prompt = "a weathered bronze statue of a lion" }
)
local balanceJson = GenerationService:GetGenerationBalanceAsync()
return "pricing " .. pricingJson .. "\nbalance " .. balanceJson
```

   `balance` has `RobuxBalance`, `FreeCreditsRemaining`, `FreeCreditsDailyAllowance` and `DailyLimitRemaining`; a field is `null` when the service doesn't report it. A model with `premium` false is paid from free credits, and one with `premium` true is paid directly from the Robux balance.
3. Treat the model as paid unless `premium` is false **and** `estimatedPrice` is 0. If it is paid, or the price is missing or can't be read, **stop and ask the user before any start call**. Your message must name the model, give `estimatedPrice` in Robux, show the `Input` you'll send, say what the charge comes out of (the Robux balance for a premium model, the free credits otherwise) with its current amount from `balance`, and say that the charge can't be undone. If `balance` can't be read, say so instead of guessing. If the amount available is less than the price, tell the user and don't offer to start. Then end your turn and wait for a reply. These are not agreement:
   - the user asking you to generate, to use a model, or to "try", "test" or "check" it, even by name, because they haven't seen the price;
   - an earlier "yes", or agreement to a different model, input or mode;
   - a price you showed earlier in the same message in which you start the job.

   Never start a paid generation to test the flow, or to find out whether it works. If the user changes the model or the `Input` (including `mode`, `texture` and similar options), the price may change: price it again and ask again.

If these methods are missing or fail, you can't show a price or tell which model is free, so use the `generate_mesh` tool (step 5).

### Step 3: Start the job

Before you run this for a paid model, the user must have agreed to its price in their latest reply (step 2). If you don't have that, go back to step 2 and ask. Check that Studio offers the job methods, then start the job. Run this with `execute_luau`:

```lua
local GenerationService = game:GetService("GenerationService")
local HttpService = game:GetService("HttpService")

local available = pcall(function()
	return GenerationService.StartModelGenerationAsync
end)
if not available then
	return "unavailable"
end

local key = HttpService:GenerateGUID(false)
return "available " .. key
```

Each `execute_luau` call is a separate chunk. `execute_luau` shows only the **first** value a chunk returns, so always return one concatenated string (`return "available " .. key`, `return "jobId " .. jobId`), never several values. Replace the `IdempotencyKey` placeholder with the exact key returned above; the start call returns its `jobId`. Keep both values until the result is placed. Generate the key in its own chunk, never in the chunk that starts the job: if the output is lost, the key is lost and the job can't be recovered.

Pass the model's registry `modelId` from `ListGenerationModelsAsync` as `ModelId` (for example `"meshy/v7.1/image-to-3d"`), and the input fields from its schema. The fields are the `input.properties` of `GetGenerationModelSchemaAsync`. Models take only their own fields, and the gateway rejects any others; field names differ between models (for example `roblox/model-gen` takes `textPrompt` and `suggestedSize`, while Meshy takes `prompt`), so never reuse the field names from another model's example. Text-to-3D models take a prompt:

```lua
local GenerationService = game:GetService("GenerationService")
local jobId = GenerationService:StartModelGenerationAsync({
	ModelId = "meshy/v7.1/text-to-3d",
	Input = { prompt = "a weathered bronze statue of a lion", mode = "full" },
	IdempotencyKey = "<key returned above>",
	DisplayName = "Lion statue",
})
return jobId
```
Image-to-3D models (such as `meshy/v7.1/image-to-3d`) take one Roblox Image asset id and no prompt. Multi-image models (such as `meshy/v7.1/multi-image-to-3d`) take 1 to 4 ids of views of the same object:

```lua
local GenerationService = game:GetService("GenerationService")
local jobId = GenerationService:StartModelGenerationAsync({
	ModelId = "meshy/v7.1/image-to-3d",
	Input = { imageAssetId = 1234567890, texture = true },
	IdempotencyKey = "<key returned above>",
	DisplayName = "Lion statue",
})
return jobId
-- Multi-image: Input = { imageAssetIds = { 111, 222, 333 }, texture = true }
```

- Pick an image model when the user gives a reference image and wants the object in it, and a text model otherwise. Price the model the user will actually run.
- The id must be an Image asset the user can use, such as one they uploaded. An image attached in the chat or stored with `store_image` (`IMAGEID_<id>`) isn't an asset yet; for those, use the `generate_mesh` tool with `modelId` and `hintImage` (step 5), which uploads the image for you.
- `texture` defaults to `true`. Pass `false` only if the user wants an untextured mesh.
- A triangle budget, if the model supports one, is an input field in the model's schema, and its name and range differ between models. Look for it in `input.properties`, set it only when the user asks for low poly or a budget, and keep it inside the range the schema gives. Some options change the price, so include every field you'll send when you price the `Input`.

- If the method is missing, or the call fails with "is not enabled", go to step 5.
- `ModelId` and `IdempotencyKey` are required. The key must be a UUID, as `HttpService:GenerateGUID(false)` returns; the gateway rejects anything else. Keep the key until the result is placed. Write it down in your notes, and set it as an attribute on any placeholder you create (`placeholder:SetAttribute("GenerationKey", key)`).
- Starting again with the same key and the same request returns the same job and doesn't charge again. Use that to recover after a dropped connection, a failed `execute_luau` call, or a Studio restart. Never make a new key to retry; that starts, and charges for, a second generation.
- Start independent generations together, then check each.

### Step 4: Check the job, then load the result

Generation takes from tens of seconds to a few minutes. Don't wait inside one `execute_luau` call. Check the status in later calls, about every 15 seconds, and do other work in between:

```lua
return game:GetService("GenerationService"):GetModelGenerationStatus("<jobId or key>")
-- { JobId, Status, ModelId, IdempotencyKey?, Error?, AssetId? }
```

`Status` is `Submitting`, `Pending` or `Running` while it works, then `Completed`, `Failed` or `Canceled`. When it's `Completed`, load and place the result:

```lua
local GenerationService = game:GetService("GenerationService")
local model = GenerationService:LoadModelGenerationResultAsync("<jobId or key>")
model.Name = "LionStatue"

-- Paid models don't take a size, so scale the result to the size you chose in step 1.
local target = Vector3.new(4, 6, 8)
local _, extents = model:GetBoundingBox()
local factor = math.min(target.X / extents.X, target.Y / extents.Y, target.Z / extents.Z)
model:ScaleTo(model:GetScale() * factor)

-- Place it where the camera is looking, as Studio's Insert does: the first surface the camera ray
-- hits (terrain or parts), else the Y = 0 plane, else 512 studs ahead. The model rests against that surface.
local camera = workspace.CurrentCamera
local origin, direction = camera.CFrame.Position, camera.CFrame.LookVector
local hit = workspace:Raycast(origin, direction * 2048)
local location = hit and hit.Position
if not location and math.abs(direction.Y) > 1e-5 then
	local t = -origin.Y / direction.Y
	if t >= 0 and t < 512 then
		location = origin + direction * t
	end
end
location = location or origin + direction * 512
local placementNormal = hit and hit.Normal or Vector3.yAxis

local boxCFrame, boxSize = model:GetBoundingBox()
local halfExtents = boxSize / 2
local surfaceOffset =
	math.abs(placementNormal:Dot(boxCFrame.RightVector)) * halfExtents.X
	+ math.abs(placementNormal:Dot(boxCFrame.UpVector)) * halfExtents.Y
	+ math.abs(placementNormal:Dot(boxCFrame.LookVector)) * halfExtents.Z
local targetCenter = location + placementNormal * surfaceOffset
model:PivotTo(model:GetPivot() + (targetCenter - boxCFrame.Position))
model.Parent = workspace
return model:GetFullName()
```

- Place the model before setting `Parent`, so the ray can't hit the result itself. The ray finds the nearest surface under the camera, so a new result can land on an earlier one. When the user names a position or an object to put it beside, use that instead.

- A result is published as an asset in the user's inventory the first time it's loaded. Loading it again by the same id or key inserts the same asset; it doesn't publish again.
- The job methods don't split a result into named parts. For that, use the `generate_mesh` tool with `segmentation: "explicit"` (step 5).
- The job list is kept for the Studio session. After a restart, `GetModelGenerationStatus` doesn't know the job; call `StartModelGenerationAsync` again with the same key and request.

### Step 5: Fallbacks

If Studio doesn't offer the job methods:

**The `generate_mesh` tool:**

   ```
   generate_mesh({
     textPrompt: "a weathered bronze statue of a lion sitting on a stone plinth",
     size: { x: 4, y: 6, z: 8 },   // studs; optional
     maxTriangles: 5000,            // optional
     segmentation: "auto",          // optional
     partNames: "...",              // only with segmentation "explicit"
     async: true,
   })
   ```

   - `segmentation`: omit it, or pass `"auto"`, when the user didn't mention parts. `"none"` when they want one piece. `"explicit"` when they name the parts, with `partNames` as a comma-separated string or a JSON array of at most 8 names.
   - If the tool has a `modelId` argument, use it only for a model confirmed free by a successful pricing lookup in step 2. If pricing is unavailable or fails, don't pass `modelId`; use the tool's default model or tell the user you can't safely select a paid model. A text-to-3D model uses only `textPrompt`. An image-to-3D model uses only `hintImage` (an `IMAGEID_<id>` from an attached image or `store_image`), which the tool uploads for you.
   - `hintImage` also works without a `modelId`: the mesh follows the image, and `textPrompt` may be omitted.
   - The result is a `Model` named after `textPrompt`, made of `MeshPart`s, in `Workspace`. The response includes `generationName` and `publishedAssetId`.

If a paid model isn't available any of these ways, tell the user; don't switch to another model without asking.

### Errors

Report these to the user instead of retrying in a loop:

- **"is not available":** that `ModelId` can't be used here. Pick another model from `ListGenerationModelsAsync`.
- **Status 403:** usually not enough credits, or not allowed. Tell the user what the message says.
- **Status 409:** the key was already used for a different request. A changed request needs a new key, and a new agreement to the price if it's paid.
- **Status 429:** too many requests. Wait a minute, then start again with the **same** key.
- **`Failed` or `Canceled`:** tell the user the `Error`. Ask before trying again, since a paid retry is a new charge.

## 3. After generating

- Use the result: check it exists in `Workspace` (by the returned name), then do any follow-up the user asked for, such as positioning, parenting, or applying a material.
- Don't retry a successful generation because you'd have phrased the prompt differently. Retry only on an error, or when the user asks.
- If a call fails with a quota, moderation, or permission error, tell the user what the error says rather than retrying in a loop.
- Tell the user what was created and where it is.
