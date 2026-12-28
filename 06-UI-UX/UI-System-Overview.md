# UI System Overview

## Purpose

This document lists the main interface systems planned for DEEPCORE. It defines the information each interface should provide. Screen layouts, visual design and interaction flows are still to be designed.

DEEPCORE may be developed as a standalone PC game or as a Roblox adaptation. The core information should remain consistent where possible, while controls, layouts and input behaviour can differ by platform.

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

Banked resources are protected from death. Carried ordinary materials are subject to the 5% loss rule in the current Roblox design.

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
- Quality-upgrade probabilities, where applicable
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

Coins are used for headquarters expansion and facility unlocks in the current economy design.

### 6. Research Laboratory

Displays available research buffs, their effects, prices, durations and slot use.

Two separate luck effects have been identified:

- **Discovery Luck:** Improves the probability of naturally finding Medium and Good quality ore.
- **Quality Upgrade Luck:** Improves the probability of upgrading extracted ore quality.

Research buffs apply to the player, not to one specific pickaxe. They therefore apply when the player uses any eligible mining tool.

Research Laboratory access is Robux-only in the Roblox version, and research buffs are purchased with Robux. Research slots are permanent unlocks. The player starts with one slot. Each additional permanent slot costs 50 Mythril. Buff activations are temporary and have a fixed duration per purchase. Buying the same active buff again adds its standard duration to the remaining time; players cannot choose a custom duration.

If a player buys a different buff without an available slot, it replaces an active buff and the replaced buff's remaining time is lost. A player cannot activate duplicate copies of the same buff in separate slots.

Buff prices and durations will depend on gameplay advantage: stronger or more useful buffs should cost more and last for less time. Exact buff prices in Robux, durations and effects are TBD. The standalone PC version's research access and payment model are TBD.

### 7. Deposit Detection

Detection equipment provides information about deposits within its detection radius.

Information limits:
- Basic/free detector: Very broad quantity estimate and resource rarity only.
- Better premium detectors: Narrower quantity estimate and resource rarity only.
- Element identity, exact quantity, quality and hazard information are not revealed by ordinary detectors.
- Geological Assessment reveals the element identity, exact quantity, quality, location and hazard information.

The free Coin-based detector has:
- Small fixed detection radius
- Five-minute duration per activation
- Three purchases per day
- Daily reset at 00:00 UTC
- No carryover of unused daily purchases
- All three activations can be purchased consecutively
- Only one activation can run at a time
- Timer continues if the player disconnects
- Mining can continue while the detector is active
- Directional markers and a mini-radar
- All deposits within range appear simultaneously
- Radar updates as the player moves
- Cannot detect through solid geological barriers

Premium detector progression:
- Basic premium detector: Can detect through thin barriers.
- Advanced premium detector: Can detect through thicker barriers.
- Geological Assessment: Reveals all deposits regardless of barriers.

Exact radii, barrier thickness limits and prices are TBD.

### 8. Geological Assessment

Displays the underground geological map for players who have purchased this Robux-exclusive feature in the Roblox version.

Planned information:
- Mine levels and layout
- Deposit locations and element identities
- Exact deposit quantities
- Deposit quality
- Hazard locations

The interface must make clear that this is a premium information feature. Players without it can still discover and mine resources through normal gameplay.

The standalone PC version's equivalent, if any, will be decided separately.

### 9. Checkpoint and Transport

Shows the player's latest checkpoint and available transport options.

Checkpoint locations are planned every five mine levels. Transport may be restricted in dangerous situations.

## Interface design principles

- Show important information without hiding it behind unnecessary menus.
- Make resource quality and tool compatibility easy to identify.
- Clearly distinguish carried resources from banked resources.
- Show the cost, duration and effect before a player confirms a purchase or buff activation.
- Do not imply that a premium feature is required for basic progression.
- Keep warnings for hazards readable and consistent with in-world warning cues.
- Design PC and Roblox input layouts separately where their controls require it.

## Still to design

- [ ] Main HUD layout
- [ ] Inventory screen and sorting
- [ ] Ore Collection Index layout
- [ ] Equipment comparison screen
- [ ] Headquarters management screen
- [ ] Research Laboratory screen
- [ ] Detector radar and marker interface
- [ ] Geological Assessment map interface
- [ ] Checkpoint and transport interface
- [ ] PC and Roblox input layouts
- [ ] Accessibility and readability checks
