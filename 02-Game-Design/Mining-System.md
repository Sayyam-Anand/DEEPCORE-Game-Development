# Mining System

## Purpose

Mining is the main activity in DEEPCORE. It supplies the materials needed for crafting, processing, selling and progression.

## Mine structure

The initial mine contains 30 levels, organised into six geological tiers with five levels per tier:

| Geological tier | Mine levels |
|---|---:|
| Tier 1 | 1–5 |
| Tier 2 | 6–10 |
| Tier 3 | 11–15 |
| Tier 4 | 16–20 |
| Tier 5 | 21–25 |
| Tier 6 | 26–30 |

The mine may expand beyond 30 levels in future updates.

The Roblox adaptation uses private mines with independent deposits, resources and progression. The standalone PC version's world and multiplayer structure remain TBD.

Checkpoints are planned every five levels. They support transport back to the surface and respawning. Transport may be restricted in dangerous situations.

## Resource distribution

Normal resources appear throughout all five levels of their respective geological tier. Their relative selection weights are based on their crustal abundance (ppm), calculated within that tier. Higher-abundance elements therefore have a higher normal selection weight.

Unusual deposits can appear outside their usual geological tier. These use separate probability checks during deposit generation. Full rules and eligible element lists are documented in [Resource Distribution](./Resource-Distribution.md).

Crustal abundance is a broad rarity reference. It is not a literal depth model and does not directly represent the grade of a real ore deposit.

## Deposits and regeneration

Deposits are finite. Mining reduces their remaining quantity. Once exhausted, a deposit enters a cooldown period.

When the cooldown ends, a new deposit is generated at that location. The new deposit can have a different resource and a different quantity. The resource-generation process and unusual-resource probability check run again.

Deposit quantity is randomly selected within fixed minimum and maximum limits for that element. Those limits will be based on crustal abundance, rarity, real-world industrial usefulness and usefulness in DEEPCORE's crafting and production systems. The exact ranges are TBD.

Players can see a deliberately broad quantity estimate before mining. Better detection equipment can narrow the estimate. Geological Assessment reveals the exact quantity.

## Ore quality

The three quality grades are:

- Poor
- Medium
- Good

Natural quality is not restricted to a particular geological tier. Poor, Medium and Good resources can naturally occur in every tier.

Each extracted unit receives its own quality check. A deposit can therefore produce units of different quality.

A mining tool can have fixed quality-upgrade probabilities. The exact probabilities and which tools have them are TBD. The allowed upgrades depend on the mine's geological tier:

| Mine tier | Allowed tool-driven upgrades |
|---|---|
| Tiers 1–4 | Poor can upgrade to Medium or Good. Medium cannot upgrade to Good. |
| Tiers 5–6 | Poor can upgrade to Medium or Good. Medium can upgrade to Good. |
| All tiers | Good cannot be upgraded further. |

A tool's quality statistics are separate from player-level research luck. Research buffs apply to the player and are not tied to a particular pickaxe or tool.

Unusual deposits have special guaranteed quality rules:
- A Tier 1–4 element that unusually appears in a Tier 5–6 level is assigned Good quality.
- A Tier 5–6 element that unusually appears in a Tier 1–4 level is assigned Poor quality.

The exact interaction between a deposit's guaranteed overall quality and per-unit tool quality checks needs a final implementation specification before balancing.

Quality affects sale value and may also affect processing or crafting. The exact price and recipe effects are TBD.

## Tools and compatibility

The starting tool set is:

- Pickaxe
- Axe
- Shovel

Each tool has a defined use. The axe gathers surface wood, the shovel handles softer or loose materials, and the pickaxe mines harder deposits.

Every ore has explicit compatible pickaxe material requirements. Mining power does not override compatibility. For example, diamond may require an iron, titanium or Mythril pickaxe; a wooden or stone pickaxe cannot mine it.

The complete ore-to-tool compatibility matrix is still pending.

Tool properties include:

- Mining power
- Mining speed
- Durability
- Special abilities
- Material compatibility
- Quality-upgrade probabilities, where applicable

Coins cannot be used to buy or upgrade tools. Tools and equipment are obtained through crafting or eligible premium products in the Roblox economy. The standalone PC version's equipment acquisition and monetisation rules remain TBD.

## Backpack and banking

Backpack capacity is limited and depends on backpack level. Backpacks may be purchased or crafted.

Carried resources and banked resources are treated separately. Banked resources are protected from death.

## Hazards

The initial hazard set includes cave-ins or roof collapse and gas explosions. Additional hazards may be considered later.

Hazards should provide warning signs, such as:

- Cracks or changes in the environment
- Gas indicators
- Detector warnings
- Audio cues

The design target is for roughly 70% of dangerous encounters to provide a warning or readable sign before the event. This is a target for future testing, not a measured result.

## Death rules

For the current Roblox adaptation, on death:

1. The player respawns at the latest checkpoint.
2. The player loses 5% of carried ordinary Tier 1–6 materials.
3. Tools lose durability.
4. Coins are not lost.
5. Mythril is not lost.
6. Banked resources are protected.

The 5% loss applies to ordinary mined materials only. Death and resource-loss rules for the standalone PC version remain open for platform and difficulty design.

## Still to specify

- Exact resource and quality probability tables
- Deposit quantity ranges by element
- Regeneration cooldowns
- Guaranteed deposit quality interaction with per-unit tool checks
- Full tool compatibility matrix
- Tool statistics and quality-upgrade probabilities
- Backpack capacities
- Hazard probabilities, damage and warning behaviour
- Specialised protection requirements by level
