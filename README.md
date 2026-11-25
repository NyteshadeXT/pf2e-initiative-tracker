# PF2e Initiative Tracker for Obsidian

A Pathfinder 2e Remaster fork of [Initiative Tracker](https://github.com/obsidian-ttrpg-community/initiative-tracker) by Jeremy Valentine and contributors. This project retains the upstream MIT license.

## Install

1. Extract the supplied ZIP. Copy the included `pf2e-initiative-tracker` folder into your vault's `.obsidian/plugins/` directory. The folder contains `manifest.json`, `main.js`, and `styles.css`.
2. In Obsidian, disable the original Initiative Tracker. Both plugins use the same encounter block syntax.
3. Enable **PF2e Initiative Tracker** and **Fantasy Statblocks** under **Settings → Community plugins**. The Fantasy Statblocks integration uses its version 4 API.
4. Run **PF2e Initiative Tracker: Open PF2e Initiative Tracker** from the command palette.

The fork has its own plugin ID and settings. Create your PCs and parties in the new plugin settings. Existing encounter notes can be reused as written. Keep the original plugin folder if you want to retain its saved encounters and settings for a rollback.

## Add monsters and run combat

Add a creature by its registered Fantasy Statblocks bestiary name. The tracker recognizes **Pathfinder 2e Creature Layout**, **Basic Pathfinder 2e Layout**, and other entries with Pathfinder layouts or a level and no CR. It reads base HP, AC, level, and the initiative modifier. It uses an explicit `modifier` first and otherwise reads `perception` as a number, text such as `+9 (darkvision)`, or a named Perception trait with a `desc` field. Fantasy Statblocks needs to have indexed your creature. A formatted note without a bestiary entry can be entered manually.

Example Fantasy Statblocks block:

~~~yaml
```statblock
layout: Pathfinder 2e Creature Layout
name: Canopy Stalker
level: 3
ac: 19
hp: 48
modifier: 9
```
~~~

Example encounter note:

~~~yaml
```encounter
name: Canopy Ambush
creatures:
  - 2: Canopy Stalker
```
~~~

The tracker rolls d20 plus the selected modifier. Perception is the normal default. Enter a different modifier for Stealth or another skill, or type an exact initiative total in the tracker. Hostile creatures go before PCs on ties. Drag combatants to set the order for PC ties, Delay, or the initiative shift after a knockout. Set conditions and their values manually. Recovery checks, frightened reductions, and persistent damage are resolved at the table.

The Encounter Builder uses PF2e creature-level XP and party-size budgets. Add PC levels to see threat ratings. An optional `hazard: simple` field in Fantasy Statblocks uses the simple hazard XP table. Complex hazards use regular creature XP.

See [Player Core on Archives of Nethys](https://2e.aonprd.com/Rules.aspx?ID=2421) for initiative and encounter timing, and [upstream plugin documentation](https://plugins.javalent.com/it) for shared encounter workflows.

## Build from source

In the included `source` folder, run `npm ci` and `npm run build`. Copy the generated `main.js` and `styles.css` and the source `manifest.json` into the plugin folder.
