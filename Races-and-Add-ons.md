# Races and Add-ons

A race is a unit faction from a server mod: Legion, Bugs, or Exiles. With the right mods installed you can fight a war as one, and every enemy faction fields one too. Add-ons are unit packs that extend a race.

## Requirements

Races need the **GW Server Mods** mod plus the race's own server mod. Without GW Server Mods there is no Race picker and every war is MLA. With Bugs or Exiles, also use the **AI Bugfixes and Enhancements** mod: without it, some of their structures cannot be built (see [Races](#races)).

From the next release, GW Server Mods and AI Bugfixes and Enhancements are [installed with GWO](Home#installation), so you add only the race's mod. Keep AI Bugfixes and Enhancements enabled when you fight with or against Exiles. Without it, an Exiles AI with a loaded Strategic Missile Launcher can stop the battle, and AIs that have seen a deployed Ambush Turret keep their armies at home.

## Choosing your race

The Race picker on the war setup screen (tooltip "The units you and your Sub Commanders field. Each race's AI is picked with the AI button.") sets the units you and your Sub Commanders use. Your tech cards apply to your race's units by matching each card to the units of the same kind and tier. Combat units, defences, and superweapons are also matched by job, such as anti-air, artillery, or scout: a card for the Stinger, an anti-air bot, changes Legion's anti-air Patriot and none of its other bots, and a card for the Laser Defense Tower changes the race's turrets but not its walls, mines, or artillery. Basic artillery comes from Artillery Tech and advanced defences from Advanced Defense Technology, as for MLA. A race unit whose job no vanilla unit of its kind has is matched to some of that kind's other vanilla units. Choosing Cluster as your faction locks the race to MLA.

## Enemy races

The enemy pool is every installed race plus MLA. Disable a race mod to keep it out of a war. You can instead press the AI button on the war setup screen and switch the race OFF in the Opponent column. MLA can be switched off like any race, but one race always stays on. The Guardians field your race whatever the switches say. An enemy Cluster faction that draws a race other than MLA fights as an ordinary faction, without Cluster's Commander stacks. If the only races left on belong to mods you have since disabled, Go To War asks you to switch a race on. The war panel lists the races a restricted war allows. The Unique Races [game option](Game-Options) stops enemy factions sharing a race with you or with each other until every race in play has been used. Each race is fought by the [AI brain](AI-Brains) that knows it.

## Races

| Race   | Commanders                                         | Brains                                                | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------ | -------------------------------------------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Legion | Overwatch, Cyclops, Cataphract, Raptor, Quad, Tank | Titans, Queller, and Penchant                         | Every card in the Basic deck applies to Legion units. The Galactic War Overhaul deck's Upgrade Tech cards do not exist for Legion                                                                                                                                                                                                                                                                                                                                          |
| Bugs   | Bug Alpha Commander                                | Titans, Penchant, and Queller with the Queller AI mod | Research factories and their unlocks work as in a skirmish. Nothing is withheld beyond the MLA-only cards and loadouts. Without the AI Bugfixes and Enhancements mod, the Scourge Toxin Launcher cannot be built. From the next release, it always can be. Known issue: some cards for MLA units Bugs can access are not dealt                                                                                                                                             |
| Exiles | Maxim, Blueberry, Brainiac                         | Titans, Penchant, and Queller with the Queller AI mod | Exiles field no orbital unit beyond the launcher, so every orbital card is withheld, plus the MLA-only cards and loadouts. Without the AI Bugfixes and Enhancements mod, the Ambush Turret and the Strategic Missile Launcher cannot be built. From the next release, they always can be (see [Requirements](#requirements)). Known issue: some cards for MLA units Exiles can access are not dealt. Taurus is not offered: the current Exiles release does not include it |

MLA only: Protocol: Kill-switch, Planetary Radar Tech, every [Upgrade Tech](Upgrade-Tech) card except Commander Upgrade Tech and the three Sub Commander techs, and the Paratrooper, Nomad, and Rapid Deployment loadouts. The Artillery, Space Excavation, Tactical Nuke, Planetary Excavation, and Defense Tech loadouts are MLA only too.

The Replicate AI mod adds Replicate, which fights only on [Replicate stars](Replicate-Stars) and as a Replicate Sub Commander. It is never a race you can play or an enemy faction's race.

## Add-ons

| Add-on      | What it brings to Galactic War                                                                                             |
| ----------- | -------------------------------------------------------------------------------------------------------------------------- |
| Second Wave | 23 MLA units, 15 Legion units, and 6 Bugs units. The AI fields them too                                                    |
| Section 17  | MLA units, and for Legion the Ligma, Ægir, and gantry with its four exclusives: Big Bill, Pineapple, Floater, and Horntail |
| Osmech      | 45 MLA units, many of them titans. Osmech ships no AI data, so only players field them                                     |

An add-on's units arrive with the vanilla unit of the same kind (combat units are also matched by job): unlock the vanilla unit and the add-on's equivalents come with it. A Legion or Bugs player's card tooltips name the add-on units that race receives.

## Missing mods

A war remembers the race mods and add-ons it was created with.

- A missing race mod blocks Fight, and the Galactic War Overhaul panel lists it under **Missing Races**. Enable it again to continue. This includes Replicate AI in a war with Replicate stars.
- A missing map pack blocks Fight the same way, under **Missing Map Packs**.
- A disabled add-on shows a warning when the war is resumed. The war continues without its units.
