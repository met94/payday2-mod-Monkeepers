# Maintaining the Monkeepers 87.x fork

Public-facing documentation is [`README.md`](README.md) and
[`MENU_OPTIONS.md`](MENU_OPTIONS.md). This file is for whoever works on the
fork: verification state, compose rules, gates and the release procedure.

## What this repository is

Community fork of TdlQ's Monkeepers (upstream r87). Fork releases 87.1-87.4.
Auto-updates come from this repository's GitHub releases, not from
`pd2mods.z77.fr` (the upstream feed only knows the upstream package).

Verification is static (248.2 game Lua + suite contract) plus one log line. The
log line proves *a* Monkeepers build loaded, not which one: the 87.2 tree ran on
2026-11-01 (`Setting up mod 'Monkeepers'` in `mods\logs\2026_11_01_log.txt`, no
`FATAL ERROR`). Still open for a live card:

- bots pick up bags from shelves and register carry objectives;
- bots clear their shooting/advancing state after a Keepers-forced action
  expiry;
- bag transport, ziplines and vehicle dropzones behave as in 87.2.

## Load order and composition

Load order is fixed and ships in each `mod.txt`; never change a `priority`, and
never rename the folder — the name is the SuperBLT dependency key.

Monkeepers loads after LIES and before Iter/Keepers; Keepers is a hard
dependency (`dependencies` in `mod.txt`). The route engine calls
`Keepers:get_special_objective`, `Keepers:on_completed_SO`,
`Keepers:on_failed_SO` and Keepers' interactable queries directly, so a
standalone install is unsupported.

- **LIES owns `TeamAILogicIdle.action_complete_clbk`.** Since 87.3 Monkeepers
  does not hook that function; the expired-action guard comes from the suite's
  LIES build (`lua/teamailogics/teamailogicidle.lua:434`, keeping the
  `shoot`/`walk` branches right after it). Stock upstream LIES does not carry
  that guard, so a Monkeepers-only install on stock LIES keeps stock behaviour.
- **Monkeepers owns bag logistics**: where bags go, whether a bot may use a
  zipline for a bag, and which vehicle dropzones accept a bag. Keepers supplies
  the objective objects.
- **Iter** owns navigation and **Useful Bots** owns bot combat; Monkeepers
  hooks neither.
- The only override left in `lua/interactionext.lua` is the shelf-carry fix
  (`InteractionExt.set_active`, a wrapper).

## Changes in 87.4

Documentation only: README states the tested AI suite, links the repositories
and uses the fork's relabeled LIES versions (`8.57.x`); shipped docs no longer
publish a load-order table or priority numbers.

## Changes in 87.3

- `lua/teamailogicidle.lua` and its hook are retired; LIES (8.57.2+) owns the
  `action_expired` guard. Why: the wrapper delegated normal completions but ran
  its own reduced body once `internal_data.action_expired` was set; that body
  copies only the `turn` and `act` branches, and the flag is only dropped when
  the idle logic is re-entered, so `shoot`/`walk` completions stopped clearing
  `internal_data.shooting` / `advancing` for the rest of the session.
- Residual, unchanged by the removal: the LIES guard only suppresses
  `objective_failed_clbk` for a later interrupted `act` in the same idle
  session; such an action is neither completed nor failed. The expiry case
  completes.
- `lua/interactionext.lua` keeps the shelf-carry fix; the file-scope
  `if not Keepers then return end` check is gone. That it always fired is a
  hypothesis, not proven — the require order suggests `_G.Keepers` was already
  set (`lib/setups/setup.lua:43` -> MenuManager -> `Keepers` global, before
  `lib/setups/gamesetup.lua:160` requires InteractionExt). Harmless either way:
  the hook is a wrapper.

## Changes in 87.2

- Priority and the hard Keepers dependency (see above).
- `TeamAILogicIdle.action_complete_clbk` became a conditional wrapper; 87.3
  removed it entirely. Two corrections to that entry: `objective.action_duration
  = 0` is set by Keepers' `lua/teamailogicidle.lua:15`, not the 248.2 game file,
  and the suite's LIES carried the `action_expired` guard from 8.57.2 on — it was
  never an unreleased target.

## Changes in 87.1

- Ziplines with usage type `"both"` (person and bag) are bag-capable.
- Vehicle dropzones not accepting loot are skipped instead of being handed bags
  they refuse; filters mirror the 248.2 `_loot_filter_func` (explicit per-carry
  filters win, `allow_only_filtered` refuses unlisted carries, otherwise unique
  loot or bag-value carries are accepted).
- Auto-updates moved to this repository's GitHub releases.

## Repository layout

```text
lua/        route engine, bag/carry hooks, zipline and vehicle adapters
menu/       SuperBLT options menu definition
loc/        translations
changelog.txt   release notes / player notes
mod.txt     hooks, version, priority, dependencies
```

## Gates

```powershell
tools\luajit\luajit.exe -bl lua\*.lua
```

For files that mirror a game function body, run the workspace free-variable
check (`node tools\lua-freevars.mjs <modfile> --game <gamefile>`) before
committing.

## Release checklist

1. Keep `changelog.txt` newest-first with `Revision <version> — <date>` blocks
   ending in a `Player notes:` line.
2. Bump `version` in `mod.txt` and the version mentions in `README.md`.
3. Run the syntax gate above; for behaviour changes also run the workspace
   `crossmod-check --strict` against the full suite.
4. Build a zip whose single root folder is `Monkeepers`, containing `mod.txt`,
   `lua/`, `menu/`, `loc/`, `changelog.txt`, `README.md`, `MENU_OPTIONS.md`,
   `LICENSE`, `tdlq.dds` — and **not** `MAINTAINING.md`.
5. Tag `v<version>`, publish the zip plus a `meta.json`
   (`ident` `Monkeepers`, `version` equal to `mod.txt`, `download_url`,
   optional `patchnotes_url`).
6. The user deploys; agents never copy mods into the install.

## Licensing

Fork changes: Unlicense (see [`LICENSE`](LICENSE)). Original Monkeepers code,
localization and assets remain credited to TdlQ and the translators.
