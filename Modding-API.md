# Modding API

This page is for modders. It is a short map of what another mod can add to Galactic War Overhaul and where to register it. The full, step-by-step guide is the [New-GW-Cards](https://github.com/Quitch/New-GW-Cards) template: start there, copy it, and complete the labelled parts.

## What a mod can add

- **Loadouts**, available from the start or unlocked on the treasure planet.
- **Tech cards**, dealt from every deck.
- **Whole decks** in the Techs picker, composed from other decks and individual cards.
- **Translations** of its own text, through the Mod Translations mod.

Galactic War cannot use server-mod units. A card can only grant or change units that ship with the game and TITANS.

## Registration points

A mod's scene script pushes onto these lists, and Galactic War Overhaul reads them when the scene loads. Register in every scene the data is read in: each scene is a fresh page, so a loadout pushed only in the setup scene is missing from the treasure pool and from the co-op loadout picker.

| List                           | What registering there does                               | Scenes                     |
| ------------------------------ | --------------------------------------------------------- | -------------------------- |
| `gwoCards`                     | Adds a tech card to every deck                            | play                       |
| `gwoCardsToUnits`              | Gives a card a "Which Units?" tooltip                     | play                       |
| `gwoCardsWithoutTooltip`       | Suppresses the "Which Units?" tooltip on a card           | play                       |
| `gwoCardsGrantingAdvancedTech` | Marks a card as giving T2 access                          | play                       |
| `gwoSpecs`                     | Adds unit spec changes the battle applies                 | play                       |
| `gwoNewStartCards`             | Adds a loadout to the picker and the treasure pool        | start, play, co-op loadout |
| `gwoStartingCards`             | Adds a loadout that is available from the start           | start, co-op loadout       |
| `gwoStarCardsWhichBreakAllies` | Marks a loadout that stops allied Commanders being placed | start                      |
| `gwoLoadoutBanks`              | Registers where a mod records its own loadout unlocks     | start, play, co-op loadout |
| `gwoDecks`                     | Adds a deck to the Techs picker                           | start, play, co-op loadout |

## Decks

A deck descriptor looks like this:

```js
model.gwoDecks.push({
  id: "mym-nomad", // unique; saved into the war
  name: "!LOC:Nomad", // picker option and war panel; the UI adds the word Deck
  tooltip: "!LOC:Nomad-only tech.", // optional
  include: ["Basic"], // optional: other registered decks to compose
  cards: ["mym_card_a", "gwc_minion"], // optional: individual card ids
});
```

- `cards` takes any card id: the mod's own or a stock one. A missing card costs one card at deal time, never a hang.
- `include` takes the id of any already registered deck: `Basic`, `Expanded`, or another mod's. Registration runs in mod priority order, so a mod that includes another mod's deck declares it as a dependency and uses a higher priority number.
- The resolved deck is deduplicated. Order is include expansions first, then own cards.
- A deck must resolve to at least one card and must not claim a built-in id. A bad descriptor is logged and skipped. Where two mods claim one id, the later registration wins with a warning.
- A war saved with a deck whose mod has since been removed deals the full Galactic War Overhaul deck with one console warning, and the picker restores to it.

## Loadout banks

A mod that records its own unlocks registers its bank so the unlock survives the mod being removed and reinstalled:

```js
model.gwoLoadoutBanks.push({
  prefix: "mym_start_",
  path: "coui://ui/mods/com.pa.YOURNAME.MODNAME/bank.js",
});
```

The module at `path` exposes `hasStartCard` and `addStartCard`. The prefix routes a won loadout back to the mod that shipped it. A mod's loadout ids must contain `_start_` and must not begin `gwc_start`, because ids that begin `gwc_start` always go to the base game's own bank.

## Co-op

`galacticWarMod` in `modinfo.json` decides whether every player in a co-op war must have the mod. `false` keeps the mod personal. `true` adds it to the list the host's war requires, and every player must match the host's version. The New-GW-Cards README explains it in full.

## Compatibility promise

The names of the shared card functions, the key names for units and unit groups, and the deal signature are stable. The unit paths behind those keys are not, and are re-pointed whenever the base game moves a file.
