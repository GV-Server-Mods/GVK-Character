# GVK-Character

The GVK Character & Jetpack Changes mod for the GV: Deserts of Kharak server (MDK2 project; Workshop item 2657570961). Build `GVK Character Changes.csproj` to deploy to `%APPDATA%\SpaceEngineers\Mods\GVK Character Changes`. The project name has spaces on purpose: MDK2 deploys to `Mods\<ProjectName>` and the script folder is named after it, so worlds that load the old folder name keep working.

## Layout

- `ModScripts/`: the mod C# (`RemoveAutoJetpack.cs`), deployed to `Data/Scripts/GVK Character Changes/ModScripts/`.
- `Content/Data/`: `Characters.sbc`, copied to the deployed `Data/`. `Content/Data/Scripts/GVK Character Changes/SpawnWithoutGasses.txt` is a retired script kept as a note (a `.txt` is never compiled).
- `modinfo.sbmi`, `metadata.mod`, `thumb.jpg` at the root; the parent folder's `Directory.Build.targets` packs them.

## Agent skills

### Required skills

Load skills with the Skill tool before you read or edit what they cover, in every task, follow-ups included.

Baseline, loaded first for any task here (skip it for typos, README, CI or git housekeeping):
- `se-dev-kharak`: GVK server context, zones, factions, naming and the owner's workflow.
- `se-dev-mod`: the C# mod scripts (`ModScripts/`) and the ModAPI whitelist.

Triggers, loaded only when your task hits them:
- When you read or edit code that runs every tick or on many blocks (update loops, damage handlers, grid scans), load `se-mod-performance`.
- When you need an engine signature or behavior the skills don't cover, load `se-dev-game-code` to look it up.
- When you write player-facing text (Workshop description, in-game text, release notes), load `elements-of-style`.
- When you edit AGENTS.md or CLAUDE.md, load `writing-for-agents`.

## Design and reference files

Keep design notes, tool data, final renders, icons and reference images up to about 5 MB each in `Docs/design/<item>/`; put bigger sources in `C:\Users\blayl\source\reference\GVK-Character\<item>\` and link them from the design doc, never only in a session scratchpad. Full rule: `~/.agents/owner-rules/design-files.md`.
