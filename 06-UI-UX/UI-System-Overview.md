# UI System Overview

## Purpose

This document lists the main interface systems planned for DEEPCORE. It defines the information each interface should provide. Screen layouts, visual design and interaction flows are still to be designed.

## Planned interfaces

### 1. Player Status

Displays the player's current progression and condition.

Planned information:
- Miner rank
- Geological tier
- Current mine level
- Health
- Equipped tools and equipment
- Backpack capacity

### 2. Resource Inventory

Shows the resources currently carried by the player.

The inventory should distinguish:
- Raw and processed materials
- Resource quality: Poor, Medium or Good
- Coins
- Mythril
- Carried resources and banked resources

Banked resources are protected from death. Carried ordinary materials are subject to the 5% loss rule on death.

### 3. Ore Collection Index

Tracks resource discovery and mining history.

Planned information for each resource:
- Name
- Geological tier
- Discovery status
- Total quantity mined
- Whether Poor, Medium and Good quality have been discovered
- Best quality found

### 4. Equipment

Displays equipped and owned tools and equipment.

Planned information:
- Equipment name and material
- Mining power
- Mining speed
- Durability
- Special abilities
- Ore compatibility
- Repair status, where applicable

Compatibility must be visible. Mining power does not allow a tool to mine an ore for which it is not compatible.

### 5. Headquarters

Shows the player's industrial headquarters and its expansion state.

Planned information:
- Current floor count
- Available floor expansion
- Facility unlocks
- Machinery and facility status
- Garage expansion
- Vehicle ownership and capacity

Coins are used for headquarters expansion and facility unlocks.

### 6. Research

Displays Research Laboratory access, research selections and permanent buffs.

Planned information:
- Research stat
- Research tier
- Buff percentage
- Used research slots
- Additional slots unlocked with Mythril

Research Laboratory access is Robux-only. Each research selection permanently buffs one stat. One additional permanent research-buff slot costs 50 Mythril.

### 7. Geological Assessment

Displays the underground geological map for players who have purchased this Robux-exclusive feature.

Planned information:
- Mine levels and layout
- Deposit locations and identities
- Deposit quality and estimated quantity
- Hazard locations

The interface must make clear that this is a premium information feature. Players without it can still discover resources through normal gameplay.

### 8. Checkpoint and Transport

Shows the player's latest checkpoint and available transport options.

Checkpoint locations are planned every five mine levels. Transport may be restricted in dangerous situations.

## Interface design principles

- Show important information without hiding it behind unnecessary menus.
- Make resource quality and tool compatibility easy to identify.
- Clearly distinguish carried resources from banked resources.
- Show the cost and effect before a player confirms a purchase, repair or upgrade.
- Do not imply that a premium feature is required for basic progression.
- Keep warnings for hazards readable and consistent with the in-world warning cues.

## Still to design

- [ ] Main HUD layout
- [ ] Inventory screen and sorting
- [ ] Ore Collection Index layout
- [ ] Equipment comparison screen
- [ ] Headquarters management screen
- [ ] Research screen
- [ ] Geological Assessment map interface
- [ ] Checkpoint and transport interface
- [ ] Mobile, tablet and desktop layouts
- [ ] Interaction and confirmation flows
- [ ] Accessibility and readability checks

## Current status

This is a functional interface list, not a completed UI design. Wireframes, visual assets and usability testing have not been completed.
