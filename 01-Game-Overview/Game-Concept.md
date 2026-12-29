# DEEPCORE — Game Concept

## Project status

DEEPCORE is in pre-production. This document describes the intended game and its main systems. There is no playable build yet.

## Project direction

DEEPCORE is being designed as a platform-independent mining, industry, exploration and survival simulator.

The core design should be usable as the basis for two possible versions:

1. **Standalone PC game:** A full simulator game intended for platforms such as Steam or the Epic Games Store.
2. **Roblox version:** An adaptation of the same game systems for Roblox.

The main gameplay rules can be shared, but the versions may need different controls, interfaces, technical systems, multiplayer features and monetisation. Those platform-specific decisions should not change the core design without a reason.

## Core idea

Players begin with basic mining equipment and a small industrial headquarters. They explore an underground mine, find geological deposits, extract resources, make better equipment, deal with underground hazards and expand their industrial operation.

The main progression loop connects exploration, mining, resource collection, processing, crafting, survival and base expansion.

## Player experience

A player should be able to:

1. Enter the mine and explore its geological levels.
2. Search for deposits and decide which ones are worth mining.
3. Extract materials using compatible equipment.
4. Manage backpack space and decide what to carry or bank.
5. Return to the headquarters, process or sell resources, and improve the operation.
6. Craft equipment and prepare for more difficult levels.
7. Reach new geological tiers, earn higher miner ranks and expand the headquarters.

The intended progression time for a dedicated player to reach Miner GOD is approximately 30–50 hours. This is a design target, not a tested result.

## World and multiplayer direction

The current Roblox adaptation uses a shared surface world with personal plots, forest areas, mine entrances and shared service facilities. Each player has a private mine with independent resources and progression.

Players may visit another player's surface headquarters, but visits are observational only. Visitors cannot enter another player's underground mine, take resources, operate machinery or change anything.

The standalone PC version is planned as a paid, single-player game. It will not include player-versus-player or player-to-player multiplayer. NPCs and missions will provide additional interaction and objectives. NPCs will have service roles and mission-giving roles. The PC mission system will include both simple tasks and longer, multi-stage assignments. Its main storyline will combine mystery, exploration and survival: the player, an independent miner, discovers an ancient tunnel leading beyond the initial 30 mine levels to one abandoned research facility built by a long-extinct human civilisation. The civilisation's research into Mythril ended in an uncontrolled energy release. The player uncovers what happened gradually through research documents, computer terminals, researcher recordings and security footage. The detailed story decisions are recorded in [Main Storyline](../02-Game-Design/Main-Storyline.md).

The Roblox adaptation retains its shared surface world and private-mine structure. It will not have a dedicated NPC or mission system under the current design, to keep that version's scope simpler for its intended audience.

## Main systems

| System | Purpose |
|---|---|
| Exploration and detection | Search for deposits and decide where to mine |
| Mining | Extract geological resources |
| Equipment | Set mining capability, speed, durability and protection |
| Ore quality | Give resources different quality grades and values |
| Survival | Make underground hazards matter without relying on random deaths |
| Resource collection | Track discovered materials, quantities and quality |
| Crafting and processing | Turn collected materials into useful equipment and products |
| Economy | Give currencies and purchases separate, defined uses |
| Headquarters | Expand the player's industrial operation |
| Progression | Connect mine depth, discoveries, activity and miner ranks |

## Design boundaries

- The core progression and mining systems should not depend on a single platform.
- Free progression must remain possible in the Roblox version.
- Premium purchases may offer advantages, convenience, information or exclusive equipment, but should not make the full free progression impossible.
- The Roblox adaptation has no player-to-player trading or resource transfer under the current design.
- The Roblox adaptation has no cooperative mining or shared underground progression.
- Standalone PC is single-player only; multiplayer is not planned.
- NPCs and missions are PC-specific features under the current design.
- Roblox will not have a dedicated NPC or mission system.

## Platform-specific decisions

The following should be documented separately for each version:

- Controls and camera
- Interface and input layout
- Performance and technical limits
- Multiplayer and save systems
- Storefront and monetisation
- Platform policies and payment systems
- Content updates and post-launch operations

A Roblox purchase using Robux should not automatically be assigned the same price or function in the standalone PC version. The PC base game is planned to be paid. Optional PC purchases are limited to custom skins, Coin bundles, Mythril bundles, overpowered gear and high-tech information-advantage tools. No other features or content are planned to be sold separately. PC prices will be set independently of Roblox prices.

## Open questions

Crafting recipes, machine specifications, exact balancing values, final NPC roster, mission rewards and progression links, detailed storyline chronology, facility layout, puzzle variations, platform-specific monetisation and the final production scope still need to be specified.
