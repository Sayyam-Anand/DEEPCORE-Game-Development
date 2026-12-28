# Element Resource Catalogue

## Purpose

This catalogue is the working data table for the 51 elements in DEEPCORE's original resource list. The CSV file is intended to become the source for balancing and implementation once the remaining fields are defined.

## Geological tiers

| Tier | Crustal abundance range |
|---|---:|
| 1 | Above 1,000 ppm |
| 2 | 100–1,000 ppm |
| 3 | 10–99 ppm |
| 4 | 1–9.9 ppm |
| 5 | 0.05–0.99 ppm |
| 6 | Below 0.05 ppm |

## Data rules

- The abundance values are approximate crustal abundance values in parts per million (ppm).
- Geological tier is assigned from the abundance ranges above.
- Crustal abundance is a broad rarity guide. It is not the same as ore-deposit grade and does not determine a literal mine depth.
- The three planned deposit quality grades are Poor, Medium and Good.
- Mining requirements, sale values, processing values and crafting uses are not defined yet. They remain `TBD` in the data file.
- Cerium is labelled as a rare-earth element in the original design list. The catalogue keeps the element name and does not add unconfirmed gameplay classifications.

## Files

- [Element Catalogue CSV](./Element-Catalogue.csv)

## Next data decisions

1. Decide which of the 51 elements appear in the initial 30-level release.
2. Assign each element to one or more mine levels.
3. Define compatible pickaxe materials for each mineable resource.
4. Decide whether each element has a raw and processed form.
5. Set sale values and crafting uses after the progression and economy model is defined.
