# Standardization
Between the 2 players on the same team all RNG is exactly the same. This page is about standardizations between teams.

## Piglin Barters
- Barter chances for Obsidian are increased by ~35%
- At least 6 Obsidian is guaranteed every 72 barters (8 Gold Blocks)
- Exactly 3 Ender Pearl trades are guaranteed every 72 barters (8 Gold Blocks)
- All teams in the match have the same trades in the same order

## Item drops
All item drop rates from mobs and blocks are standardized.

## Item Usage
- All status effects from food are standardized
  - Also, Suspicious Stew can never give Poison
- Endermite spawn rates from Ender Pearl throws are standardized per dimension
- Eye of Ender throw break rates are standardized
  - Also, the 2nd eye throw will never break
- Projectile RNG is standardized per projectile

## Mob Behavior
- Villager trade offers are standardized
- Drowned never spawn with a Trident
- Elder Guardians never afflict the player with Mining Fatigue
- Monsters and Bats do not spawn in Desert Temples
- Monsters do not spawn in Bastion Remnants except built-in entities
- Zombified Piglins avoid pathfinding into Bastion Remnants
- Magma Cube splitting amount is standardized
- Ghasts do not spawn within 5 chunks of the player
- Mob spawns are standardized by position

## Mob Spawners
- Magma Cube spawning positions and sizes are standardized 
- Blaze spawning timings are standardized
- Blaze spawning positions in Spawners are standardized
::: details Details about Spawner standardization logic
The mod tries to attempt up to 4 spots in the Spawner. These 4 spots are the same for both runners no matter which Spawner. If any fire, block, entity or yourself is blocking the spot, you will NOT get that blaze. The time for these 4 spots to be chosen is the same, and thus this is why the blaze x,y,z are exactly the same as well. The 4 spots the mod tries to spawn are vanilla style, so it will have a large chance closer to the center of Spawner.
:::
- Zombie Spawners are replaced with either a Skeleton Spawner or a Spider Spawner

## Player & Portal Behaviors
- Player spawn coordinates are standardized
- Initial Nether entry location is standardized by spawn coordinates. The Y level behaviour is standardized to 64.
::: details
Every portal is treated like you are building on Y64 in the overworld, however this does not guarantee Y64 in the Nether. If the Nether is buried from Y64-Y31, then your portal will be Y30. Regardless, the portal is standardized for X,Y,Z.
:::
- First blind portal* will always spawn on the surface if built at Nether Y level 48 or above, so you rarely get caved.
- The amount of already filled in End Portal Frames per End Portal is the same between all Strongholds.

*First portal from Nether for travel to Stronghold.

## Stronghold
All the Strongholds in the seed generate with the same rooms and the same layout (the vanilla Stronghold closest to (0,0) is used as the reference.
Caves, Dungeons and Mineshafts are standardized in a 9 chunks radius around the starter Staircase. Oceans are not standardized.

## Vanilla bug fixes
- The End Portal cannot be corrupted
- The Dragon will never be desynced
- No lag when doing oneshot
- The End Fountain always generates



