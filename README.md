# Roblox Rojo pilot

This pilot owns `ServerScriptService/RojoPilot_F4B73A` and its source-backed contents. The root and `ServerScriptService` preserve unknown children. All other scripts, services, world geometry, UI, and place settings remain Studio-managed. This repository contains one new server script and no imported place content. The build is a pilot place for inspection.

| Source | Studio instance |
| --- | --- |
| `src/pilot/` | `ServerScriptService/RojoPilot_F4B73A` |
| `src/pilot/PilotSmokeTest.server.luau` | `ServerScriptService/RojoPilot_F4B73A/PilotSmokeTest` (Script) |

## Build and serve

Install [Rokit](https://github.com/rojo-rbx/rokit/releases/tag/v1.2.0) and put its bin directory on your PATH. Run these commands from this repository:

```powershell
rokit install
rojo --version  # Expected: Rojo 7.8.1
New-Item -ItemType Directory -Force build | Out-Null
rojo build default.project.json --output build\RojoPilot.rbxlx
rojo plugin install
rojo serve default.project.json --address 127.0.0.1 --port 34872
```

Run the plugin install with Studio closed. The matching plugin is also available from the [Rojo 7.8.1 release](https://github.com/rojo-rbx/rojo/releases/tag/v7.8.1). If you have another copy of the Rojo plugin, use Studio's plugin manager to disable that copy before testing.

## Review in Studio

1. Save a local backup of the original place. Open a separate duplicate for testing. Check in Explorer that `ServerScriptService/RojoPilot_F4B73A` is unused.
2. In the Rojo plugin, set confirmation to **Always**. Connect to `127.0.0.1` on port `34872`. Review the proposed changes before accepting. Expect the new pilot folder and its Script. Abort if the patch changes any unrelated instance.
3. Save a small edit to the print string in `src/pilot/PilotSmokeTest.server.luau`. Confirm the source change in Studio, then press Play and check Output for the edited message.
4. Stop the playtest, disconnect the plugin, and stop Rojo with Ctrl+C. Discard the test copy or reopen the pre-sync backup to return to the previous place. To revert only your smoke-test edit, run `git restore -- src/pilot/PilotSmokeTest.server.luau` after checking that it contains no other work you need.

## Migrate an existing script

Keep the backup and work in a test copy. Move one small script or cohesive folder at a time. Copy the source to disk and record its class, properties, instance path, dependencies, and child instances. Add the narrowest mapping that preserves its intended path, then review the proposed patch and playtest the test copy. Keep surrounding objects Studio-managed. After the test passes, commit the mapping and source together before migrating the next script.
