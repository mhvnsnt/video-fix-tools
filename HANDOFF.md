# HANDOFF — video-fix-tools

**Last updated: 2026-11-22 (America/New_York).**
**Repo:** `mhvnsnt/video-fix-tools` (PUBLIC), default branch `main`.
**Purpose of this file:** any agent that picks up work here reads this FIRST, then the linked docs. It states what we've done, where we're at, and what we're working toward — so the owner can say "go to this repo, pick up the work" and you just know. Update this file in the same PR whenever the state changes (add, don't delete).

## 1. What this repo is

The Open Source Animation Pipeline — tools for fixing AI-generated video back to 2D cartoon style. The repo holds the pipeline code for taking AI video that came out wrong and getting it back to clean cartoon frames. Small repo (~19 KB on main).

Current contents: `ai-body-replace/` (the body-replace tool), `AGENTS.md`, `WORKING-METHOD.md`, `README.md`.

## 2. Where we're at

### DONE
- **Archive release vft-archive-2026-10-15 (2026-10-15):** the pipeline snapshot as a release.
- **Anti-clobber laws (2026-10-17, PR #2 merged):** the owner's anti-clobber laws landed in `AGENTS.md` after the DXMMII 54k-file wipe.
- **Working method statement (2026-10-27):** `WORKING-METHOD.md` landed.

### IN PROGRESS
- Nothing is actively in progress in this repo that the repo itself records. Last push was the 2026-10-27 sweep commit (via the 2026-11-20 push batch).
- **PRE-MADE PARTS FIRST rule (open PR #3).** Standing-rule PR, unmerged.

### BLOCKED
- Nothing recorded as blocked in this repo.

## 3. What we're working toward

A pipeline that reliably turns AI video back into real 2D cartoon style — clean, solid drawings, no ghostly interpolation, no warp-and-smear. The bar (owner): tweening, not interpolation — each in-between a clean solid drawing on a tween curve, never a blend of two keys. No stills with pans and zooms standing in for movement.

## 4. Standing rules that apply here

- **Branch → PR → merge, always.** Never push to main directly. Add-only, zero-conflict PRs, no force pushes.
- **Checkpoint-and-save law:** CHECKPOINT.md first, update after every step; the repo is the save; resume, never restart.
- **No-temp-storage law:** nothing in /tmp or any wipeable location, ever.
- **Real-source-only:** build from the real sources, wired up fully — no hand-tooled lookalikes.
- **No shortcuts:** use the best tools available, not the quickest hack. No warp-and-paste when the ask is AI.
- **Tweening, not interpolation.** No ghostly AI frame interpolation — no warping, smearing, melting, or double images.
- **Never kill in-progress work.**

## 5. Key files and paths

| What | Where |
|---|---|
| Body-replace tool | `ai-body-replace/` |
| Agent rules | `AGENTS.md` |
| Method doc | `WORKING-METHOD.md` |
| Releases | `vft-archive-2026-10-15` |
| Open PR | #3 (PRE-MADE PARTS FIRST rule) |
| Related repos | `mhvnsnt/cape-jones` and `mhvnsnt/dream-girl` (the shows this pipeline serves) |

## 6. Open decisions needing the owner

- No decisions are recorded in this repo. What the pipeline fixes next is driven by the shows' needs — his call.

## 7. How to pick up

1. Read this HANDOFF.md first, then `README.md` and `WORKING-METHOD.md`.
2. Check what the shows actually need fixed before changing the pipeline (never rebuild it blind).
3. Check what other agents are already doing before starting anything.
4. Resume from the stated next step — never restart, never re-derive finished work.
5. Land work branch → PR → merge, add-only. Stage finished work to the repo as it lands.
6. Update this HANDOFF.md in the same PR when the state changes. Verify with your own eyes before claiming anything fixed.

<!-- STANDING-RULES-2026-12-16 -->
## Standing rules (owner, 2026-12-16 — correct by default, never make him repeat these)

- 2D IS 2D, 3D IS 3D LAW (user, 2026-12-16): across all show/cartoon/anime repos, 2D and 3D versions stay separate unless he merges them. Some shows are 2D-only, some 3D-only, some (e.g. Cape Jones) have both. 2D means real 2D animation: drawings, Grease Pencil rigs, generated images/frames and video made the 2D way. 3D means real 3D models/rigs animated the 3D way. Never present 3D from a flat angle or 2.5D as the 2D version, and never present 2D/2.5D as the 3D version. Higgsfield/Kling 4.5/Wan/GPT-6.3 Astra (reel 2026-12-16) get researched, pulled in and wired into all show/cartoon/anime repos under this law: generated video is a 2D-route tool (panels/frames to shots, Grease Pencil cleanup/rigs) and, for 3D shows, previz/reference/inserts only; final 3D stays real 3D rigs in Godot/Blender.

- FINISH FIRST LAW (user, 2026-12-16, all games/shows/everything): agents keep building pipelines, tests, inventories and fixes around the work instead of finishing anything; an animator/studio would have finished Episode 1 by now, AI is supposed to help not hinder, and he has nothing finished to show. From now on every project drives ONE locked-scope finished thing first (rough cut episode, playable match/build) with draft-first proof he can watch/play, polish after. No new pipeline/inventory/perfection lane may jump ahead of the finishable deliverable; reports lead with the finished/watchable/playable thing or exactly what blocks it.

- READY BEFORE CREDITS (user, 2026-12-16): never spend generation credits/money until everything is ready first (script locked, model sheets, start/end frames, prompts, voice, edit timeline) and shown to him; jumping the gun and spending to do it wrong is the failure he keeps catching. Prefer free top-level routes that do as good or better (open weights, daily free tiers) before paid credits.

- ACCOUNTS/TOOLS WIRED INTO REPOS (user, 2026-12-16): everything that can go into show/game work (tools, accounts he authorises, credit routes, top industry-standard method) gets wired directly inside the repos as a non-secret registry/pipeline pack, so he never has to repeat "go get this, go use this, find the best way" to agents again. He has Google AI Pro Flow credits, including a second Google account Marquise Whitaker Gmail account with way more Flow/Veo credits; Higgsfield free account holds 10 welcome credits untouched. No passwords/credential values in repos, ever; saved logins stay in Secure Vault, agent clicks Google/account/Continue.

- CORRECT BY DEFAULT (user, 2026-12-16): work should be done so correct that all he has to do is come in with new ideas. He should not still be repeating something said three months ago a hundred times a day. Every standing rule is applied without being re-asked, checked against the repos/memory/registry before acting and before reporting; if he has to repeat a rule, that is an agent failure to record and fix permanently, not a new instruction.

Tools/accounts registry: docs/higgsfield-anime-pipeline/TOOLS_AND_ACCOUNTS.md in show repos (Flow Pro primary incl. Marquise Whitaker Gmail Pro pool, Higgsfield free 10cr held). Anti-slop: locked model sheets, storyboard start/end frames, Frames-to-Video + Ingredients, one action per short shot, draft-select-retake, Grease Pencil cleanup, edit/sound/captions; never one-prompt text-to-video as finished shot.
<!-- /STANDING-RULES-2026-12-16 -->
