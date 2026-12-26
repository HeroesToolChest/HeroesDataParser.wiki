This contains the id of each ability link by its index. A replay file refers to an ability by this index, so this file is used to find which ability it is.

The file has no text and is the same for all localizations, so its name has no localization, such as `abillinkdata_20000.json`.

## Properties
Unlike the other data files, each item is a single value and not an object. For example:
```json
"items": {
  "1": "AttackAbil",
  "2": "MoveAbil",
  "10": "AlarakDiscordStrike"
}
```

### Index
The property name is the index of the ability link. In a replay file, it is the `m_abilLink` value in the game events.

Some indexes are missing, as they have no id.

### Id
The value is the id of the ability. It can be matched with the `abilityId` property in [Abilities and Talents](../wiki/Abilities-and-Talents).

Not every id is an ability in the hero or unit data:
- It can be an ability that does not exist in the game data
- It can include a command, such as `SamuroMirrorImage,Execute`
- It can be a token, such as `##abil##`

## Using the Correct File
The indexes come from the order that the game loads its data, so they can change between game versions. Use the file from the same version as the replay.

Maps can add their own abilities, with indexes that come after the base ones. To include them, also enable the `map` extractor (`-e abillink -e map`) and use the file of the replay's map. By default, this is a patch file, which is applied to the base file with the [`json-patch apply`](https://github.com/HeroesToolChest/HeroesDataParser#json-patch-apply) command. If the map has no patch file, use the base file.