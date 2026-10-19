# FAQ

## Why am I not seeing the latest changes in my war?

Many changes only apply to new wars. Difficulty tiers, AI tech, and personalities are read afresh at every battle, so those do reach a war in progress, but the galaxy, its systems, and the cards already dealt do not change.

## Why am I seeing multiple Commanders for a single enemy army?

Bosses and contesting factions use shared armies, so one army holds several Commanders. See [Game Modes](Game-Modes#bosses-and-shared-armies).

## Why aren't awarded bounties showing on the player list?

Galactic War hides economy modifiers from the player list. The bounties are still awarded, and yours shows below your economy bar.

## When does the war end?

The war ends the moment the last boss falls, even while other enemy systems remain. There is no walk back through the galaxy. One exception: if the treasure planet still hides a loadout you have not unlocked, you are offered a chance to take it first. A defeated boss's systems pass to whichever faction was contesting them, and a system taken by a contesting faction falls when that faction's boss is defeated.

## I lost a battle. What now?

Without Hardcore you are moved back to the system you came from, with every card you held. Attack again when you are ready. With Hardcore the war is over. See [Playing a War](Playing-a-War#winning-and-losing-a-battle).

## Why are my Sub Commanders weaker than the enemy?

Sub Commanders ignore difficulty: they have a normal economy and play cautiously on every tier. Three cards make them better. See [Commander and Sub Commander Tech](Commander-and-Sub-Commander-Tech#sub-commander-techs).

## Can I change the difficulty during a war?

No. The tier is chosen when the war is created. A balance update to a named tier does reach a war in progress.

## Why is the game slow in big wars?

The Queller brain, Epic and larger galaxies, and deep systems with many armies all need more CPU and RAM. Choose the Titans brain or a smaller galaxy on a slower PC.

## Does GWO work without TITANS?

No. GWO needs Planetary Annihilation: TITANS.

## Where do I find the seed?

In the Galactic War Overhaul panel on the galaxy map. [Game Options](Game-Options#seeds) explains how to reuse it.

## What does the Hardcore menu do?

With the Hardcore option on, the in-game menu offers Abandon War in place of Surrender, and there is no restarting a lost battle. Without it, the menu offers Surrender and Continue War.

## Can I save and resume a war?

Yes. A war remembers the race mods and add-ons it was created with. A missing race mod or map pack blocks Fight until it is enabled again, and a disabled add-on shows a warning on resume. See [Races and Add-ons](Races-and-Add-ons).

## Why is a loadout dimmed in the Commander picker?

Paratrooper, Nomad, and Rapid Deployment depend on MLA units and cannot be used by another race. Neither can Artillery, Space Excavation, Tactical Nuke, Planetary Excavation, or Defense Tech, whose changes reach only MLA units. The race icons on each loadout show which races can use it. See [Loadouts](Loadouts).

## Why did I not earn a badge?

Badges are not earned on Custom difficulty, with developer mode on, or in a co-op war with more players than it was scaled for. See [Difficulty](Difficulty).

## How do I make my own loadout or tech card?

Start from the [New Galactic War Cards](https://github.com/Quitch/New-GW-Cards) template. Ask questions about making loadouts or tech cards in its [Discussions](https://github.com/Quitch/New-GW-Cards/discussions), and report a problem with the template in its [issues](https://github.com/Quitch/New-GW-Cards/issues). A problem with a card mod someone else made goes to that mod's author.

## Known issues

- The player and planet lists show MLA commander icons whatever the race. This is a base-game bug.
- Some loadouts are disabled for races other than MLA because of unit dependencies.
- Bugs and Exiles are not dealt some tech cards for MLA units they have access to.
- Section 17's Solar Cell cannot be built by MLA commanders or fabbers. With Second Wave also active, MLA AIs keep trying to build it and can stall - this is a Section 17 bug, fixed upstream but not yet released

## Reporting a bug

Press **Report a Galactic War Bug** on the war setup screen, in the galaxy map's menu, or in the menu of a Galactic War battle. It opens a new bug report on GitHub in your web browser, filled in with your war's details, tech cards, co-op settings, mods, and game language. You can also open a [new issue](https://github.com/Quitch/GW-AI-Overhaul/issues) yourself: include the mod version and seed from the Galactic War Overhaul panel.
