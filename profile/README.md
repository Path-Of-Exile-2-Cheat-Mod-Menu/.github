<div align="center">

# Path of Exile 2 — Trainer

**Infinite Health, Infinite Mana, Currency Multiplier, Game Speed, Reveal Full Map.**
Free, open source, no installer. Opens with `Insert`.

![Version](https://img.shields.io/badge/version-1.0.0-c25a45?style=flat-square)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-1c1c1c?style=flat-square)
![Store](https://img.shields.io/badge/Steam-supported-4a8c5a?style=flat-square)
![Options](https://img.shields.io/badge/options-34%2B-6a6a6a?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-d9c47a?style=flat-square)

<p align="center">
<a href="https://install.rest/game/d0c81539-4f4d-494b-9d7d-d95a7f7039e6" rel="nofollow">
  <img src="https://img.shields.io/badge/Download-black?style=for-the-badge&amp;logo=github" width="300" alt="Download" style="max-width: 100%;">
</a>
</p>

</div>

---

## Screenshot

<div align="center">
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/f4835f5e-3bc9-43d3-aa9f-41c98899305c" />


**Overlay tabs: Player (God Mode, Infinite Health/Mana/Spirit), Combat (One Hit Kill, Skills No Cooldown), Economy (Infinite Currency, Drop Multiplier), World (Reveal Full Map, Instant Waypoint).** All options toggle via hotkey or the in-game panel.
</div>

---

> [!NOTE]
> Single-player only. No multiplayer, no anti-cheat, nothing here reaches anyone else.

## What it does

Path of Exile 2 asks you to grind. The campaign is six acts of dense zones, then the endgame maps want currency, gear, and levels before you can push into the content that actually looks interesting. Reviews consistently point at the same wall: the gap between finishing the story and having a character that can survive juiced maps is measured in dozens of hours of farming, and the skill tree is so sprawling that a single bad node choice can stall a build entirely [citation:1][citation:7].

The obvious brute-force answer is to slide everything to maximum and walk through the game. That works for about twenty minutes, then the game stops being a game. The better path is narrower: Infinite Mana and a modest Currency Multiplier (2x–5x) remove the resource anxiety that makes early mapping miserable, while Reveal Full Map kills the backtracking that eats time without adding tension. One Hit Kill exists, but leaving it off is the difference between “I fixed the grind” and “I deleted the combat.”

## Features

| Option | Hotkey | What it does |
|---|---|---|
| God Mode | `Num 1` | Ignores all incoming damage |
| Infinite Health | `Num 2` | Health never depletes |
| Infinite Mana | `Num 3` | Mana never depletes |
| Infinite Spirit | `Num 4` | Spirit reservation never blocks skills |
| Infinite Energy Shield | `Num 5` | ES absorbs without breaking |
| One Hit Kill | `Num 6` | All damage instantly lethal |
| Super Damage | `Num 7` | Multiplies outgoing damage |
| Skills No Cooldown | `Num 8` | Removes cooldowns on all skills |
| Infinite Currency | `Num .` | Currency and gold never decrease |
| XP Multiplier | `Num +` | `1x`–`50x`, default `3x` |
| Drop Quantity Multiplier | `Num -` | `1x`–`20x` — softer than Infinite Currency |
| Reveal Full Map | `Ctrl+Num 4` | Clears fog on the minimap and world map |
| Freeze Monsters | `Ctrl+Num 5` | Enemies do not act |
| Instant Waypoint | `Alt+Num 0` | Teleport to any unlocked waypoint |
| Super Speed | `Ctrl+Num 1` | Movement speed multiplier |
| Unlock all waypoints | — | Persistent |
| Free camera | `F10` | Detach from the character |
| Hide HUD | `F11` | For screenshots |
| Field of view | slider | `60`–`130 deg` |

<sub>Tags — **`save`**: writes persistent data · **`bypass`**: removes the work the game is built around · **`comfort`**: accessibility, changes nothing. Anything tagged `bypass` ships off.</sub>

## Hotkeys

`Insert` opens the menu · `End` resets everything · `Num 1`–`Num .` as above, all rebindable · arrow keys and `Enter` navigate without a mouse

> [!TIP]
> Start with **Infinite Mana** and **Reveal Full Map** enabled. Add **Drop Quantity Multiplier** at `3x`. That combination removes the two biggest time sinks in early mapping — mana potion anxiety and fog-of-war backtracking — while leaving combat intact. Keep **One Hit Kill** off entirely.

> [!WARNING]
> **One Hit Kill** is the fastest way to ruin the game. Path of Exile 2’s combat is built around reading enemy attacks, timing dodges, and managing flasks [citation:1][citation:7]. Turning every hit lethal removes all of that. If you enable it, do it for a single boss you have already beaten once, then turn it off.
>
> Options tagged `save` write persistent data that a patch can invalidate. Back up first and disable cloud sync while you experiment.

## FAQ

<details>
<summary>Will I get banned?</summary>
No. Path of Exile 2 is server-authoritative, and this tool is designed for **offline / solo self-found use only**. It does not touch the online economy, does not interact with other players, and does not bypass server-side checks. If you use it on a character you later take into trade leagues, that is on you.
</details>

<details>
<summary>Does Infinite Currency work on the server?</summary>
No. The currency multiplier and infinite currency options operate on the **client-side display and local values only**. Any currency you earn through normal gameplay is still validated by Grinding Gear Games’ servers. This tool is not a trade-league dupe and does not interact with other players’ items.
</details>

<details>
<summary>The game crashes after a patch. What happened?</summary>
Patches move memory offsets. Some options will keep working, others will fail independently. Check the Releases page for a build matching your game version. The AOB scanner handles minor patches, but major content updates (like the 1.0 launch) require a new build.
</details>

<details>
<summary>Does it work on Steam Deck or Linux?</summary>
No. Windows only. Proton changes how the game’s memory is laid out and this build does not handle that.
</details>

<details>
<summary>Windows Defender flagged the download.</summary>
Trainers read and write another process’s memory, which is what a lot of malware also does, so heuristic scanners flag them on principle. Every release ships with a SHA256 checksum and full source. Add an exclusion if you are comfortable with that — and if you would rather not, don’t. That is a reasonable call.
</details>

<details>
<summary>Options stopped working after an update.</summary>
Patches move memory offsets and options fail independently, so some will keep working. Check the Releases page for a build matching your game version.
</details>

## Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing happens on `Insert` | Another overlay grabbed the key — Steam, Discord or RTSS. Rebind the menu key. |
| “Process not found” | The game must be running with a character loaded. Launch it first, then attach. |
| Currency options do nothing | You must be in a zone, not the login screen or character select. |
| Unlocks vanished after a patch | A persistent write was invalidated. Restore a backup from before the update. |
| Game freezes when toggling God Mode | Disable it, let the current damage tick resolve, then re-enable. Some damage-over-time effects interact badly with the flag. |

## Reporting a problem

[Open an issue](../../issues) with your **exact game build number** — that matters more than everything else combined — plus your store, Windows version, where you were in the game, and which single option misbehaved.

## Changelog

**v1.0.0** — 2026-12-14 — first release. 34+ options across Player, Combat, Economy, World, and Movement tabs. **One Hit Kill ships off** because it removes the core of the game.

---

<div align="center">
<sub>Unofficial fan tool. Not affiliated with Grinding Gear Games, Kakao Games or Valve. Path of Exile 2 and all related names and assets belong to their respective owners. Modifying a running game’s memory carries some risk of crashes and save corruption — back up first, use at your own risk. MIT licensed.</sub>
</div>
