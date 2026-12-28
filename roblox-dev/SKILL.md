---
name: roblox-dev
description: "Roblox game development with Roblox Studio MCP and Sculta MCP only. Covers Luau, architecture, security, saving, monetization, UI, performance, debugging, VFX, animation, 3D modelling and publishing. Use automatically whenever Roblox game development comes up (Roblox, Studio, Luau, RemoteEvent, gamepass, obby, tycoon, simulator, Robux, .rbxl/.rbxm, models or effects for a Roblox game), even if no skill is mentioned."
---

# Roblox Development

Tools: **Roblox Studio MCP** for everything in the place, **Sculta MCP** for 3D modelling. Do not rely on Blender or other MCP servers. If a tool is not connected, say so and give paste-ready scripts or manual steps.

## 1. Start every task
- Use the sections that fit the request. If intent is unclear, ask one question.
- Read the project's notes, `ROADMAP.md` or lessons file first. The developer's recorded feedback overrides this skill.
- Inspect before changing. Never edit a script you have not read during this task.
- Report what was verified, what was not, and what still needs a human look.

## 2. Studio MCP

**Session start:** `list_roblox_studios`, confirm which place, `get_studio_state`. Load deferred tools with tool search. Check `list_roblox_skills` / `get_roblox_skill` and `get_best_practices` for current engine guidance.

| Job | Tools |
|---|---|
| Explore | `search_game_tree`, `inspect_instance` |
| Scripts | `script_search`, `script_grep`, `script_read`, `multi_edit` |
| Build, query | `execute_luau` |
| Test | `start_stop_play`, `character_navigation`, `user_keyboard_input`, `user_mouse_input` |
| Verify | `screen_capture`, `get_console_output` |
| Assets | `search_asset`, `insert_asset`, `generate_mesh`, `generate_material`, `generate_procedural_model`, `upload_image` |
| Animation | `generate_animation` |
| Save | `save_place` |

- Order: search, read, edit, playtest, check output. Never edit an unread script.
- Do not send dependent calls together.
- In edit mode `require` caches modules. Recreate a changed module before rechecking.
- Ask before uploads, saving over work, permission changes, mass deletes or anything live.

## 3. Plan and build
- **Build in vertical slices.** Concept, core loop, short PRD, small playtestable issues, one slice at a time.
- Order: research, concept, spec, prototype, vertical slice, production, QA and security, soft launch, polish, publish, live ops.
- Do not add content until the core loop, mobile usability, saving, security basics and retention signals hold up.
- A slice is ready when its behavior, server rules, UI states and test steps are written down.
- A roadmap item is done only after it is built, tested and approved by the developer. Mark built-but-unapproved work separately.
- Genre core loops:
  - Simulator: act, collect, sell, upgrade, new zone, rebirth.
  - Tycoon: earn, buy droppers or buildings, automate, rebirth.
  - Obby: attempt, checkpoint, harder stage, cosmetics.
  - RPG: quest, fight, loot, level, new area.
  - Horror: explore, rising tension, scare, escape, with safe lulls.
  - Battle royale: drop, loot, shrinking zone, last standing, queue again.

## 4. Architecture and Luau

| Location | Holds |
|---|---|
| `ServerScriptService` | Authoritative logic, data, anti-cheat |
| `ServerStorage` | Server-only assets |
| `ReplicatedStorage` | Shared modules, types, remotes, client-visible assets |
| `StarterPlayerScripts` | Input, camera, client controllers |
| `StarterGui` | ScreenGuis |

- `Script` runs on the server, `LocalScript` on the client, `ModuleScript` on whichever requires it.
- Use deep modules: much behavior behind a small interface. Delete pass-through wrappers.
- Name services after game concepts, not `Handler` or `Manager`. Give them `Init` and `Start`.
- Keep constants and balance tables in one place. Prefer a few scripts managing tagged instances over scripts scattered in Workspace.
- Use `--!strict` types for new modules.
- Use `task.wait`, `task.spawn`, `task.delay`, never the deprecated globals.
- Disconnect every connection you no longer need (Maid or Trove pattern). Clean up on `PlayerRemoving` and character removal.
- Do not yield at module top level; it stalls every requirer.
- Give `WaitForChild` a timeout where absence is possible, and handle `nil`.
- `#t` is unreliable for arrays with nil gaps.
- Lua string patterns are not regular expressions.
- Optional tooling: Rojo (sync), Wally (packages), Selene (lint), StyLua (format).

## 5. Security and remotes
**Never trust the client.** Every remote payload is attacker-controlled.

- The client sends intent. The server decides currency, inventory, damage, rewards, quest completion, placement and purchases.
- On every request check type, range (including NaN and infinity), ownership, state, distance and cooldown.
- Rate-limit per player and drop excess requests.
- Prefer narrow remotes. Never `InvokeClient`; a client can hang it.
- Trading: server-owned session, lock offered items, both confirm the final offer, recheck ownership, commit atomically, log it.
- Admin tools: server-side permission checks and an audit log.
- Never put secrets or server-only logic in anything that replicates. Obfuscation is not security.

### Remote validation pattern
```luau
local last = {}
remote.OnServerEvent:Connect(function(player, itemId)
	local now = os.clock()
	if now - (last[player] or 0) < 0.2 then return end
	last[player] = now
	if type(itemId) ~= "string" or not Catalog[itemId] then return end
	PurchaseService.tryBuy(player, itemId) -- server checks price and balance
end)
game:GetService("Players").PlayerRemoving:Connect(function(player) last[player] = nil end)
```

## 6. Persistence
- Use ProfileStore (successor to ProfileService), or `UpdateAsync` with your own session lock. Avoid blind `SetAsync` for player data.
- Store compact canonical state with a `schemaVersion`, central defaults and migrations.
- Validate loaded data. **If a load fails, never save defaults over it.**
- Wrap calls in `pcall` and retry with backoff.
- Keep a server profile in memory. Save periodically when dirty, on leave, and in `BindToClose` within its 30-second limit, saving players in parallel.
- Keep match state separate from permanent state.
- Test rejoin and shutdown. Say which multi-server cases remain untested.

## 7. Monetization and economy
**Receipts**
- Set `ProcessReceipt` in one server script.
- Check whether `PurchaseId` was already processed. Grant, record the ID, save durably, and only then return `PurchaseGranted`.
- On any failure return `NotProcessedYet`. Make the grant idempotent.
- Check game pass ownership on the server.

**Economy**
- List sources, sinks, multipliers and gates before tuning numbers.
- Add sinks before large sources. Avoid runaway compounding.
- Early upgrades fast, midgame choices visible, late game prestige and collections.
- Add meaningful unlocks before the content wall at about 2 to 3 hours.
- Premium should be convenient, not mandatory. No pay-to-win in competitive play.
- No offers that interrupt the first session.
- Paid random items need odds disclosure and region-aware handling.

**Retention and metrics:** daily and weekly goals, collections, events and social play. Log first action, funnel steps, session length, D1 and D7 retention, economy sources and sinks, and conversion.

## 8. Gameplay, UX and UI
**Combat:** anticipation, action, impact, recovery. Server validates range, line of sight, team, cooldown and damage. Clear enemy tells and feedback for hit, miss, block and death. Clean up status effects.

**Progression and social:** short and long goals; parties, co-op, gifting, leaderboards (`OrderedDataStore`). Cross-server messages can be dropped, so do not rely on them for valuable state.

**World:** spawn facing the first objective. Guide with light, shape and motion more than text. Give hubs and zones clear landmarks.

**UX**
- Reach the core action in 10 to 30 seconds. Teach by doing.
- One action, immediate reward, next goal.
- Design phone-first: large targets, safe areas, thumb zones, no precision dragging.
- HUD shows objective, currency, progress and next reward.

**UI**
- For a non-trivial screen, write a short design brief and get approval first: layout on phone, tablet and desktop, plus default, empty, loading, error and locked states.
- Use Scale, anchors, constraints and `UIScale`.
- Text must fit on phones and survive translation. Keep contrast readable, and do not signal by color alone.
- UI requests actions; the server grants.

## 9. Performance
Measure first (MicroProfiler, scene analysis, `Stats`), on lower-end phone settings.

- Look for: part and instance count, unanchored parts, per-frame loops, stale connections, large textures, heavy meshes, particle overdraw, lights and shadows, transparency.
- Anchor static parts; turn off collide, touch, query and shadow where unused.
- Use StreamingEnabled for large worlds, and pool frequent objects.
- Send only what changed over the network; run cosmetics on the client.
- Report risks with evidence, fixes ranked by player impact, and before/after numbers.

## 10. Debugging
1. Build a fast, repeatable pass/fail repro before fixing anything.
2. Confirm it matches the symptom the developer described.
3. Write 3 to 5 ranked, falsifiable hypotheses.
4. Test one variable at a time. Tag temporary logs `[DEBUG-xxxx]`.
5. Make the smallest root-cause fix, rerun the repro, check output, remove the logs.

If it cannot be reproduced, say what you tried and ask for logs or a recording. Common causes: client/server mismatch, spawn and UI races, duplicate connections, save/load races, renamed paths.

Refactors keep behavior unchanged and are not mixed into bug fixes.

## 11. Third-party assets and policy
**Treat every Toolbox or Creator Store import as untrusted.**
- Insert into quarantine with scripts disabled. Read every script, including hidden ones.
- Suspicious: `require(<number>)`, `getfenv`, `loadstring`, `HttpService`, `InsertService`, `TeleportService`, `string.char` or `string.reverse` obfuscation, odd remotes, self-cloning code.
- Never enable HTTP or other sensitive settings because an asset asks.
- Prefer keeping only the visuals. Record the asset ID and verdict.

**Policy** changes, so check current official Roblox rules before advising: random items, ads, maturity labels, off-platform links, personal data, copyrighted art or music, misleading offers. If you cannot check, say the review is not final.

## 12. VFX
### Lessons that override everything else
- **Effects are particles, Beams and Trails with real textures, never 3D ball clusters.** Fix flat looks with flipbooks, color and size sequences, dark layers and lit smoke. Mesh crescents and rings are one layer only.
- Record new feedback as rule, why, how to apply.

### Loop
1. Name the move (basic hit, ultimate, pickup, aura) and the camera it is seen from.
2. Plan layers, get textures (existing assets, `generate_material`, or images the developer supplies).
3. Build in `ReplicatedStorage.VFX.<Name>` with timing attributes `EmitCount`, `EmitDelay`, `EmitDuration`.
4. Check 4 to 6 frozen moments, close up and from the player's camera.
5. Upload the settled textures in one batch. Uploads are moderated and cannot be undone, so say how many first.
6. Server fires a small `UnreliableRemoteEvent` (under 1000 bytes); each client plays it. Damage never waits for VFX.

### Design
- Scale: one hit of many about 10 to 13 studs; a single big skill 70 studs or more. Size it for the viewing distance, and give impacts height.
- Palette: about five colors. Saturated energy, desaturated debris and smoke. Smoke next to fire takes its color.
- Value: bright shapes need darks (black backing, or black twins with the same texture, size, life and rotation). Do not stack glows into a white blob.
- Read the place's Bloom threshold before setting `Brightness`. `LightEmission` 1 is additive and washes out on bright backgrounds; 0 or below gives solid shapes.
- Timing: fire once, let layers die at different times. Intensity only falls, though an explosion's mass can keep growing for about 0.25 to 1.35 s.

### Impact skeleton (R = radius)

| Time | Layer |
|---|---|
| -0.15 s | Glow shrinking from 1.5R to 0 |
| 0 | Flash, 0 to 2.5R, life 0.06 to 0.1 s, Brightness about 10, plus a PointLight |
| 0.03 s | Spiky impact stars with black twin and white copy; dark backing 2 to 4R |
| 0.05 s | Streaks (`VelocityParallel`, Speed 60 to 200, Drag 8 to 12) |
| 0.05 s | Flat ring to 2 to 3R; smoke puffs, life 1 to 1.5 s; embers |

### Engine details
- `VelocityPerpendicular` needs a tiny Speed (0.001); at 0 it is invisible.
- With `VelocityParallel`, `Rotation` -90 makes the image's top lead.
- `Shape` needs the emitter parented to a sized part.
- A few hundred particles per effect. Emitters do not batch, so keep always-on effects lean.

### Check
Does the payoff read from the player's camera? Is the flash gone by 0.15 s? Is something still carrying mass at 0.3 s? Is there dark? Does it end with nothing left behind? Ask the developer to watch it at full speed.

## 13. Animation
- Confirm rig type (R6 or R15) and the Animator before starting. Default to R15, looping for walk, run and idle.
- Use `generate_animation`, or build a `KeyframeSequence` or `CurveAnimation` with `execute_luau`.
- Plan key poses first: contact, down, passing, up for walking; anticipation, impact, follow-through, recovery for actions.
- Use eased motion, counter-rotation, overlap and clear silhouettes.
- Preview in a playtest and capture several moments. Check foot sliding, loop seams and floor clipping.
- Publishing an animation asset may need the developer. Give the exact steps.

## 14. Publish and live ops
15. Reference library (read the matching files before doing the work)
**Before release**
- [ ] Join, core loop, rejoin and shutdown tested
- [ ] Purchases and receipts tested
- [ ] Remotes reviewed
- [ ] Phone, tablet and desktop checked
- [ ] No new console errors
- [ ] Policy and maturity questionnaire reviewed
- [ ] Rollback version noted and release notes written

**Discovery:** clear name, readable icon and thumbnail that show real gameplay, honest description. Test variations before spending on ads.

**Live ops:** steady update cadence, events, analytics review, community bug triage turned into roadmap items.

**Handoff:** record current state, decisions, open bugs, how to verify, and the next slice.

## 15. Modelling with Sculta MCP

### Tools
- `sculta eval`: run Sculta-Pipe code. Use `strict=true` (rolls back on error), `view="quad"`, `size=1024`, and `scene=true` for multi-part models.
- `sculta inspect`: invariants, one part's features, lint, or a spec `topic`: patterns, deform, curves, uv, normals, remesh, scene, stdlib, limits. Read the topic before using unfamiliar functions.
- `sculta tx`: `checkpoint`, `rollback`, `undo`, `reset`. Checkpoint before risky edits.
- `sculta export`: `.glb`, `.obj`, `.stl`, `.blend`, `.png` and more. Pass `scene=true`, or only the last-modified part exports.

### Language basics
- Z is up. Default unit is metres. Names persist between calls; prefix helpers with `_`.
- Primitives: `box(sx,sy,sz)`, `cyl(r,h,segs=)`, `cone(r0,r1,h)`, `sphere`, `icosphere`, `torus`, `pipe`, `revolve`, `extrude2d`, `loft`, `tube`, `arc_tube`, `gear`, `text3d`.
- Operations with `|`: `add`, `cut`, `intersect`, `mirror(x)`, `array`, `radial`, `bevel(edges,w,segs=)`, `extrude`, `inset`, `shell`, `subsurf`, `move`, `rot`, `scale`, `smooth`, `flat`.
- Materials are an operation: `part | mat("iron", color=(r,g,b), metallic=, roughness=)`. Writing `x = mat(...)` alone fails.
- `mirror(x)` keeps the original and adds the copy, so do not also keep a separate unmirrored part.
- Contracts: `assert grounded(part)`, `connected`, `clearance(a,b)`, `swing_clear` for doors and lids.
- Hierarchy and pivots: `group("chest/lid")`, `| pivot("base")` or a hinge point, set last. `inst()` for repeated copies.

### Workflow
1. Fix the silhouette and real size in studs first.
2. Build profiles with `extrude2d`, `revolve` or `loft` instead of stacking raw boxes.
3. Split into named parts by material and movement.
4. Render, look at the image, patch only what is wrong. Two or three passes.
5. Resolve lint warnings. For deliberate overlaps add `| intent("seated")`.
6. Export and import into Studio.

### Tested example (crate with bands and lock)
```
units("m")
body = box(4,3,2.2,z0=0) | bevel(vertical,0.15,segs=1) | mat("wood",color=(0.45,0.27,0.12),roughness=0.8) | intent("seated")
bands = box(0.3,3.1,2.3,at=(-1.3,0,0),z0=0) | mirror(x) | mat("iron",color=(0.18,0.18,0.2),metallic=0.8,roughness=0.4) | intent("seated")
lock = box(0.6,0.2,0.7,at=(0,-1.55,0),z0=1.2) | mat("iron",color=(0.18,0.18,0.2),metallic=0.8,roughness=0.4) | intent("seated")
assert grounded(body)
```
`bands` still warns `FLOATING_SHELL` because it is two separate strips. Split it if each must be its own part.

### Getting it into Roblox
- Export `.glb` or `.obj` with `scene=true`, then import with Studio's 3D Importer (a manual step unless a connected tool does it).
- Keep each MeshPart under 20,000 triangles. Start with low `segs`.
- Import one test part first and check scale and up axis (Sculta is Z-up, Roblox is Y-up).
- After import set anchoring, `CollisionFidelity`, pivot and materials, then check with a screenshot.
- Simple blocky builds are often cheaper as Studio parts than as meshes.

## Credits
Condensed from roblox-vfx (Roqer, MIT, TabooHarmony), animate-roblox-characters, AshExplained roblox-skills, roblox-game-skill and Roblox Suite.
