# DEEPCORE
### Mining, Industry, Exploration and Survival Simulator

DEEPCORE is a game concept I have been working on. Players start with basic mining equipment, explore an underground mine, collect geological resources, make better equipment, deal with underground hazards and expand an industrial headquarters.

I am developing DEEPCORE as a general game design project rather than designing it for only one platform. The main game systems should be documented separately from the changes needed to build the game on a particular platform.

There are two possible versions:

- **Standalone PC game:** A full simulator game intended for platforms such as Steam or the Epic Games Store.
- **Roblox version:** An adaptation of the same core design for Roblox, including its technical limits, multiplayer structure and platform economy.

The two versions can share the main gameplay systems. Their controls, interface, technical implementation, multiplayer features, NPC and mission scope, and monetisation do not have to be identical.

The standalone PC version is planned as a paid, single-player game with NPCs and missions. NPCs will provide services and issue missions. The mission system will include both simple tasks and longer, multi-stage assignments. Its main storyline follows an independent miner who discovers an ancient research facility connected to Mythril and a long-extinct civilisation. The Roblox adaptation will not have a dedicated NPC or mission system under the current design.

> **Current status:** Pre-production. I have developed the core concept and a growing set of design rules. There is no playable build on either platform.

---

## Project overview

| Detail | Current plan |
|---|---|
| Project type | Cross-platform game design project |
| Genre | Mining simulator, industrial tycoon, exploration and survival |
| Possible platforms | Standalone PC (Steam / Epic Games Store) and Roblox |
| Main activity | Explore, mine, process resources, craft equipment and expand an industrial base |
| Mine structure | 30 initial levels divided into 6 geological tiers |
| Resource catalogue | 51 elements and metals |
| Progression goal | Around 30–50 hours for a dedicated player to reach Miner GOD |
| Multiplayer | Standalone PC: single-player; Roblox: shared surface world with private mines |
| Current stage | Game design and pre-production |

These are design targets and current decisions. They have not yet been tested in a playable build.

## How the game works

A player starts with basic tools and a small headquarters. They enter an underground mine, search for deposits, collect resources and use those resources to improve their equipment and industrial facilities.

The main gameplay cycle is:

1. Enter the mine and explore its levels.
2. Search for deposits and decide which ones are worth mining.
3. Extract resources using equipment that meets the material requirements.
4. Manage backpack space and decide what to carry or bank.
5. Return to the headquarters to sell, smelt or process resources.
6. Use materials to make equipment, machines, vehicles and other items.
7. Expand the industrial operation and prepare for deeper levels.
8. Manage underground hazards and progress through the miner ranks.

The aim is to give players reasons to explore, make decisions about resource use and improve their mining operation over time.

## Main design areas

### Mining and resources

The initial mine has 30 levels divided into six geological tiers. The resource catalogue contains 51 elements and metals. Crustal abundance (ppm) is used as a broad guide for rarity and normal resource frequency. It is not treated as a literal depth map.

Normal resources are distributed across all five levels of their geological tier. Unusual deposits can also appear outside their usual tier under separate probability rules. Deposit quantity is finite, and a new deposit is generated after its cooldown.

### Equipment and ore quality

Mining tools have material compatibility requirements. A higher mining-power value does not allow a tool to mine a material it is incompatible with.

Extracted units can have Poor, Medium or Good quality. Tool statistics can improve the chance of obtaining a higher-quality unit. Research can also provide player-level luck effects that apply across the tools the player uses.

### Survival

The initial hazards include cave-ins and gas explosions. Players should receive warnings through environmental signs, sounds or detection systems where possible.

Death has a cost, but the player should have a reasonable chance to recognise danger and react before it happens.

### Industrial headquarters

The player develops an industrial headquarters containing storage, smelting, power generation, processing and vehicle facilities. The building expands as the player invests in its development.

### Economy and platform versions

The core design includes Coins and Mythril, with separate uses and rules. The way players buy content will depend on the platform.

The Roblox version is planned as free-to-play and can use Robux purchases. The standalone PC version is planned as a paid game with a more limited set of optional purchases: custom skins, Coin bundles, Mythril bundles, overpowered gear and high-tech information-advantage tools. No other features or content are planned to be paywalled or sold separately.

PC purchases will use real money, with prices decided independently of Roblox prices. Buying in-game currency does not mean players can withdraw it or exchange earned currency for cash.

## What I have planned so far

| Area | Current work |
|---|---|
| Core concept | Main gameplay loop and project direction defined |
| Mining | Deposit generation, resource distribution and quality rules being specified |
| Resources | 51-element catalogue prepared |
| Equipment | Main equipment categories and compatibility principle defined |
| Survival | Initial hazards and death rules defined |
| Economy | Core Coin and Mythril rules defined; platform-specific monetisation still needs work |
| Headquarters | Main building and facility structure defined |
| Progression | Miner ranks and Miner GOD rewards defined |
| Detection | Free detector limits, premium detection and Geological Assessment rules being specified |
| Production | Recipes, prices, exact balancing values and implementation plans still need work |

I will keep unfinished decisions marked as **TBD** until they are properly specified. Examples and provisional numbers should not be mistaken for final values.

## Why I created this repository

I want one place where the complete project can be followed. It should show how the game is planned, what decisions have been made, what still needs work and how the design changes over time.

I also want this project to serve as evidence of my work in game design and product planning. I am currently studying B.Tech in Computer Science, and I want to develop practical experience alongside college.

The repository will record the work I have personally completed. It will not claim that I have programmed, released or operated a game when that has not happened.

## My intended role

I am the original creator of DEEPCORE and the person responsible for its current game concept and design documentation.

Depending on the development arrangement, I would like to work as the **Original Creator / Game Design Lead**. My planned responsibilities include:

- Maintaining the main game concept and design documents.
- Explaining how the systems are supposed to work.
- Making decisions about gameplay, progression and the in-game economy.
- Reviewing playable versions and reporting what needs to change.
- Working with the development team on the game's visual and creative direction.

I am a college student, so any partnership would need to fit around my studies. A part-time and remote arrangement is preferable. The development team would handle the technical work agreed for the project, such as programming, 3D assets, UI implementation, testing, publishing and ongoing operations.

The exact responsibilities, ownership and payment terms would have to be agreed before development begins.

## Development opportunities

I am open to discussing DEEPCORE with teams that develop simulator, tycoon, mining, survival or progression-based games.

The project is not limited to a Roblox partnership. A Roblox studio could review the Roblox adaptation, while an independent game studio could review the standalone PC version. Each version would need a separate production and commercial plan.

There is no studio partnership or funding agreement in place at the moment. I am preparing the documentation so that a potential development partner can review the concept and decide whether it is a good fit.

## What still needs to be done

Some of the main tasks are:

- Finish resource distribution and deposit-generation rules.
- Complete the ore-to-tool compatibility list.
- Define crafting recipes and material requirements.
- Set resource sale prices and processing values.
- Balance deposit quantities and regeneration times.
- Define backpack capacities, repair costs and equipment durability values.
- Complete rank requirements and progression targets.
- Define vehicle statistics and costs.
- Prepare UI wireframes and a production roadmap.
- Separate shared game rules from Roblox and standalone PC implementation decisions.
- Prepare platform-specific pitches and partnership proposals.

These tasks will be tracked as the repository develops.

## Project and IP

DEEPCORE is my original game concept. The documentation in this repository records my current work on the project.

Public access to this repository does not grant permission to reproduce, sell, publish or commercially develop DEEPCORE. Anyone interested in using the concept or working on the project should contact me first so that the terms can be discussed in writing.

---

**DEEPCORE — Dig deeper. Build further.**
