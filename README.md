<div align="center">

# 🐉 Dragonwilds Build Blueprints: Ghost-Piece Copy Magic for Windows

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://gwlf81.github.io/dragonwilds-build-blueprints-mod/)

[![powershell-7](https://img.shields.io/badge/POWERSHELL--7-SCRIPT-2ea44f?style=plastic&labelColor=0d1117)]() [![system](https://img.shields.io/badge/SYSTEM-WINDOWS-34b759?style=plastic&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-RELEASED-2ea44f?style=plastic&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/INSTALLS-127K-1a7f37?style=plastic&labelColor=0d1117)]()

</div>

---

Dragonwilds Build Blueprints gives your grandest constructions a second life. Capture any structure you've raised and replay it anywhere in the world as the game's own ghost pieces, ready to be built just as the original was. Every design you save becomes a reusable plan in your personal library, simple to share with fellow builders by copying a single file. Whether you're expanding a settlement or recreating a favorite hall on distant soil, your creations travel with you.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**📸 Capture the moment:** Walk up to any player-built structure, press a key, and the mod lifts it into a blueprint — nameable, organized, yours. The nearest build within reach gets picked, highlighted, and whisked into your library.

- **🗺️ Ghosts of builds past:** Place a saved blueprint and the game's own ghost pieces appear exactly where you want them, ready to be built from the build menu just like any normal construction. No foreign geometry, no jank — it looks and feels like the game itself is helping you.

- **📚 A blueprint library at your fingertips:** The blueprints panel lists everything you've captured, complete with piece counts — builds already standing in your current world rise to the top, tagged with a map icon. Hover any row for the full story.

- **🏷️ Pin, replay, repeat:** Pin your favorite blueprint and the bottom buttons spring to life. Lay it down in place where it was captured, or enter placement mode to set it anywhere the terrain allows. Every blueprint keeps its own record of every spot it stands.

- **📍 Placements that remember:** Open the PLACEMENTS list to see everywhere a blueprint lives in your world — mark one on your compass with a waypoint, or clear one out with a remove that shows exactly what will vanish and asks you to confirm first. Forget one entirely and it's gone from the list.

- **🧾 Full material breakdown:** The DETAILS view sorts every piece by kind and tallies everything it takes to build — material by material — so you know the cost before you commit a single plank.

- **⌨️ Keys that fit your hands:** Every mod action lives in **Settings > Controls**, right below the game's own bindings. Remap anything with a letter, number, or function key — solo or with Ctrl, Alt, or Shift — and it takes effect instantly. Clashing keys get flagged; your choices persist in a plain-text file you can edit or delete to reset.

- **🛠️ Modder-friendly by design:** Blueprints are stored as plain-text `.wplan` files in `%LOCALAPPDATA%\RSDragonwilds\Saved\\`. Copy one to share a build, diff them to see what changed, or hand-edit them to your heart's content. Logs live right alongside for easy bug reporting.

- **🌐 Client-side, server-safe:** Nothing installs on the server — the mod runs entirely on your client and works on dedicated servers too, with capture, ghost placement, real placement, undo, and persistence all functional after a restart.

- **📦 A single, tidy loader:** The whole mod compiles into one loader for convenience — download, extract, run. No extra scaffolding, no dependency wrangling.

## Installation

**Before you raise a single wall,** make sure your world is ready to remember them. This mod lives and breathes through UE4SS, so the very first brick in your foundation is a working **UE4SS v3.0.1** install for Dragonwilds. If that's already humming along in your game folder, you're most of the way home.

**Dropping the plans onto the table:** unzip the mod's folder and tuck the whole thing inside your UE4SS `Mods` directory, right alongside the rest of your loadout. The folder name matters — keep it exactly as delivered, because UE4SS reads it like a nameplate. When you next launch the game, the mod's Lua should wake up on its own and quietly introduce itself in the UE4SS log.

**First launch ritual:** load into a world you've already built in, press **N**, and watch the blueprints panel unfold. If it appears, the spirits are pleased and you're ready to capture your first structure. If it doesn't, peek at the mod's log folder and the UE4SS log — those two scrolls almost always explain what went wrong.

**A word on harmony:** if another mod already claims the **N** key or tugs at the same building systems, don't panic — the panel's keys can be rebound from the game's own **Settings > Controls**, under the mod's own section. No restart needed; the change takes hold the moment you press the new key.

**Keeping it clean:** when a new Dragonwilds patch lands, give the mod a fresh look before you trust it with your grandest designs. Piece data can shift under the hood, and a quick check after each update saves you from a blueprint that no longer knows its own shape.

## Compatibility

Dragonwilds Build Blueprints lives happily alongside the vanilla game and UE4SS v3.0.1 — install it like any other Lua mod and it slots in without touching your save files or changing how the base building system behaves. Everything it captures and replays is expressed through the game's own ghost pieces, so structures you place look and behave exactly like hand-built ones.

A few field notes from the workshop:

- **Other mods:** if another mod claims the same keys, pop into **Settings > Controls**, scroll to ** (MOD)**, and rebind yours — changes apply instantly, no restart. Key clashes are refused politely, and if the game itself already owns a key, the box tells you what it does before letting you double up.
- **Game updates:** patches can shuffle piece data around. If the panel or ghost placement goes quiet after a patch, keep an eye out for a fresh release — that's usually all it takes.
- **Servers:** the mod is entirely client-side. Nothing needs to be installed server-side; on a dedicated server capture, ghost placement, real placement, and undo all work as expected. Just remember the server saves on its own schedule, so a placement made moments before a restart can slip away, and undo/IN PLACE only see pieces near you.
- **Multiple servers:** the mod can't tell one server from another, so PLACEMENTS lists what you've built everywhere. Removal is careful — it matches piece by piece, position by position, and asks before touching anything.
- **Still being explored:** several players building on one server at once, and co-op worlds hosted by a player. If you venture there, your logs are treasure — share them and help map the frontier.

Special thanks to **UE4SS** for making Lua modding in Dragonwilds possible, to the Dragonwilds modding community for shared knowledge and testing, and to everyone who captures a build and sends it out into the world.

## Credits

The blueprints panel exists because one builder looked at a finished keep and thought, "I want that again, over there." Credit for that spark goes to every Dragonwilds architect who kept rebuilding the same tower by hand, piece by patient piece — your layouts taught this mod what was worth capturing.

**Field testers** who captured, placed, renamed, and re-placed until the ghost pieces snapped true — and who filed `logs\` folders with the calm of people who know a fix is one patch away. You shaped the panel more than any changelog admits.

**The builders who shared `.wplan` files** — one plain-text blueprint passed hand to hand, a tower rebuilt across a dozen worlds. That is the whole spirit of the project: a build is only finished when someone else can raise it again.

**The UE4SS community**, whose Lua hooks made ghost-piece placement possible without touching the game's shipped files — quieter craftsmanship than it gets credit for.

**And kaedon78**, who kept the panel honest: every placement asks first, every removal shows what goes, and nothing is ever built behind your back. That restraint is a design philosophy, and it shows in every row.

Special nod to the **keyboard-tinkerers** in Settings > Controls who bounced key clashes between mods and still sent back exact repro notes. May your pinned blueprints always snap, your placements always land, and your `waypoints` always point home.

## License

This project is released under the MIT License, and it's about as open as it gets — you're welcome to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the Dragonwilds Build Blueprints Mod, provided the copyright notice and permission notice travel with it. In short: take it, learn from it, build on it, ship your own version.

Attribution is the one courtesy we ask: keep the original copyright notice in place, and if you tear into the Lua and reshape it into something new, a nod to the original work is good form among modders. The source ships as plain text `.wplan` files and readable scripts precisely so you can study how it captures and replays pieces — that knowledge is yours to absorb.

The software is provided "as is", without warranty of any kind, express or implied. If a game patch shuffles piece data and your carefully captured tower comes back sideways, that's the nature of the beast — no author liability for lost builds, corrupted placements, or dragon-related mishaps.

A community convention worth adopting: if you fork this into your own creature, rename it and note the lineage so players can tell your branch from the original. Keeps the wilds legible.