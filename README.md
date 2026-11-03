# Monkeepers

AI teammates carry and route loot bags like players - a community-maintained
fork of TdlQ's [Monkeepers](http://pd2mods.z77.fr/monkeepers.html), updated for
**PAYDAY 2 248.2** (64-bit, SuperBLT).

Version **87.4** is the current fork release: upstream r87 plus the 248.2 fixes
for person-and-bag ziplines and vehicle dropzones, and a hard Keepers
dependency. 87.4 is documentation only.

## Part of the AI suite

This mod is tested as one stack with the rest of our 248.2 AI suite, and is
intended to be run together with it:

| Mod | Repo | Role |
| --- | --- | --- |
| **LIES** | [met94/Little-Intelligence-Enhancements-x64](https://github.com/met94/Little-Intelligence-Enhancements-x64) | enemy AI: detection, aim, cover, travel |
| **Iter** | [met94/payday2-mod-Iter](https://github.com/met94/payday2-mod-Iter) | navigation, coarse search, nav-link queue, level nav fixes |
| **Keepers** | [met94/payday2-mod-Keepers](https://github.com/met94/payday2-mod-Keepers) | bot orders, revives, jokers |
| **Monkeepers** (this mod) | [met94/payday2-mod-Monkeepers](https://github.com/met94/payday2-mod-Monkeepers) | bot bag logistics |
| **Useful Bots** 2.6.3 (by Hoppip, not part of this set) | [ModWorkshop #31221](https://modworkshop.net/mod/31221) | bot combat and utility; requires HopLib |
| The Fixes (optional) | - | general game fixes |

## Status

- Upstream: TdlQ, last revision r87.
- This repository: fork maintenance by met94.
- Base: upstream r87; fork releases 87.1 to 87.4.
- Verification: static compatibility checks against the 248.2 game Lua. The only
  live evidence is a log line, and it proves a Monkeepers build loaded, not which
  one: the 87.2 tree was what ran on 2026-11-01, logging
  `Setting up mod 'Monkeepers'` in `mods\logs\2026_11_01_log.txt`, no
  `FATAL ERROR`. The 87.3 change is the same tree with the team-idle override
  removed; the behavioural checks below are still open:
  - bots pick up bags from shelves and register carry objectives,
  - bots clear their shooting/advancing state after a Keepers-forced action
    expiry,
  - bag transport, ziplines and vehicle dropzones behave as in 87.2.
- Auto-updates come from this repository's GitHub releases, not from
  `pd2mods.z77.fr`. The upstream feed only knows about upstream packages.

## How it works

From the original mod page:

> This mod makes NPC teammates carry bags like players show them. Basically, it
> remembers the position where you take a bag. Then, if you drop that bag at
> least 7 meters from there (the important position is not yours but where your
> bag lands), it creates a transport rule that associates source position with
> where and how to throw bags.
>
> A transport rule is applied to all bags in a radius of 6 meters around the
> source position. If the source area is empty for 90 seconds, the rule is
> destroyed.

Most of the time you do not need to manage routes: play normally and the mod
creates and expires them for you. In stealth, wake bots first with Keepers so
they can take the job.

## Main features

- Automatic bag transport from pickup points to drop zones, including vehicles.
- Per-level bag behaviour: **None**, **Same bag contents**, **Same bag weight**
  (default) or **All**.
- Bots catch bags thrown at them, with a toggle to disable it.
- Bots use bag-capable ziplines, including the person-and-bag `"both"` type, and
  pick bags up from shelves.
- Vehicle delivery follows 248.2 rules: a vehicle that is not accepting loot is
  ignored, and each vehicle's allowed bag list / unique-loot and bag-value rules
  are respected.
- Host keybind deletes all routes and cancels outstanding carry objectives.
- Keepers integration: put-back-in-place orders and the full loot workflow.

See [MENU_OPTIONS.md](MENU_OPTIONS.md) for the options and per-level modes.

## Requirements

- PAYDAY 2 248.2, 64-bit.
- [SuperBLT](https://superblt.znix.xyz/).
- [Keepers](https://github.com/met94/payday2-mod-Keepers) — **required**. The
  route engine calls Keepers' special-objective API directly, so Monkeepers no
  longer works as a standalone mod. SuperBLT reports the missing dependency and
  offers the Keepers download. Keepers 239.2 (this release) is recommended; 239.1
  still works.

## Installation

1. Close PAYDAY 2.
2. Remove or rename an older `Monkeepers` folder in `...\PAYDAY 2\mods\`.
3. Download `Monkeepers_v87.4.zip` from
   [Releases](https://github.com/met94/payday2-mod-Monkeepers/releases/latest)
   and extract it so the result is exactly:
   `...\PAYDAY 2\mods\Monkeepers\mod.txt`
4. Launch the game and open **Mod Options -> Monkeepers**.

If you download the GitHub source ZIP instead, rename the extracted
`payday2-mod-Monkeepers-master` folder to `Monkeepers`.

> Do not install two folders with the same `mod.txt` name. SuperBLT treats the
> name as the dependency key and one copy will win unpredictably.

## Auto-updates and versioning

`mod.txt` points SuperBLT's updater at
`releases/latest/download/meta.json` in this repository.

Versions use `<upstream revision>.<fork release>`:

- `87.1` is the first fork release on top of upstream r87;
- `87.2` added the AI-suite load order and the required Keepers dependency;
- `87.3` retired the team-idle override that the suite's LIES build now owns;
- `87.4`, ... are later fork releases on the same upstream base;
- after merging a new upstream revision the base changes (`88.1`).

Upstream integer revisions are never reused, so a future TdlQ release cannot
collide with a fork build. Release tags mirror the version (`v87.4`).

## Changes in 87.4

Documentation only. `README.md` now states the AI suite this fork is tested
with - LIES, Iter, Keepers, Monkeepers and Useful Bots 2.6.3 (Hoppip,
ModWorkshop #31221, requires HopLib), with The Fixes optional - and links each
maintained repository. The shipped docs no longer publish a load-order table or
priority numbers, and the LIES version references use the fork's relabeled
scheme (`8.57.x`). No Lua, menu, option or packaging change.

## Changes in 87.3

- `lua/teamailogicidle.lua` is retired, together with its
  `lib/units/player_team/logics/teamailogicidle` hook. The `action_expired` guard
  comes from the suite's LIES build (this fork, 8.57.2+; 8.57.27 today): it sits at
  `lua/teamailogics/teamailogicidle.lua:434` and keeps the `shoot` / `walk`
  branches right after it (`:438-443`). Stock upstream LIES does not carry that
  guard, so a Monkeepers-only install on stock LIES keeps stock behaviour:
  vanilla `lib/units/player_team/logics/teamailogicidle.lua:808-811` completes an
  expired `act`, and only an interrupted one (`:812-813`,
  `not action:expired()`) fails it.
- Why it had to go: the wrapper delegated normal completions to LIES but ran its
  own 248.2 body once `internal_data.action_expired` was true. That body copies
  only the `turn` and `act` branches. The flag is set once at
  `lib/units/enemies/cop/logics/coplogicidle.lua:1018` and is only dropped when
  the idle logic is re-entered (`TeamAILogicIdle.enter` builds a fresh
  `internal_data`, 248.2 `teamailogicidle.lua:15,40`), so for the rest of that
  idle session `shoot` / `walk` completions also no longer cleared
  `internal_data.shooting` / `advancing`. Removing the wrapper hands that
  clearing back to LIES.
- Residual, and it is the same in both paths: the guard at LIES `:434` only
  suppresses `objective_failed_clbk` for a later interrupted `act` in the same
  idle session. That action is then neither completed nor failed - the reduced
  body and the fork guard both drop the objective without a callback. Neither
  path changes the expiry case, which completes.
- `lua/interactionext.lua` keeps the shelf-carry fix, which is the real player
  value of 87.2: the file-scope `if not Keepers then return end` check is gone.
  That the removed check always fired is a hypothesis, not a proven fact: the
  require order points the other way (`lib/setups/setup.lua:43` requires
  MenuManager, where Keepers sets `_G.Keepers` in `lua\menumanager.lua:27`,
  before `lib/setups/gamesetup.lua:160` requires InteractionExt). The change is
  harmless either way - the hook is a wrapper, not a replacement.
- Load priority (99) and the hard Keepers dependency are unchanged.

## Changes in 87.2

- Load priority is **99**, so Monkeepers always loads after LIES (100) and
  before Iter (40), Useful Bots (0) and The Fixes (-10). Keepers is expected at
  priority **10**; Keepers 239.1 has no `priority` key and therefore loads at 0.
- Keepers is a hard dependency. The route engine calls
  `Keepers:get_special_objective`, `Keepers:on_completed_SO`,
  `Keepers:on_failed_SO` and the interactable queries directly, so a standalone
  Monkeepers install is unsupported. SuperBLT reports the missing dependency and
  offers the Keepers download.
- `TeamAILogicIdle.action_complete_clbk` was wrapped conditionally instead of
  replaced: normal completions were delegated to LIES, and the guarded 248.2
  body ran only when `internal_data.action_expired` was set. **Superseded by
  87.3**, which removes the wrapper entirely (see above). Two corrections to
  what this entry originally claimed: `objective.action_duration = 0` is set by
  Keepers' `lua\teamailogicidle.lua:15`, not by the 248.2 game file, and the LIES
  release shipped in the suite is 8.57.2+ (8.57.27 today) - the guard has been in
  the suite's LIES fork since 8.57.2, it was never an unreleased "target".
- The file-scope `Keepers` check in `lua/interactionext.lua` is removed. That the
  check always returned is a hypothesis: `_G.Keepers` is set in Keepers'
  `lua\menumanager.lua:27`, and the require order (`lib/setups/setup.lua:43`
  before `lib/setups/gamesetup.lua:160`) suggests it was set before this file
  loaded. The removal is behaviour-neutral when the check passed, and fixes an
  uninstalled `BaseInteractionExt:set_active` when it did not. Shelf-carry
  routing is active either way.
- Bag logistics, routing, ziplines and vehicle dropzones are unchanged.

## Changes in 87.1

- Ziplines whose usage type is `"both"` (person and bag) are now treated as
  bag-capable. Previously bots ignored them for bag transport.
- Vehicle dropzones that are not accepting loot are skipped instead of being
  handed bags they will refuse.
- Vehicle dropzone filters mirror the 248.2 `_loot_filter_func`: explicit
  per-carry filters win, `allow_only_filtered` refuses unlisted carries, and
  otherwise unique loot or carries with a bag value are accepted.
- Auto-updates moved from the upstream feed to this repository's GitHub
  releases.

## Compatibility

Monkeepers hooks 11 game files: mission elements, player and route manager,
bag/carry data, cop logic, team AI movement, interactions, ziplines and
vehicles.

- **Keepers is required** (`dependencies` in `mod.txt`). The route engine calls
  `Keepers:get_special_objective`, `Keepers:on_completed_SO`,
  `Keepers:on_failed_SO` and the interactable queries directly; there is no
  standalone mode. If Keepers is missing, SuperBLT reports the missing dependency
  and offers the download.
- **LIES owns `TeamAILogicIdle.action_complete_clbk`.** Monkeepers no longer
  hooks that function at all: since 87.3 the override is gone and the guard for
  an expired action comes from LIES. Monkeepers is supported with the suite's
  LIES build (the fork that added the guard in 8.57.2, 8.57.27 today); without
  any LIES the callback falls back to vanilla, where an expired `act` completes
  the objective and only an interrupted one fails.
- **Monkeepers owns bag logistics.** Keepers supplies the objective objects;
  Monkeepers decides where bags go, whether a bot can use a zipline for a bag,
  and which vehicle dropzones accept a given bag.
- **Useful Bots owns bot combat** and **Iter owns navigation**; Monkeepers does
  not hook either.

Settings are saved to `...\PAYDAY 2\mods\saves\monkeepers.txt`; only per-level
behaviours that differ from the default are stored.

After changing your load order, check `...\PAYDAY 2\mods\logs\`; the expected
line is `Setting up mod 'Monkeepers'` and there should be no `FATAL ERROR`.

## Development

Repository layout:

```text
lua/            route engine, bag/carry hooks, zipline and vehicle adapters
menu/options.txt  SuperBLT options menu definition
loc/            translations
changelog.txt   release notes / player notes
README.md       this file
MENU_OPTIONS.md player-facing option guide
```

Lua syntax gate (LuaJIT is not shipped in this repository):

```powershell
luajit -bl lua\*.lua
```

When changing code that mirrors a game function body, also check free variables
against the matching 248.2 game file.

Release checklist: bump `version` in `mod.txt`, prepend a `Revision N:` block to
`changelog.txt` (newest first, ending with `Player notes:`), build a zip whose
single root folder is `Monkeepers`, and publish it with a `meta.json` asset from
a release tagged `v<version>`. The asset is an array containing `ident`
(`Monkeepers`), `version` (must equal `mod.txt`), `download_url` and optionally
`patchnotes_url`.

## Credits

- Original mod, design and code: **TdlQ**.
- Translations: NewPJzuza (Thai), LR_Daring/Arknights (Chinese), HYGRAWSKY
  (Portuguese), Kilowide (Spanish).
- Fork maintenance 87.1-87.4: **met94**.

## License

The original Monkeepers archive (r87) ships no license file, and the original
mod page states none. The fork changes in this repository are released under the
**Unlicense** (public-domain dedication); see [LICENSE](LICENSE).

The original mod name, code, localization files, icons and any retained
original content remain credited to their original authors. No ownership is
claimed over those parts. If you are an original author and want different
terms, open an issue.
