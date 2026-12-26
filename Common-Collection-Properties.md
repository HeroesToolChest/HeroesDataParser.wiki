These properties are shared by the items in the in-game collection, which are in these data files: `herodata`, `skindata`, `mountdata`, `bannerdata`, `spraydata`, `announcerpackdata`, `voicelinedata`, `portraitpackdata`, `rewardportraitdata`, `emoticonpackdata`, `boostdata`, and `bundledata`.

A property that has no value for an item is left out of that item.

## Properties
### Id
The object property for each item is the identifier.

### name
The name of the item.

### sortName
The text that the item is sorted by, instead of its name. It is not meant to be displayed, such as `1HeroAlarak`.

### hyperlinkId
The id used in the item's in-game chat link. It is often different from the Id. See [HyperlinkId](../wiki/HyperlinkId).

### franchise
The Blizzard franchise that the item is from.

| Value | Description |
| --- | --- |
| `Classic` | The classic Blizzard games |
| `Diablo` | Diablo |
| `Nexus` | Heroes of the Storm itself |
| `Overwatch` | Overwatch |
| `Starcraft` | StarCraft |
| `Warcraft` | Warcraft |
| `Unknown` | The franchise in the game data is not one of the above |

Usually only heroes, skins, mounts, and bundles have a franchise. For other items, the `category` may have it.

### rarity
```
Unknown
None
Common
Rare
Epic
Legendary
```
In the game, `None` and `Common` usually look the same.

### releaseDate
The date that the item was released, as `yyyy-MM-dd`. The earliest date is `2014-03-13`, the start of the technical alpha, which is also used for any item with an earlier date in the game data.

### category
The section of the collection that the item is in. The values are ids from the game data and depend on the type of item, such as `Beast` for a mount or `SeasonalEvents` for a spray.

### event
The seasonal or special event that the item is from. The values are ids from the game data, such as:
```
HallowsEnd
LunarFestival
SunsOutGunsOut
WinterVeil
```

### searchText
Extra words that find the item when searching the collection, separated by spaces.

### description
A short description of the item.

### infoText
Longer text about the item, such as the lore of a hero or skin.

### rewardLicenseIds
Ids for `rewardlicensedata` items. See [Reward License Data](../wiki/Reward-License-Data#finding-the-license-of-an-item).

## Only in Some Data Files
### attributeId
A short identifier, usually four characters. It is only in `herodata`, `skindata`, `mountdata`, `bannerdata`, `spraydata`, `announcerpackdata`, and `voicelinedata`.

Different types of items can have the same `attributeId`, so use it along with the type of item.

### isFreePlay
If true, then the item is free for all players. It is only in `bannerdata`, `spraydata`, `announcerpackdata`, and `voicelinedata`.