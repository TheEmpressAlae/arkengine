# ASA Config And Marker Learnings

Reviewed from local Codex project notes and chat history on 2026-05-16.

This document keeps the reusable Ark: Survival Ascended learnings that are safe
to store with the public `arkengine` repository. It intentionally omits raw chat
logs, credentials, local account details, and personal Windows maintenance
inventory.

## Project Scope

- Treat this work as Ark: Survival Ascended only.
- Ignore Ark: Survival Evolved paths, assumptions, and config behavior unless a
  note is only being used to reject it as out of scope.
- Prefer explicit names such as `Ark: Survival Ascended` or `ASA` in docs and
  future scripts.

## Important Config Files

Common ASA Windows config directory:

```text
C:\Program Files (x86)\Steam\steamapps\common\ARK Survival Ascended\ShooterGame\Saved\Config\Windows
```

Files to review or preserve before changing active config:

- `Engine.ini`
- `GameUserSettings.ini`
- `Game.ini`
- `Input.ini`
- `PrimalConsole.ini`

For reinstall or restoration work, keep a separate backup copy of at least
`Engine.ini` and `GameUserSettings.ini` before applying edits.

## Explorer Marker Cleanup Rules

When cleaning `SavedMinimapMarks=` entries from `GameUserSettings.ini`:

- Preserve every marker entry.
- Do not invent marker entries.
- Do not delete marker entries.
- Do not alter coordinates, IDs, colors, icons, map names, tags, or non-name
  fields.
- Preserve `MISSED` in marker names, but do not let it control category
  sorting.
- Validate marker counts before and after any transform.
- Detect concatenated marker boundaries before sorting.
- Only operate on `MapName="TheIsland_WP"` explorer-note or dossier-style
  markers unless a task explicitly expands scope.

Useful category rules from the recovered review:

- Above ground: all non-cave, non-underwater Island note and dossier markers.
- Cave: upper south, lower south, carno cave, central cave, lava cave, tek cave,
  swamp cave, and validated `ug` entries.
- Underwater: Lost Hope, Lost Faith, and validated `uw` entries.

## Validated Marker Outcomes

Recovered validation passes kept marker counts stable:

- Live-review marker count: 289 before and 289 after.
- Concatenated marker boundaries found in the final preview: 0.
- Final category count under current rules: 191 above ground, 20 cave, and 18
  underwater.

Validated naming and category conclusions:

- `m n` was approved as `m y` for 31 marker names.
- `nerv note 26` was previewed as `n n 26`.
- `central dos tapajera` was validated as Central Cave.
- `swamp dos terror bird` and `swamp dos titanosaur` were validated as Swamp
  Cave.
- Placeholder `???` entries were validated as She Who Waits.

## Crash Review Notes

The latest reviewed ASA crash was an `EXCEPTION_ACCESS_VIOLATION` inside
`ArkAscended.exe`, not an out-of-memory failure and not a clear D3D device
removed or GPU-driver crash.

The practical read from that crash was a modded-server content fault. The
strong suspect was a modded `S-Rhynio` actor from `S-Dino Variants`, because the
crash happened while that actor was involved and the machine still had plenty
of memory available.

Triage order for similar future crashes:

1. Check whether the crash says out-of-memory or D3D/device-removed.
2. Check the map, active mod count, and player/creature actor in
   `CrashContext.runtime-xml`.
3. Compare the newest crash with the previous crash for repeated actors,
   maps, mods, or call-stack patterns.
4. Treat repeated modded creature/content access violations as a server/mod
   stack problem before blaming local PC hardware.

## Safe Change Workflow

1. Back up active ASA config files.
2. Generate preview output instead of editing active files first.
3. Confirm file size, line count, and marker count before and after.
4. Confirm no concatenated marker boundaries remain.
5. Apply only the reviewed config changes.
6. Launch ASA and verify the affected map, markers, and graphics settings.
