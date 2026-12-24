# Dungeon to Dungeon

A community addon for [Polestar](https://polestar.guide), the leveling guide
addon for World of Warcraft: Forever, by mortenebak. It is a separate addon;
it is not made by Polestar.

An **Alliance** route from level 13 to 60 that goes from one dungeon to the
next. It is planned for a tank (Warrior or Druid), with their class quests
included, but every class can follow it. Between the runs it picks up the
dungeon quests, does the outdoor chains that unlock them, and hands in.

## Can you level on dungeons alone?

Not quite. Each dungeon's quests pay once, and dungeon kills give 60% of
their Classic XP. The first clears, their quests and the unlocking chains
leave gaps. At each one the guide looks at your character's level and suggests
the zone that fits it, the Polestar guide to open there, and how many repeat runs
the same stretch would take. Already high enough? It goes straight to the door.

| Run | Enter at | Quests completed inside | XP from unlocking chains | Levels missing before it |
|---|---|---|---|---|
| The Hall of Thanes | 14.7 | 4 | 3,300 | 1.4 |
| Ruins of Lordaeron | 18.2 | 2 | 8,300 | 1.6 |
| The Deadmines | 20.3 | 6 | 0 | 0.7 |
| Wailing Caverns | 20.5 | 5 | 1,400 | none |
| Blackfathom Deeps | 25.2 | 5 | 1,400 | 2.8 |
| The Stockade | 26.1 | 6 | 2,900 | none |
| Excavation Site: Wetlands | 28.1 | 5 | 7,900 | 0.5 |
| Razorfen Kraul | 31.1 | 4 (+1 Warrior) | 2,500 | 2.0 |
| Gnomeregan | 31.4 | 8 | 4,200 | none |
| City of Dalaran | 31.7 | 4 | 600 | none |
| Scarlet Monastery | 35.3 | 3 | 4,800 | 1.5 |
| The Drowned City | 37.7 | 3 | 0 | 1.8 |
| Razorfen Downs | 39.8 | 5 | 0 | 1.6 |
| Krol'dok Stronghold | 43 | 4 | 22,700 | 2.4 |
| Uldaman | 43.2 | 7 | 8,500 | none |
| Uldaman, second run | 43.2 | 2 | 2,400 | none |
| Zul'Farrak | 46.1 | 7 | 4,200 | 1.6 |
| Maraudon | 48.1 | 7 | 0 | 1.3 |
| Alcaz Prison | 50.9 | 5 | 3,900 | 2.1 |
| Sunken Temple | 52.2 | 6 (+1 Warrior or Druid) | 32,400 | 0.6 |
| Blackrock Depths | 54.7 | 9 | 11,600 | 1.9 |
| Blackrock Depths, second run | 54.7 | 1 | 0 | none |
| Blackmaw Hold | 55 | 5 | 600 | none |
| Dire Maul | 54 | 3 (+2 from level 56, +1 Warrior or Druid) | 0 | none |
| Blackrock Spire | 55.7 | 6 | 0 | none |
| Stratholme | 58 | 5 | 6,600 | 1.1 |
| Scholomance | 58 | 3 | 0 | none |

"Quests completed inside" counts the quests whose objectives you finish, or that
you hand in, inside the dungeon, including the ones you pick up there. Quests you
only pick up inside and finish elsewhere are not counted. "+1" is a class quest.

Planned from Polestar's quest data, 150 elite kills a run in a full group of
five, no rested XP. The kill count is an estimate, so read the gaps as a guide.

## For players

1. Install Polestar first.
2. Download `PolestarPack_DungeonToDungeon-<version>.zip` from this project's
   releases and unzip it into `Interface/AddOns/`, next to `Polestar`.
3. Restart the game. The guides are in Polestar's guide menu
   (`/polestar guides`) under Community guides.

Report problems here, not to Polestar.

## For authors

`forge guide lint` checks the guides. To publish a new version to
[polestar.guide](https://polestar.guide), raise `version` in `pack.json`,
commit it, and push a tag with the same version:

```sh
git tag -a v1.2.0 -m "What changed in this version"
git push origin v1.2.0
```

GitHub Actions uploads the guides, and the tag's message becomes the release
notes.

Licence: CC-BY-4.0 (see `LICENSE`).
