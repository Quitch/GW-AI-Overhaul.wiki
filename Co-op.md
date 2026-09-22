# Co-op

Every feature of the mod works in co-op. One player hosts the war and the others join as viewers. The lobby is titled "GWO Co-op - Difficulty:" followed by the tier.

## Host and viewers

The war belongs to the host. The host's mods, difficulty, options, and deck are the war's. Viewers join through Browse Games and play the host's war. The host's launch progress is mirrored to viewers.

Every player should run GWO at the same version as the host. The mod does not check this, and a mismatch can show different information to different players.

## Loadouts and tech

By default every player shares one inventory. Two settings in the Co-op Campaign window on the war setup screen change that. The host chooses them when creating the war, and they cannot be changed afterwards:

- **Separate loadout & tech** gives every player their own loadout, inventory, offers, Sub Commanders, star cards, and treasure planet offer. A viewer's reroll goes through the host, and viewers see "Host Choosing Tech" while the host decides.
- **Separate races** lets every player pick their own race and commander when they choose their loadout. Its tooltip reads "Each player picks their own race when they choose their loadout. Requires Separate loadout & tech." It offers the races the war was created with that the host still runs, and is not available under the Cluster faction.

Players with separate tech may hold copies of each other's cards. The Sub Commander card's weight uses the larger of the host's retinue and every player's retinue combined.

## On the galaxy map

- **Ping:** select an unexplored system and press Ping to mark it for everyone. Pings have a three-second cooldown and change nothing in the war.
- **Selection:** your selection follows the host's until you pick a system of your own.
- **Colours:** every player takes a colour from the faction's co-op palette. Sub Commanders never share a player's colour.

## Scaling

The war is scaled for the number of players it was created with:

- boss Commanders, the minimum armies per system, and the reinforcement rate are multiplied by the player count
- system size grows one step for every extra player

If more players join than the war was scaled for, victory badges are disabled for that war.

## The treasure planet

Each player is judged on their own unlocks. With shared tech the host's offer is the war's; with separate tech each player receives their own. The Guardians hold every player's tech combined. See [Loadouts](Loadouts).

## Leaving and rejoining

A viewer who leaves keeps a copy of the war and can carry on with it alone. A viewer who rejoins picks up the war as it stands, and their Sub Commanders are kept for them. After a battle only the host can press Continue War; viewers wait for the host.

## War end

When the war ends, a "Waiting for players" modal holds the host until every viewer has caught up.
