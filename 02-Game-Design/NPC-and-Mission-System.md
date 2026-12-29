# NPC and Mission System — Standalone PC

## Scope

This document records the NPC and mission decisions for the standalone PC version of DEEPCORE. These systems are not part of the current Roblox adaptation.

## Confirmed platform scope

| Feature | Standalone PC | Roblox |
|---|---|---|
| Game mode | Single-player | Existing shared surface world with private mines |
| Dedicated NPC system | Yes | No |
| Dedicated mission system | Yes | No |

The PC version is single-player. NPCs provide services and give the player missions. NPCs have fixed roles and individual identities, including names, personalities, dialogue and backgrounds. The exact character depth and roster remain to be specified.

Roblox will not have a dedicated NPC or mission system under the current design.

## NPC roles

NPCs will serve two main purposes:

1. **Functional NPCs:** Provide services connected to the mining operation.
2. **Mission NPCs:** Give the player objectives, contracts or assignments.

An NPC may have a service role, a mission-giving role or both. The final roster and exact responsibilities are TBD.

## Omniscient Trader

The standalone PC version will include an omniscient trader who trades in everything. The trader is a recurring NPC with multiple fixed spawn locations across the world.

### Services

- The trader offers the same services at every spawn location.
- The trader handles general buying and selling across the game's eligible resources, equipment and items.
- The trader's inventory contains core items that remain available.
- Rare items and advanced equipment unlock through player progression.
- The trader repairs recovered ancient equipment after the player discovers the ancient tunnel. This repair service is locked before that discovery.
- The trader's exact inventory, item categories, prices and repair requirements are TBD.

### Spawn and location system

- The trader has multiple fixed spawn points across the world.
- Which location he uses depends on the player's progression and discoveries.
- Other NPCs may give hints about his current whereabouts.
- Players can discover the trader's fixed locations through exploration.
- Once a location is known and eligible, the map can show the trader's current location only when it is at the nearest eligible spawn point to the player. The map must not direct the player to a faraway spawn point.
- The trader offers the same services at every spawn point; location does not determine service availability.

The exact spawn timing, location-selection logic, definition of "nearest eligible location" and hint frequency remain TBD.

## Ancient equipment repairs

Recoverable equipment found in the ancient tunnel is damaged and cannot be used immediately. Every recovered piece of ancient equipment requires repair by the omniscient trader.

The trader's ancient-equipment repair service unlocks only after the player discovers the tunnel. The player must bring recovered equipment to the trader. Repair costs, required materials, repair time and the resulting equipment statistics remain TBD.

## Mission types

The PC version will include both simple tasks and longer, multi-stage assignments.

### Simple missions

Short tasks that can provide regular objectives. Examples include:

- Collect a specified quantity of a resource.
- Mine a certain number of deposits.
- Deliver materials to an NPC.
- Complete a straightforward mining or production task.

Whether each simple mission is repeatable, and its reward rules, are TBD.

### Progressive missions

Longer assignments made up of multiple steps. They may involve:

- Exploring new areas or mine levels.
- Reaching deeper geological tiers.
- Obtaining or upgrading equipment.
- Collecting and delivering specific materials.
- Completing a sequence of mining or industrial objectives.

The main storyline combines mystery, exploration and survival. Its current story direction is documented in [Main Storyline](Main-Storyline.md).

## Decisions still open

- Final NPC roster and service responsibilities.
- Trader's full inventory, item categories and prices.
- Trader's spawn timing, location-selection rules and hint frequency.
- Exact repair requirements, costs and time for recovered ancient equipment.
- Mission categories and objective templates.
- Which simple missions are repeatable.
- Mission rewards and balancing.
- How missions interact with miner ranks and the main progression path.
- Whether missions can be abandoned, failed or completed in any order.

Examples in this document are not a final NPC roster or mission catalogue.
