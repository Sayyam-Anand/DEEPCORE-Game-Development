# Design Backlog

This file tracks the current state of DEEPCORE's design. It separates confirmed rules from values and systems that still need decisions.

## Project direction

- Cross-platform game design project
- Possible standalone PC version for Steam / Epic Games Store
- Possible Roblox adaptation
- Shared core design with separate platform-specific implementation and monetisation

## Confirmed design

- Mining, industry, exploration and survival simulator concept
- Initial plan of 30 mine levels across six geological tiers
- Normal resources distributed throughout all five levels of their respective tier
- Normal resource selection weighted by crustal abundance (ppm)
- Unusual resource checks run during deposit generation
- Unusual deposits replace normal deposits; they do not add extra deposits
- Deposit regeneration can generate a different resource and a different random quantity
- Deposit quantity is selected within element-specific minimum and maximum limits
- Deposit quantity estimates are deliberately broad for basic information
- Three ore quality grades: Poor, Medium and Good
- Natural quality can occur in every geological tier
- Tool-driven quality checks happen separately for each extracted unit
- Tool quality-upgrade rules differ between Tiers 1–4 and Tiers 5–6
- Research has separate Discovery Luck and Quality Upgrade Luck effects
- Research slots are permanent unlocks; research buffs are temporary
- Tool-to-ore compatibility is mandatory
- The current Roblox adaptation uses a shared surface world with private mines
- Standalone PC is single-player only
- Standalone PC includes NPCs with service roles and mission-giving roles
- Standalone PC missions include simple tasks and multi-stage progressive assignments
- Standalone PC main storyline combines mystery, exploration and survival
- PC storyline centres on one ancient underground research facility beyond the initial 30 levels; its ancient civilisation became extinct after a failed Mythril experiment caused an uncontrolled energy release
- The player discovers a partially collapsed ancient tunnel leading to the facility; entry requires Miner Expert rank
- Tunnel obstructions require upgraded mining tools for smaller blockages and specialised machinery for major collapses
- Recoverable ancient equipment is always damaged and must be repaired by the omniscient trader after tunnel discovery
- Story evidence is revealed gradually through documents, researcher recordings and security footage
- Selected computer terminals may use color-sequence number password puzzles; important unlocked terminals provide 1–2 documents and a video cutscene
- Omniscient Trader has multiple fixed, progression-dependent spawn locations and trades in everything
- Trader offers the same services at every spawn location
- Trader repair service for ancient equipment unlocks after tunnel discovery
- Trader inventory keeps core items available; rare items and advanced equipment unlock through progression
- Trader location depends on player progression and discoveries; NPCs may provide hints, and the map points only to the nearest eligible known spawn location
- Trader provides the same services at every fixed spawn location
- Roblox has no dedicated NPC or mission system under the current design
- The Roblox adaptation has no player-to-player trading or resource transfers
- The Roblox adaptation has no cooperative mining or shared underground progression
- Coins have exactly three uses: repairs, Mythril conversion and headquarters expansion
- One-way conversion: 1 Coin = 0.1 Mythril
- Mythril is non-transferable in the Roblox design
- The Roblox adaptation must allow full free progression
- Miner GOD includes a one-time reward set and an optional restart

## Resource distribution decisions

- [x] Six geological tiers mapped to five levels each
- [x] Normal element availability across all five levels of each tier
- [x] Normal element weights based on crustal abundance
- [x] Unusual-resource probabilities and eligible element groups
- [x] Weighted selection for unusual resources
- [x] Deposit generation and regeneration behaviour
- [x] Quantity estimates and detection information rules
- [ ] Finalise exact unusual-resource selection weights
- [ ] Calculate normal selection probabilities for all six tiers
- [ ] Define deposit quantity ranges for each element
- [ ] Define regeneration cooldowns
- [ ] Finalise quality probability tables and guaranteed-quality interaction
- [ ] Define tool-specific quality-upgrade probabilities

## Equipment and crafting

- [ ] Complete the ore-to-pickaxe compatibility matrix
- [ ] Define tool statistics and durability
- [ ] Write crafting recipes and material requirements
- [ ] Define backpack levels and capacities
- [ ] Define specialised protection requirements

## Survival

- [ ] Define hazard frequency and damage
- [ ] Define warning signs and detector behaviour
- [ ] Define when checkpoint transport is restricted
- [ ] Test whether the 5% carried-resource loss is fair
- [ ] Define standalone PC death and loss rules

## Economy and headquarters

- [ ] Set raw and processed sale prices
- [ ] Set repair costs
- [ ] Set Coin bundle sizes and prices for Roblox
- [ ] Set headquarters floor prices
- [ ] List facilities and their unlock costs
- [ ] Define machinery and processing values
- [ ] Define garage expansion and vehicle capacity rules
- [x] Decide standalone PC business model: paid base game
- [x] Limit optional PC purchases to skins, Coins, Mythril, overpowered gear and high-tech information tools
- [ ] Set standalone PC base-game price and optional purchase prices

## Research and detection

- [x] Separate Discovery Luck and Quality Upgrade Luck
- [x] Define permanent research slots and temporary buff activations
- [x] Define repeat-purchase duration stacking
- [x] Define replacement rules when no free slot is available
- [x] Define free detector daily limit, duration and reset
- [x] Define detector information limits and radar behaviour
- [ ] Set research buff prices, durations and numerical effects
- [ ] Define exact detection radii and barrier thickness limits
- [ ] Define premium detector catalogue and prices
- [ ] Specify Geological Assessment interface and map behaviour

## Progression

- [ ] Set rank thresholds
- [ ] Define discovery and mining quantity requirements
- [ ] Define Ore Collection Index completion rules
- [ ] Specify the GOD restart flow

## Storyline — standalone PC

- [x] Confirm mystery, exploration and survival as the main story themes
- [x] Establish the player as an independent miner who discovers the mystery
- [x] Define an ancient human civilisation and its sudden extinction
- [x] Connect the extinction to a failed geological experiment involving Mythril
- [x] Define Mythril's energy storage and energy interaction properties for the story
- [x] Establish one research facility beyond the initial 30 mine levels
- [x] Define ancient tunnel discovery, Miner Expert entry requirement and clearance approach
- [x] Define gradual story delivery through documents, researcher recordings and security footage
- [x] Define selected terminal password puzzles using colored number clues
- [ ] Define the civilisation's name, history and exact chronology
- [ ] Define the experiment, energy release mechanism and final catastrophe details
- [ ] Design the facility layout and story reveal sequence
- [ ] Define the ancient tunnel discovery trigger and specialised clearance machinery
- [ ] Define terminal count, puzzle variations and cutscene sequence
- [ ] Define the main storyline mission chain and ending

## NPCs and missions — standalone PC

- [x] Confirm single-player structure
- [x] Confirm NPCs provide services and issue missions
- [x] Confirm both simple and multi-stage progressive missions
- [x] Confirm NPCs have fixed roles and individual identities
- [x] Define omniscient trader's general service and spawn-location rules
- [x] Define trader's progression-dependent fixed spawn locations, NPC hints and nearest eligible map marker
- [x] Define same trader services at every spawn point and progression-based inventory unlocks
- [x] Define ancient equipment repair unlock after tunnel discovery
- [ ] Define trader inventory, spawn timing and exact location-selection rules
- [ ] Define trader's exact nearest-eligible-location map logic and hint frequency
- [ ] Define NPC roster and remaining service responsibilities
- [ ] Define mission categories, objectives, rewards and repeat rules
- [ ] Connect progressive missions to mine depth, equipment and player progression
- [ ] Decide whether any mission content is story-driven

## Production and platform versions

- [ ] Define first playable prototype scope
- [ ] Create UI/UX wireframes for PC and Roblox input layouts
- [ ] Define a development milestone plan
- [x] Define standalone PC multiplayer structure: single-player only
- [x] Define PC-specific NPC and mission scope
- [x] Define Roblox scope without a dedicated NPC or mission system
- [ ] Document Roblox-specific technical and monetisation requirements
- [ ] Prepare a PC studio pitch and partnership proposal
- [ ] Prepare a Roblox studio pitch and partnership proposal

## Working rule

A checkbox should be marked complete only after the relevant specification has been written and reviewed. Placeholder values and examples should remain labelled as provisional until a final decision is made.
