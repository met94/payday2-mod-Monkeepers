# Monkeepers

AI teammates carry and route loot bags like players — a community-maintained
fork of TdlQ's [Monkeepers](http://pd2mods.z77.fr/monkeepers.html), updated for
**PAYDAY 2 248.2** (64-bit, SuperBLT).

Version **87.4** is the current fork release: upstream r87 plus the 248.2 fixes
for person-and-bag ziplines, vehicle dropzones and the hard Keepers dependency.
87.4 was documentation only.

## Part of the AI suite

Tested as one stack and meant to run with it. One download for all four:
[**AI Suite**](https://github.com/met94/payday2-ai-suite/releases).

| Mod | Repo | Role |
| --- | --- | --- |
| **LIES** | [met94/Little-Intelligence-Enhancements-x64](https://github.com/met94/Little-Intelligence-Enhancements-x64) | enemy AI: detection, aim, cover, travel |
| **Iter** | [met94/payday2-mod-Iter](https://github.com/met94/payday2-mod-Iter) | navigation, coarse search, nav-link queue, level nav fixes |
| **Keepers** | [met94/payday2-mod-Keepers](https://github.com/met94/payday2-mod-Keepers) | bot orders, revives, jokers |
| **Monkeepers** (this mod) | [met94/payday2-mod-Monkeepers](https://github.com/met94/payday2-mod-Monkeepers) | bot bag logistics |
| **Useful Bots** 2.6.3 (by Hoppip, not part of this set) | [ModWorkshop #31221](https://modworkshop.net/mod/31221) | bot combat and utility; requires HopLib |
| The Fixes (optional) | [ModWorkshop #23732](https://modworkshop.net/mod/23732) | general game fixes |

## How it works

Monkeepers remembers where you take a bag from. Drop that bag at least seven
metres away and it creates a transport rule linking the source position to
where the bag landed; every bag in a six-metre radius of the source is handled
by that rule, and the rule expires when the source area stays empty for 90
seconds.

Most of the time you do not need to manage routes: play normally and the mod
creates and expires them for you. In stealth, wake bots first with
[Keepers](https://github.com/met94/payday2-mod-Keepers) so they can take the
job.

## Features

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
- [Keepers](https://github.com/met94/payday2-mod-Keepers) — **required**.
  Monkeepers is not a standalone mod: the route engine calls Keepers'
  special-objective API directly. SuperBLT reports the missing dependency and
  offers the Keepers download.

## Installation

1. Close PAYDAY 2.
2. Remove or rename an older `Monkeepers` folder in `...\PAYDAY 2\mods\`.
3. Download `Monkeepers_v87.4.zip` from
   [Releases](https://github.com/met94/payday2-mod-Monkeepers/releases/latest)
   and extract it so the result is exactly
   `...\PAYDAY 2\mods\Monkeepers\mod.txt`.
4. Launch the game and open **Mod Options → Monkeepers**.

If you download the GitHub source ZIP instead, rename the extracted
`payday2-mod-Monkeepers-master` folder to `Monkeepers`.

> Do not install two folders with the same `mod.txt` name. SuperBLT treats the
> name as the dependency key and one copy will win unpredictably.

Settings are saved to `...\PAYDAY 2\mods\saves\monkeepers.txt`; only per-level
behaviours that differ from the default are stored.

## Updates

`mod.txt` points SuperBLT's updater at
`releases/latest/download/meta.json` in this repository. Upstream's own update
endpoint is not referenced — it only knows the upstream package. Versions are
`<upstream revision>.<fork release>` and tags mirror them (`v87.4`).

## Compatibility

- **Keepers is required** and must be installed; Monkeepers uses its
  special-objective API and order integration.
- **LIES** owns the bot idle completion path that Monkeepers used to override.
  Since 87.3 Monkeepers no longer hooks it at all; the expired-action guard
  comes from the suite's LIES build. Without any LIES the callback falls back to
  vanilla behaviour.
- **Iter** owns navigation and **Useful Bots** owns bot combat; Monkeepers hooks
  neither.
- **The Fixes** is optional.

If the suite misbehaves, check `...\PAYDAY 2\mods\logs\` — the expected line is
`Setting up mod 'Monkeepers'` and there should be no `FATAL ERROR`.

Function-level details: [`MAINTAINING.md`](MAINTAINING.md).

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
