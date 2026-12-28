# Mining System

## Purpose

Mining is the main activity in DEEPCORE. It supplies the materials needed for crafting, processing, selling and progression.

## Private mine structure

Each player has their own mine. The mine uses the same general geological layout and mechanics for every player, while deposits, collected resources and progression remain independent.

The initial plan contains 30 levels, organised into six geological tiers with five levels per tier. The mine may expand beyond 30 levels in future updates.

Checkpoints are planned every five levels. They support transport back to the surface and respawning. Transport may be restricted in dangerous situations.

## Deposits and resources

Multiple resources may occur across the mine. Some levels may contain rare or specialised deposits. The exact resource-to-level allocation is not final.

Deposits are finite and regenerate after a cooldown.

Each deposit has an overall quality. Individual extracted units may vary around that deposit quality.

The planned quality grades are:

- Poor
- Medium
- Good

A provisional example probability split is 60% Poor, 30% Medium and 10% Good. These values are not final and require balancing.

Quality affects sale value and may also affect processing or crafting.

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

Coins cannot be used to buy or upgrade tools. Tools and equipment are obtained through crafting or eligible premium products.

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

On death:

1. The player respawns at the latest checkpoint.
2. The player loses 5% of carried ordinary Tier 1–6 materials.
3. Tools lose durability.
4. Coins are not lost.
5. Mythril is not lost.
6. Banked resources are protected.

The 5% loss applies to ordinary mined materials only.

## Still to specify

- Resource placement by level
- Deposit quantities and regeneration cooldowns
- Final quality probabilities
- Full tool compatibility matrix
- Tool statistics and durability values
- Backpack capacities
- Hazard probabilities, damage and warning behaviour
- Specialised protection requirements by level
