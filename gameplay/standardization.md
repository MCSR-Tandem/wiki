# Standardization
Between the 2 players on the same team all RNG is exactly the same. This page is about standardizations between teams.

## Piglin barters
- At least 6 Obsidian barters are guaranteed every 72 barters (8 Gold Blocks)
- Other Obsidian barters are only kept about half the time, so Obsidian still comes up more often than in vanilla
- Exactly 3 Ender Pearl barters (4-8 Pearls each) are guaranteed every 72 barters (8 Gold Blocks)
- All teams in the match get the same barters in the same order

## Item drops
All item drop rates from mobs and blocks are standardized.

## Item usage
- Status effects from food are standardized
- Suspicious Stew can never give Poison
- Endermite spawns from Ender Pearl throws are standardized per dimension
- Eye of Ender breaks are standardized
  - Also, the 2nd eye throw will never break
- Projectile RNG is standardized per role, per projectile and per dimension

## Mob behavior
- Villager trade offers are standardized
- Drowned never spawn with a Trident
  - Trident drops from Drowned are standardized
- Elder Guardians never afflict the player with Mining Fatigue
- Monsters and Bats do not spawn in Desert or Jungle Temples
- Mobs do not naturally spawn in Bastion Remnants, the ones that generate with the Bastion are still there
- Zombified Piglins do not pathfind into Bastion Remnants unless they are angry
- Magma Cube splitting amount is standardized
- Ghasts do not spawn within 80 blocks (5 chunks) of any player
- Natural mob spawns are standardized by chunk
- Fortress mob spawns are standardized
  - Mobs that fail to spawn or despawn before seeing a player are owed back to you

## Mob spawners
- Magma Cube spawning positions and sizes are standardized per Spawner
- Blaze spawning timings are standardized
- Blaze spawning positions in Spawners are standardized

>| # Details about Blaze Spawner standardization
>| Every spawn cycle the Spawner tries up to 4 spots. Your team's 1st spot is the same as every other team's 1st spot, no matter which Spawner it is at, and the time between cycles is the same too, so the Blazes come out at exactly the same x, y, z.
>| The spots are relative to how the Fortress is facing, so the same spot means the same place on the bridge in every Fortress.
>| If a block, water, lava, a mob or yourself is in the way, you will NOT get that Blaze. The spots are picked vanilla style, so they are more likely to be close to the Spawner.

- Zombie Spawners are replaced with either a Skeleton Spawner or a Spider Spawner

## Player & portal behaviors
- Player spawn coordinates are standardized, everyone spawns on the same block
- Initial Nether entry location is standardized by spawn coordinates

>| # Details about Nether entry
>| Your first portal is treated like you built it at spawn X/Z on Y64 in the overworld, however this does not guarantee Y64 in the Nether. The portal goes to the closest open space to that spot like vanilla, so if the Nether is solid around Y64 it can end up much higher or lower. Regardless, the portal is standardized for X, Y, Z.

- Portals out of the Nether will spawn on the surface if built at Nether Y48 or above, until your team has blinded, so you rarely get caved
  - If the surface there is water, the portal goes to Y70 instead
- Every End Portal in the seed has the same frames filled in

## Stronghold
All the Strongholds in the seed generate with the same rooms and the same layout (the vanilla Stronghold closest to (0,0) is used as the reference).
Caves, Ravines, Dungeons, Lakes and Mineshafts are copied in a 9 chunk radius around the starter Staircase. Terrain and Oceans are not standardized.

## Vanilla bug fixes
- End Portal frames and Silverfish Spawners cannot be overwritten by lakes or other structures
- The Dragon never shows up offset from where it really is, and never strafes towards a player who already respawned[^1]
- One-shot lag fix
- The End Fountain always generates, even over the void

[^1]: This doesn't include the 1 tick movement desync, that still exists.
