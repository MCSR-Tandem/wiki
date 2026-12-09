# Seedfilter
MCSR Tandem filters seeds so they are good enough to play. This page describes the current seedfilter. \
The Overworld, Nether and RNG seeds are all different for a better performance of the seed filter and to prevent seed cracking. The End seed is the same as the Overworld seed.

## Seed type distribution
| Village | Shipwreck | Desert Temple | Ruined Portal | Buried Treasure |
|---|---|---|---|---|
| 20% | 20% | 20% | 20% | 20% |

Customs can pick the seed type and the Bastion type.

## Overworld types
### Village
- Blacksmiths within 5 chunks of spawn
- At least 4 Iron (or 1 Iron + 3 Diamonds) in chests
  - The Iron Golem always drops exactly 4 Iron
- No abandoned villages
- No other Village within 8 chunks of spawn, and usually no Desert Temple or Ruined Portal
- River within 96 blocks of spawn
- Taiga Blacksmiths always have at least 10 Obsidian
- A tree nearby, or a Desert Village with a crafting table house
- 3 lava pools within 80 blocks of the Village, at least 3 of them not buried[^1]

| Plains | Desert | Savanna | Snowy | Taiga |
|---|---|---|---|---|
| 40% | 30%[^2] | 15% | 10% | 5% |

### Shipwreck
- Spawns within 4 chunks
- All 3 chests are there and not buried
- At least 8 Iron (or 5 Iron + 3 Diamonds)
- At least 4 food points in the chests
  - Each Suspicious Stew or Carrot is 1 point, and every 3 Wheat, 3 Rotten Flesh or 5 Potatoes is 1 point
- Suspicious Stew cannot give Poison
- Spawn is on an island, with only Ocean or Forest biomes for 128 blocks around
- Forest or Birch Forest near spawn, and at least 2 trees within 64 blocks
- No other Shipwreck or Buried Treasure within 8 chunks of spawn
- 3 Magma Ravines in deep ocean within 9 chunks, not all in the same direction from the Shipwreck

### Desert Temple
- Spawns within 4 chunks
- At least 7 Iron (or 4 Iron + 3 Diamonds)
- At least 16 Rotten Flesh in the chests
- No other Temple within 8 chunks of spawn, and usually no Village or Ruined Portal
- No Pillager Outpost within 4 chunks of the Temple
- The top of the Temple is open to the sky and visible from spawn
- Acacia or Dark Oak trees within 96 blocks, and at least one tree within 96 blocks
- River within 96 blocks
- 3 lava pools within 64 blocks of the Temple, at least 3 of them not buried[^1]

### Ruined Portal
- Land surface portal within 2 chunks of spawn, in a Forest, Birch Forest or Plains
- The chest is there and not buried
- At least 18 Iron Nuggets, or 45 for lava pool portals
- At least 1 Enchanted Golden Apple or a guaranteed golden tool in the chest
- Flint and Steel, a Fire Charge, or Flint you can craft into Flint and Steel
  - A Fire Aspect sword is guaranteed when a Fire Charge is the only light and there is no food in the chest
- Food in the chest (a Golden Carrot or Golden Apple), or at least 2 of the same animal (Pigs, Cows, Chickens or Sheep) within 48 blocks of the portal that aren't hidden behind trees
- A tree within 80 blocks
- Usually no Village or Desert Temple within 8 chunks of spawn
- 10% of Ruined Portal seeds come with a Looting sword

| Obsidian | Lava pool | Hybrid |
|---|---|---|
| 75% | 20% | 5% |

>| # Details about Ruined Portal types
>| Obsidian: the portal can be finished with its own Obsidian, or with Obsidian from the chest. \
>| Lava pool: the portal can't be finished with Obsidian (Crying Obsidian in the frame or not enough Obsidian), so you build it from the lava that comes with the portal. \
>| Hybrid: the portal can be finished with Obsidian, and it also comes with usable lava.

### Buried Treasure
- Spawns within 5 chunks
- At least 7 Iron (or 4 Iron + 3 Diamonds)
- No other structure within 8 chunks of spawn
- Spawn is on an island, with only Ocean or Forest biomes for 128 blocks around
- Forest or Birch Forest near spawn, and at least 2 trees within 64 blocks
- 3 Magma Ravines in deep ocean within 9 chunks, not all in the same direction from the Buried Treasure

## Nether requirements
### Bastion Remnant
- The closest Bastion Remnant is within 13 chunks of 0,0, and every other one is at least 18 chunks further
- No other Bastion Remnant within 20 chunks of it
- No part of the Bastion Remnant is in a Basalt Deltas biome
- At least 3 Iron and 5 Obsidian in its chests
  - Treasure: these only count from the rampart chests
- Stables: either 2 good gaps, or 1 good gap and 1 triple rampart
- Fortresses and Nether Ruined Portals never cover the gold blocks, Iron chests or Obsidian chests
- You can walk from the Nether entry onto the Bastion Remnant without breaking blocks or taking a big detour

| Bridge | Housing | Stables | Treasure |
|---|---|---|---|
| 25% | 25% | 25% | 25% |

### Fortress
- Within 15 chunks of the Bastion Remnant, with a Blaze Spawner
- At least 20% of the bridges are open to the sky
- Open path from the Bastion Remnant to the Fortress, using at most 3 Ender Pearls
- Open path for the wing from the Nether entry to the Fortress

>| # Details about the path checks
>| Every path is checked with a pathfinder that never breaks blocks. A path gets rejected if it takes a detour of over 100 blocks or over 75% of the straight distance, or if it is over 400 blocks long (460 for the wing's walk to the Fortress). Only the path from the Bastion Remnant to the Fortress can use Ender Pearls, and it can cross lava since you usually still have Fire Resistance from the Bastion.

## The End
The End is not filtered, but it is always beatable since the mod makes sure the fountain is never over the void.

## Stronghold
The Stronghold is not filtered. Every Stronghold in the seed is a copy of the same one, see [Standardization](/gameplay/standardization).

## RNG
The RNG seed is separate from the Overworld and Nether seeds, see [Standardization](/gameplay/standardization).

[^1]: These lava pools are made by the mod. They look like vanilla ones, and extra vanilla pools can still be there.

[^2]: 2% are Desert Villages without trees, they are guaranteed to have a crafting table house.
