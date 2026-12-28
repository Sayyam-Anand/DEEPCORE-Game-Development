# World Structure

## Scope

This document describes the current Roblox world implementation. The standalone PC version may use a different world and multiplayer structure; that design remains TBD.

## Surface world

DEEPCORE uses a shared surface world. It contains:

- Personal headquarters plots
- Forest areas for surface resource gathering
- Mine entrances
- Shared service facilities

Each player has a fixed personal plot and one main industrial headquarters building.

## Personal mines

Every player has a private underground mine. Players do not share mine progression or underground resources.

The mines use the same general geological layout and mechanics, while each player's deposits, collected resources and progression remain independent.

The initial plan contains 30 levels, organised into six geological tiers with five levels per tier. The mine may expand beyond 30 levels in future updates.

## Visiting headquarters

Players may visit other players' surface headquarters.

Visits are observational only. Visitors cannot:

- Enter another player's underground mine
- Steal or collect the owner's resources
- Modify facilities or machinery
- Interfere with the owner's progression
- Transfer resources or trade with the owner

## Headquarters placement and structure

Each player has one main headquarters building at a predetermined fixed position on their plot.

Personal facilities are placed inside this building rather than in separate buildings. Planned facilities include:

- Storage Warehouse
- Smelting Facility
- Power Station
- Processing Factory
- Vehicle Garage

The headquarters expands vertically. Each base upgrade adds one floor, and facilities or machinery on new floors are unlocked individually with Coins.

The Vehicle Garage occupies a separate designated area within the headquarters and is unlocked with Coins.

## Shared service facilities

The surface world also contains shared service facilities:

| Facility | Access |
|---|---|
| Crafting Workshop | Free |
| Research Laboratory | Robux-only |
| Mining Equipment Factory | Robux or Mythril |

These are shared services, not separate personal headquarters buildings.

## Still to specify

- Surface world dimensions and layout
- Personal plot dimensions
- Forest resource distribution
- Exact placement of mine entrances and shared services
- Headquarters floor layouts
- Visual style and environmental references
