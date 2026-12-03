# LIVORA — Free-First Technical Setup

## Purpose
Prepare a realistic, low-cost path to the first standalone playable game: **LIVORA — AURELIA: First Playable Edition**.

This document is a setup plan, not evidence that an engine project or playable build already exists.

## Current confirmed project resources
- GitHub repository: `shahmuhammed384-lgtm/Livora`
- GitHub is used for project documents, source code, and change history.
- fal is connected for optional AI media generation. A connection does not mean every model run is free; check the displayed price and obtain approval before any paid generation.
- Figma is connected for optional UI/design work. Start with its free capabilities and check plan limits.
- The project owner currently has an iPhone only. The phone can be used for decisions, approvals, and viewing results, but it is not a practical device for running Unreal Editor.

## Recommended technology direction
1. **Unreal Engine 5** — candidate game engine for the intended 3D third-person world. Confirm the current licence, supported hardware, and project requirements before committing.
2. **Blender** — free 3D modelling and asset preparation tool; use only when needed.
3. **GitHub + Git LFS where appropriate** — source control and backups. Large binary game assets may exceed ordinary Git workflows, so storage limits and LFS quotas must be checked before adding large files.
4. **Figma** — optional interface and menu design.
5. **fal** — optional AI-generated concept art and assets. Never assume a generation is free; do not submit billable jobs without a clear approved budget.
6. **AI coding agent** — use only when a compatible repository workspace/agent is actually available and authorised. The GitHub connector alone is not a full coding agent and does not run Unreal Editor.

## Important distinction: coding workspace vs GPU workstation
- A coding agent can edit source files in a supported repository workspace.
- A GPU cloud workstation is a separate Windows/Linux computer with a suitable graphics processor that can run Unreal Editor and build/test the game.
- Connecting GitHub, fal, and Figma does not create or pay for a GPU workstation, nor does it automatically give an AI agent control of Unreal Editor.
- Do not rent a cloud GPU or buy a subscription until a small prototype requires it and the exact cost is approved.

## Free-first implementation stages
### Stage 0 — project foundation
- Keep the master blueprint and this setup plan in GitHub.
- Confirm engine version and target hardware before creating project files.
- Establish folders for source, design, assets, licences, and build notes.
- Record every third-party asset's source and licence.

### Stage 1 — small standalone playable game
Keep scope intentionally small:
- One compact Old Aurelia street scene.
- One controllable third-person character and camera.
- Walking and running.
- A few buildings and simple interactable objects.
- A small objective/gameplay loop that can be completed.
- Save/load only if it can be implemented reliably in the chosen engine setup.
- A packaged build that can launch and be tested on a supported PC.

### Stage 2 — expand only after testing
- Add a small home, one simple job, basic currency, and a vehicle prototype.
- Test performance and stability before adding more content.
- Keep multiplayer, all five districts, mobile release, and 100–200-player capacity out of the first milestone.

## First milestone acceptance checklist
- [ ] Engine version and minimum hardware requirements confirmed.
- [ ] Project opens on a supported development machine.
- [ ] A small Old Aurelia scene loads.
- [ ] Player can move and camera behaves correctly.
- [ ] At least one simple interaction works.
- [ ] A repeatable gameplay objective can be completed.
- [ ] A packaged build is launched and tested.
- [ ] Project and licence notes are backed up in GitHub.

## Cost and approval rules
- Default budget: **€0 to start**.
- Do not rent cloud GPU, buy assets, purchase plugins, or trigger paid fal generations without explicit approval.
- Free tiers can have limits and may change; verify before relying on them.
- If a required task cannot be completed within the free setup, explain the blocker and present the cheapest practical option before spending.

## Current status
Planning and repository documentation only. No Unreal project, executable build, playable prototype, or cloud workstation has been created or verified yet.
