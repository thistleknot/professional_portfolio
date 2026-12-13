---
title: "Call to Power 2: Apolyton Edition & Master of Magic (ctp2-momjr)"
date: 2026-12-13
external_link: "https://github.com/thistleknot/ctp2-momjr"
summary: "Open-source C++ engine and SLIC scripting contributions to Call to Power 2: Apolyton Edition alongside the Master of Magic (MoM) total-conversion mod, featuring custom SLIC builtins, SDL/UIWalk automated frame-capture regression testing, and sprite/tileset asset pipelines."
tags:
  - game-dev
  - c-plus-plus
  - open-source
  - testing
  - python
  - modding
---

## Call to Power 2: Apolyton Edition & Master of Magic (`ctp2-momjr`)

Ongoing open-source C++ engine maintenance, SLIC scripting extensions, and total-conversion modding for *Call to Power 2: Apolyton Edition* ([`civctp2`](https://github.com/civctp2/civctp2)) and the *Master of Magic* scenario/mod ([`thistleknot/ctp2-momjr`](https://github.com/thistleknot/ctp2-momjr)).

### Engine & Modding Contributions

- **C++ Engine & SLIC Builtins:** Extended and verified engine executables (`SLIC` numeric input support, scenario-level `civilisation.txt` loading, `555/565` abyss tileset support, and atomic summon/spawn & city-0 guard mechanics).
- **Spellbook & Gameplay Systems:** Implemented the spellbook hub UI (`1–4` rarity navigation), unit enchantment stat readouts (attack/defense/move, sphere-rung rarity, veteran Heroism), and summon/spell review flows (`Aura of Majesty`, `Consecration`, `Nagas` water-tile spawning).
- **Automated `UIWalk` SDL Regression Harness:** Built and maintained an offscreen SDL frame-capture harness (`uiwalk`) with `--mouse-flood` recursion reproduction, debug/release executable switching, and deterministic scenario verification (`scen0000`).
- **Asset & Sprite Pipeline:** Rebuilt unit sprites (`GU104` hard-alpha, `mom` art pipelines), TGA picture paths, and custom `555/565` tilesets to eliminate stock-sprite and alpha-channel artifacts.
