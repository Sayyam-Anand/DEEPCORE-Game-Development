# Resource Distribution and Deposit Generation

## Purpose

This document defines how resources are selected when deposits generate, how deposit quantity is determined, and what information players can obtain through detection systems.

The rules below describe the current shared game-design direction. Platform-specific implementation may differ.

## 1. Mine tiers and levels

The initial mine contains 30 levels:

| Geological tier | Levels |
|---|---:|
| Tier 1 | 1–5 |
| Tier 2 | 6–10 |
| Tier 3 | 11–15 |
| Tier 4 | 16–20 |
| Tier 5 | 21–25 |
| Tier 6 | 26–30 |

The six geological tiers are based on the crustal-abundance groups in the Element Catalogue. Crustal abundance is used as a broad rarity guide, not as a literal depth model.

## 2. Normal resource distribution

Every element in a geological tier can appear throughout all five levels of that tier. There are no element-specific level restrictions in the current design.

Normal resource selection is weighted by crustal abundance:

- The ppm value of each element is used as its relative selection weight.
- Weights are calculated separately within each geological tier.
- Higher-abundance elements receive higher normal selection probabilities.
- The same weights apply across all five levels of that tier.

The normal selection probability for an element is calculated by dividing its ppm value by the sum of the ppm values of all eligible elements in that tier.

Example for Tier 1:

| Element | Crustal abundance | Relative selection probability |
|---|---:|---:|
| Aluminum | 82,300 ppm | Approximately 49.1% |
| Iron | 56,300 ppm | Approximately 33.6% |
| Magnesium | 23,300 ppm | Approximately 13.9% |
| Titanium | 5,650 ppm | Approximately 3.4% |

These percentages are normal-resource selection weights for Tier 1 only. They are not the probability of a deposit spawning at all.

## 3. Unusual resource generation

Unusual-resource checks happen when a new deposit is generated, not on every mining action.

Each deposit receives an independent probability roll. Unusual deposits replace normal deposits; they do not create additional deposits.

### 3.1 Tier 1–4 elements appearing in Tier 5–6 levels

- Eligible mine levels: 21–30.
- Probability: 0.86% per newly generated deposit.
- Eligible elements: Titanium, Vanadium, Zirconium, Scandium, Gallium, Niobium, Beryllium, Uranium, Praseodymium and Dysprosium.
- All 10 elements can appear throughout Levels 21–30.
- There are no element-specific depth restrictions.
- Selection among the 10 elements uses fixed weighted probabilities.
- Weighting factors: real-world market value, industrial importance and crustal abundance.
- The same selection weights apply throughout Levels 21–30.
- Repeated appearances are allowed.
- These unusual deposits are assigned Good quality.

The exact numerical weights for the 10 elements have not been calculated.

### 3.2 Tier 5–6 elements appearing in Tier 1–4 levels

- Eligible mine levels: 1–20.
- Probability: 0.01% per newly generated deposit.
- Eligible elements: all Tier 5 and Tier 6 elements except Mercury.
- All 14 eligible elements can appear throughout Levels 1–20.
- There are no element-specific depth restrictions.
- Selection among the 14 elements uses fixed weighted probabilities.
- Weighting factors: real-world market value, industrial importance and crustal abundance.
- The same selection weights apply throughout Levels 1–20.
- Repeated appearances are allowed.
- These unusual deposits are assigned Poor quality.

Mercury is specifically excluded from this unusual upper-level resource pool.

The exact numerical weights for the 14 elements have not been calculated.

### 3.3 Probability check order

Each newly generated deposit follows this sequence:

1. Identify the mine level and its geological tier.
2. Run the unusual-resource probability check for that level range.
3. If the unusual check succeeds, select an eligible unusual element using its fixed weighted table.
4. If the unusual check fails, select a normal element using the crustal-abundance weights for that geological tier.
5. Generate the deposit's quantity and quality information under the relevant rules.

An unusual deposit replaces the normal resource result for that deposit. It does not increase the total number of deposits.

## 4. Deposit quantity

Deposits are finite. Each element will have a fixed minimum and maximum deposit quantity.

When a deposit generates, its exact quantity is randomly selected within that element's range. The quantity can be different each time a deposit regenerates.

The minimum and maximum quantity limits will be influenced by four factors:

1. Crustal abundance (ppm)
2. Element rarity
3. Real-world usefulness, including industrial applications
4. Usefulness within DEEPCORE, including crafting recipes, machines, tools, vehicles and other production requirements

General direction:

- Higher-abundance elements will generally have larger quantity limits.
- Rarer elements will generally have smaller quantity limits.
- Elements with greater real-world or in-game usefulness will generally have lower quantity limits relative to less useful elements.
- The final ranges must still allow players to obtain materials needed for progression.

The exact quantity range for every element is TBD. Mine depth does not independently increase deposit quantity in the current design.

## 5. Deposit regeneration

1. A deposit has a finite quantity.
2. Mining reduces its remaining quantity.
3. When exhausted, the deposit enters a cooldown.
4. After the cooldown, a new deposit generates at that location.
5. The new deposit can contain a different resource.
6. The new deposit receives a newly generated quantity within that element's fixed range.
7. The full resource-generation sequence, including the unusual-resource probability check, runs again.

The new deposit is not required to match the previous deposit's resource or quantity.

## 6. Quantity information shown to players

The exact deposit quantity is set when the deposit generates. The information shown to players depends on their detection access.

The normal quantity estimate is deliberately very broad. For example, a deposit that actually contains 100 units might display an estimated range of 25–200 units. The estimate does not change the actual quantity.

Information levels:

| Information source | Quantity information | Other information |
|---|---|---|
| Basic/free detector | Very broad estimate | Resource rarity |
| Better premium detector | Less broad estimate | Resource rarity |
| Geological Assessment | Exact quantity | Element identity, deposit quality, exact location and hazards |

Ordinary detectors do not reveal element identity, deposit quality or hazard information.

## 7. Free Coin-based detector

Players do not have passive or unlimited free detection. They can buy a limited temporary detector using Coins.

Rules:

- Three purchases per day.
- Each activation lasts five minutes.
- Detection radius is small and fixed.
- The daily limit resets at 00:00 UTC.
- Unused daily purchases do not carry over.
- Players may purchase all three activations consecutively.
- Only one activation can run at a time.
- The timer continues if the player leaves or disconnects.
- Players can continue mining while the detector is active.
- The detector displays both directional markers and a mini-radar.
- All deposits within range appear simultaneously.
- The radar updates as the player moves: deposits entering range appear and deposits leaving range disappear.
- The detector shows only a very broad quantity estimate and resource rarity.
- It does not reveal element identity, quality, exact quantity or hazards.
- It cannot detect through solid geological barriers.

The detector's Coin price is TBD.

## 8. Premium detection progression

Premium detectors provide better detection information or capability, but ordinary detectors do not reveal element identity.

| Detection system | Barrier penetration | Quantity information | Other information |
|---|---|---|---|
| Free Coin-based detector | Cannot detect through solid geological barriers | Very broad estimate | Rarity |
| Basic premium detector | Can detect through thin barriers | Less broad estimate | Rarity |
| Advanced premium detector | Can detect through thicker barriers | Less broad estimate | Rarity |
| Geological Assessment | Reveals deposits regardless of barriers | Exact quantity | Element identity, quality, exact location and hazards |

The exact detection radii, barrier thickness limits, premium detector prices and whether the premium devices use fixed or temporary activations remain TBD.

## 9. Quality and research interaction

Resource quality has three grades: Poor, Medium and Good. Natural quality can occur in every geological tier.

Each extracted unit receives its own quality check. Tool quality-upgrade probabilities are fixed per eligible tool, but their exact values and eligible tools are TBD.

The allowed tool-driven upgrades depend on the mine tier:

| Mine tier | Allowed upgrades |
|---|---|
| Tiers 1–4 | Poor can upgrade to Medium or Good. Medium cannot upgrade to Good. |
| Tiers 5–6 | Poor can upgrade to Medium or Good. Medium can upgrade to Good. |
| All tiers | Good cannot be upgraded further. |

Research provides two separate player-level effects:

- **Discovery Luck:** Improves the probability of naturally finding Medium and Good quality ore.
- **Quality Upgrade Luck:** Improves the probability of upgrading extracted ore quality.

These effects apply to the player and are not tied to one specific pickaxe. Their numerical effects and stacking formula are TBD.

Unusual deposits have their own guaranteed quality assignment, as described in Section 3. The exact interaction between the deposit's guaranteed overall quality and per-unit tool quality checks still needs a final implementation specification.

## 10. Research slots and temporary buffs

In the Roblox version, Research Laboratory access is Robux-only and research buffs are purchased with Robux. The standalone PC version's equivalent access and payment model are TBD.

The player starts with one research slot.

- Each additional research slot costs 50 Mythril.
- An unlocked slot remains available permanently.
- Research buffs themselves are temporary.
- Each buff has a fixed duration and price per purchase.
- A player cannot choose a custom purchase duration.
- More powerful or useful buffs should cost more and have shorter durations.
- Less powerful or useful buffs should cost less and have longer durations.

Purchase and activation rules:

1. Buying the same buff again adds its standard duration to the remaining duration.
2. Repeated purchases increase time, not effect strength.
3. A different buff can occupy an unused research slot.
4. If no slot is available, buying a different buff replaces an active buff and the replaced buff's remaining time is lost.
5. The same buff cannot be activated in multiple slots to double its effect.

Exact buff prices in Robux, durations and effects are TBD.

## 11. Open values and implementation details

The following are not final:

- Exact unusual-resource selection weights
- Full normal selection tables for all six tiers
- Deposit quantity ranges for all elements
- Deposit regeneration cooldowns
- Tool-specific quality-upgrade probabilities
- Natural quality probabilities
- Guaranteed deposit quality interaction with per-unit quality checks
- Detection radii
- Barrier thickness limits
- Free detector Coin price
- Premium detector prices and activation rules
- Research buff prices, durations and numerical effects
- Exact calculation used to combine tool statistics and research luck
