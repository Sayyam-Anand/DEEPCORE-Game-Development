# NPC and Mission System — Standalone PC

## Scope

This document records the NPC and mission decisions for the standalone PC version of DEEPCORE. These systems are not part of the current Roblox adaptation.

## Confirmed platform scope

| Feature | Standalone PC | Roblox |
|---|---|---|
| Game mode | Single-player | Existing shared surface world with private mines |
| Dedicated NPC system | Yes | No |
| Dedicated mission system | Yes | No |

The PC version is single-player. NPCs provide services and give the player missions. Roblox will not have a dedicated NPC or mission system under the current design. This keeps the Roblox adaptation simpler for its intended audience.

## NPC roles

NPCs will serve two main purposes:

1. **Functional NPCs:** Provide useful services connected to the mining operation. Possible examples include shopkeepers, mechanics, researchers and mining supervisors. The final roster and exact responsibilities are TBD.
2. **Mission NPCs:** Give the player objectives, contracts or assignments.

An NPC may have a service role, a mission-giving role or both. NPCs will have names, individual personalities, dialogue and backgrounds. The exact distribution of roles is TBD.

## Omniscient Trader

The standalone PC version will include an omniscient trader who trades in everything. The trader is a recurring NPC with multiple fixed spawn locations across the world.

- The trader offers the same services at every spawn location.
- The trader's location is player-dependent and can change based on the player's progression and discoveries.
- Other NPCs may provide hints about the trader's current whereabouts.
- The player can discover the trader's fixed locations through exploration.
- Once the player has discovered the relevant locations, the map can show the trader's location, but only at the nearest eligible location to the player. It should not direct the player to a faraway spawn point.
- The trader's general inventory contains core items that remain available. Rare items and advanced equipment unlock through player progression.
- The trader's ancient-equipment repair service unlocks after the player discovers the ancient tunnel.

The trader's exact inventory, location-selection rules, spawn timing and eligible-location rules remain TBD.

## Ancient equipment repairs

Recoverable equipment found in the ancient tunnel is damaged and cannot be used immediately. It must be repaired by the omniscient trader. Repair requirements and costs depend on the equipment and remain TBD.

## Mission types

The PC version will include both types:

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

The exact mission chains, rewards and relationship to the main progression system are TBD.

## Decisions still open

- Final NPC roster and service responsibilities.
- Omniscient trader's full inventory, spawn timing and location-selection rules.
- Exact repair requirements and costs for recovered ancient equipment.
- Mission categories and objective templates.
- Which simple missions are repeatable.
- Mission rewards and balancing.
- Whether progressive missions are story-driven or remain gameplay-focused.
- How missions interact with miner ranks and the main progression path.
- Whether missions can be abandoned, failed or completed in any order.

Do not treat examples in this document as a final NPC roster or mission catalogue.
