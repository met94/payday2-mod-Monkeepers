# Monkeepers

AI teammates carry and route loot bags like players. This is a
community-maintained fork of TdlQ's
[Monkeepers](http://pd2mods.z77.fr/monkeepers.html) for **PAYDAY 2 249**
(64-bit, SuperBLT).

- **Current release:** `87.4`

## Part of the AI suite

Tested as one stack and meant to run with it. One download for all four:
[**AI Suite**](https://github.com/met94/payday2-ai-suite/releases).

| Mod | Repo | Role |
| --- | --- | --- |
| **LIES** | [met94/Little-Intelligence-Enhancements-x64](https://github.com/met94/Little-Intelligence-Enhancements-x64) | enemy AI |
| **Iter** | [met94/payday2-mod-Iter](https://github.com/met94/payday2-mod-Iter) | navigation and pathing |
| **Keepers** | [met94/payday2-mod-Keepers](https://github.com/met94/payday2-mod-Keepers) | bot orders and revives |
| **Monkeepers** (this mod) | [met94/payday2-mod-Monkeepers](https://github.com/met94/payday2-mod-Monkeepers) | bot bag handling |
| **Useful Bots** 2.6.4 + HopLib 2.1.2 (by Hoppip, not part of this set) | [ModWorkshop #31221](https://modworkshop.net/mod/31221) | bot combat and utility |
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
- Bots use bag-capable ziplines, including the combined player-and-bag one, and
  pick bags up from shelves.
- Vehicles only accept bags they should: not-accepting vehicles are ignored, and
  each vehicle's allowed bags and unique-loot rules still apply.
- Host keybind deletes all routes and cancels outstanding carry objectives.
- Works with Keepers' orders, including putting a bag back where it came from.

See [MENU_OPTIONS.md](MENU_OPTIONS.md) for the options and per-level modes.

## Requirements

- PAYDAY 2 249, 64-bit.
- [SuperBLT](https://superblt.znix.xyz/).
- [Keepers](https://github.com/met94/payday2-mod-Keepers) — **required**.
  Monkeepers is not a standalone mod: the route engine uses Keepers' order
  system directly. SuperBLT reports the missing dependency and offers the
  Keepers download.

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

- **Keepers is required** and must be installed. Monkeepers uses Keepers'
  order system for its bag work.
- **LIES** handles enemy AI; Monkeepers does not touch it. Without LIES the bag
  work still runs normally.
- **Iter** handles navigation and **Useful Bots** handles bot combat;
  Monkeepers does not interfere with either.
- **The Fixes** is optional.

If something breaks, the game log in `...\PAYDAY 2\mods\logs\` lists the mods
that loaded; attach the latest one to an issue.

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
