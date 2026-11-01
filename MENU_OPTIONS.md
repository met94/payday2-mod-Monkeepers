# Monkeepers - Menu Options Guide

**Where:** Mod Options (SuperBLT) -> **Monkeepers**.

Settings are saved to `...\PAYDAY 2\mods\saves\monkeepers.txt`. Only per-level
behaviours that differ from the default are stored.

## Per-level bag behaviour

The menu lists every heist. Each heist has a behaviour selector that applies
only to that level:

| Mode | Behaviour |
| --- | --- |
| **None** | Bots ignore loot bags on this heist. |
| **Same bag contents** | Routes only carry bags of the same type the player picked up (useful on maps with mixed loot, e.g. Lab Rats). This is the default on Framing Frame day 2 and The Nail. |
| **Same bag weight** | Routes only carry bags with the same throw distance; gold does not use routes made for money. This is the default on most heists. |
| **All** | Routes carry any bag type. |

Pick the mode with left/right. The selection is saved when you leave the menu.
The level list is sorted by mode and then name, so levels you changed stand out
from the default.

## Controls

### Delete all routes

Keybind, host only. Deletes every transport rule and cancels outstanding carry
objectives immediately. Useful when a route points somewhere wrong or the heist
changes phase.

### Prevent bots to catch thrown bags

Disables bots catching bags players throw at them. When off, thrown bags are
caught as before; when on, bots ignore thrown bags and only use established
routes.

## How routes appear

1. Pick up a bag. The mod remembers that position.
2. Drop or throw the bag at least 7 m away from it. A route is created between
   where you took the bag and where it landed.
3. Any bag within 6 m of the source point is routed to the destination.
4. The route disappears after 90 seconds without a bag near the source.
   Routes that end at a dropzone (vehicle or loot drop) do not expire this way;
   they stay until used or deleted.

You do not need to configure routes manually; Keepers' put-back-in-place order
feeds the same system.

## Keepers is required

Monkeepers ships a hard `dependencies` entry for **Keepers** (expected at
priority 10; 239.1 has no `priority` key and loads at 0). The route engine calls
Keepers' special-objective API directly, so there is no standalone mode: if
Keepers is missing, SuperBLT reports the missing dependency and offers the
download. Keepers 239.2 (this release) is recommended; 239.1 still works.

Shelf pickups, bag-capable ziplines and the secondary "Stop AI" control that
wakes bots in stealth all run through Keepers' objectives and orders. Bots can
now register carry objectives when a bag shelf activates.

## Compatibility

Load order in the AI suite (`priority`, higher loads first):

| Priority | Mod | Owns |
| --- | --- | --- |
| 100 | LIES | enemy AI, `TeamAILogicIdle.action_complete_clbk` |
| 99 | Monkeepers | bag logistics: routes, carry objectives, bag ziplines, vehicle dropzones |
| 40 | Iter | navigation and nav links |
| 10 | Keepers | bot orders, special objectives, shelf/put-back workflow |
| 0 | Useful Bots | bot combat |
| -10 | The Fixes | general bug fixes |

Keepers 10 is the target priority; Keepers 239.1 has no `priority` key and loads
at 0, which is also supported.

Since 87.3 Monkeepers does not hook `TeamAILogicIdle.action_complete_clbk` at all:
the suite's LIES build owns it and carries the expired-action guard itself (fork,
V8.58 and newer; V8.83 today). Stock upstream LIES has no such guard, so a
Monkeepers-only install on stock LIES keeps vanilla behaviour: an expired `act`
completes the objective, and only an interrupted one fails it. Nothing in this
menu changes because of that: bag completion, shelf pickup and zipline options
keep working through Keepers' objectives.
