Heroes Data Parser (HDP) extracts Heroes of the Storm game data into JSON files. This wiki explains the contents of those files and how to use them. For installation, options, and commands, see the [README](https://github.com/HeroesToolChest/HeroesDataParser#readme).

## General
- [Parsing GameStrings](../wiki/Parsing-GameStrings) - How to turn gamestrings into readable text, including the color, style, image, and language tags
- [Scaled Values at a Level](../wiki/Scaled-Values-at-a-Level) - How to work out a value, such as damage or life, at any hero level
- [Spray and Emoticon Animations](../wiki/Spray-and-Emoticon-Animations) - The animation properties, and how to create an animation from a texture sheet
- [Reward Portrait Extraction](../wiki/Reward-Portrait-Extraction) - How to get the reward portrait images, which are not in the game data

## Extracted Data
Each page is for one data file and explains the properties that need it, not every property. For all of the properties, see the JSON schema files in the [Heroes Data](https://github.com/HeroesToolChest/heroes-data2) repository, or create them with the [`schema export data`](https://github.com/HeroesToolChest/HeroesDataParser#schema-export-data) command.

- [Hero Data](../wiki/Hero-Data) (`herodata`) - Heroes, with their stats, abilities, talents, and the other hero units they control
- [Unit Data](../wiki/Unit-Data) (`unitdata`) - All units except heroes, with their stats, weapons, and abilities
- [Match Award Data](../wiki/Match-Award-Data) (`matchawarddata`) - Match awards, with their text for the score and end-of-match screens
- [Skin Data](../wiki/Skin-Data) (`skindata`) - Hero skins, with their special features, variations, and voice lines
- [Mount Data](../wiki/Mount-Data) (`mountdata`) - Mounts, with their type and variations
- [Banner Data](../wiki/Banner-Data) (`bannerdata`) - Banners
- [Spray Data](../wiki/Spray-Data) (`spraydata`) - Sprays, including the animated ones
- [Announcer Pack Data](../wiki/Announcer-Pack-Data) (`announcerpackdata`) - Announcer packs and the hero of each one
- [Voice Line Data](../wiki/Voice-Line-Data) (`voicelinedata`) - Voice lines and the hero of each one
- [Portrait Pack Data](../wiki/Portrait-Pack-Data) (`portraitpackdata`) - Portrait packs and the reward portraits in each one
- [Reward Portrait Data](../wiki/Reward-Portrait-Data) (`rewardportraitdata`) - Reward portraits, with their texture sheet and slot for extracting the image
- [Reward License Data](../wiki/Reward-License-Data) (`rewardlicensedata`) - The license IDs of the rewards that the collection items refer to with `rewardLicenseIds`
- [Emoticon Data](../wiki/Emoticon-Data) (`emoticondata`) - Emoticons, with the text to type in chat for each one
- [Emoticon Pack Data](../wiki/Emoticon-Pack-Data) (`emoticonpackdata`) - Emoticon packs and the emoticons in each one
- [Veterancy Data](../wiki/Veterancy-Data) (`veterancydata`) - The "flat" scaling that heroes and units refer to with `scalingLinkIds`
- [Boost Data](../wiki/Boost-Data) (`boostdata`) - Boosts
- [Bundle Data](../wiki/Bundle-Data) (`bundledata`) - Bundles and their contents, such as heroes, skins, and mounts
- [Loot Chest Data](../wiki/Loot-Chest-Data) (`lootchestdata`) - Loot chests, with their rarity, event, and number of rerolls
- [Type Description Data](../wiki/Type-Description-Data) (`typedescriptiondata`) - The icons shown when a reward is given
- [Map Data](../wiki/Map-Data) (`mapdata`) - Battlegrounds, with their ids, size, images, and objectives
- [Ability Link Data](../wiki/Ability-Link-Data) (`abillinkdata`) - The ability of each ability link index, for finding the abilities used in a replay

### Properties
These pages explain properties that are in more than one data file.

- [Common Collection Properties](../wiki/Common-Collection-Properties) - Properties shared by the collection items, such as `franchise`, `rarity`, and `event`
- [HyperlinkId](../wiki/HyperlinkId) - The id used in an item's in-game chat link
- [Abilities and Talents](../wiki/Abilities-and-Talents) - The ability and talent properties, and where each one appears in the in-game tooltip

## Legacy Documentation (prior to v5.0.0)
These pages are only for the output of HDP v4 and earlier.

- [(Legacy) Parsing Descriptions](../wiki/Parsing-Descriptions) - Tips for turning descriptions into readable text. Replaced by [Parsing GameStrings](../wiki/Parsing-GameStrings)
- [(Legacy) Override Files](../wiki/Override-Files) - The XML files that add to or override the parsed data
- [(Legacy) Animated Images](../wiki/Animated-Images) - The spray and emoticon `.gif` files. Replaced by [Spray and Emoticon Animations](../wiki/Spray-and-Emoticon-Animations)
- [(Legacy) Portrait Icon Extraction](../wiki/Portrait-Icon-Extraction) - How to extract the portrait images. Replaced by [Reward Portrait Extraction](../wiki/Reward-Portrait-Extraction)
- Output Info - Explains **some** of the properties in the output
  - [(Legacy) Output Info Hero Data](../wiki/Output-Info-Hero-Data)
  - [(Legacy) Output Info Unit Data](../wiki/Output-Info-Unit-Data)
  - [(Legacy) Output Info Match Award Data](../wiki/Output-Info-Match-Award-Data)
  - [(Legacy) Output Info Hero Skin Data](../wiki/Output-Info-Hero-Skin-Data)
  - [(Legacy) Output Info Mount Data](../wiki/Output-Info-Mount-Data)
  - [(Legacy) Output Info Banner Data](../wiki/Output-Info-Banner-Data)
  - [(Legacy) Output Info Spray Data](../wiki/Output-Info-Spray-Data)
  - [(Legacy) Output Info Announcer Data](../wiki/Output-Info-Announcer-Data)
  - [(Legacy) Output Info Voice Line Data](../wiki/Output-Info-Voice-Line-Data)
  - [(Legacy) Output Info Portrait Pack Data](../wiki/Output-Info-Portrait-Pack-Data)
  - [(Legacy) Output Info Reward Portrait Data](../wiki/Output-Info-Reward-Portrait-Data)
  - [(Legacy) Output Info Emoticon Data](../wiki/Output-Info-Emoticon-Data)
  - [(Legacy) Output Info Emoticon Pack Data](../wiki/Output-Info-Emoticon-Pack-Data)
  - [(Legacy) Output Info Behavior Veterancy Data](../wiki/Output-Info-Behavior-Veterancy-Data)
  - [(Legacy) Output Info Boost Data](../wiki/Output-Info-Boost-Data)
  - [(Legacy) Output Info Bundle Data](../wiki/Output-Info-Bundle-Data)
  - [(Legacy) Output Info Loot Chest Data](../wiki/Output-Info-Loot-Chest-Data)
  - [(Legacy) Output Info Type Description Data](../wiki/Output-Info-Type-Description-Data)
- Xml Examples
  - [(Legacy) Xml Example Hero Data](../wiki/Xml-Example-Hero-Data)
  - [(Legacy) Xml Example Unit Data](../wiki/Xml-Example-Unit-Data)
  - [(Legacy) Xml Example Match Award Data](../wiki/Xml-Example-Match-Award-Data)
  - [(Legacy) Xml Example Hero Skin Data](../wiki/Xml-Example-Hero-Skin-Data)
  - [(Legacy) Xml Example Mount Data](../wiki/Xml-Example-Mount-Data)
  - [(Legacy) Xml Example Banner Data](../wiki/Xml-Example-Banner-Data)
  - [(Legacy) Xml Example Spray Data](../wiki/Xml-Example-Spray-Data)
  - [(Legacy) Xml Example Announcer Data](../wiki/Xml-Example-Announcer-Data)
  - [(Legacy) Xml Example Voice Line Data](../wiki/Xml-Example-Voice-Line-Data)
  - [(Legacy) Xml Example Portrait Pack Data](../wiki/Xml-Example-Portrait-Pack-Data)
  - [(Legacy) Xml Example Reward Portrait Data](../wiki/Xml-Example-Reward-Portrait-Data)
  - [(Legacy) Xml Example Emoticon Data](../wiki/Xml-Example-Emoticon-Data)
  - [(Legacy) Xml Example Emoticon Pack Data](../wiki/Xml-Example-Emoticon-Pack-Data)
  - [(Legacy) Xml Example Behavior Veterancy Data](../wiki/Xml-Example-Behavior-Veterancy-Data)
  - [(Legacy) Xml Example Boost Data](../wiki/Xml-Example-Boost-Data)
  - [(Legacy) Xml Example Bundle Data](../wiki/Xml-Example-Bundle-Data)
  - [(Legacy) Xml Example Loot Chest Data](../wiki/Xml-Example-Loot-Chest-Data)
  - [(Legacy) Xml Example Type Description Data](../wiki/Xml-Example-Type-Description-Data)
- Json Examples
  - [(Legacy) Json Example Hero Data](../wiki/Json-Example-Hero-Data)
  - [(Legacy) Json Example Unit Data](../wiki/Json-Example-Unit-Data)
  - [(Legacy) Json Example Match Award Data](../wiki/Json-Example-Match-Award-Data)
  - [(Legacy) Json Example Hero Skin Data](../wiki/Json-Example-Hero-Skin-Data)
  - [(Legacy) Json Example Mount Data](../wiki/Json-Example-Mount-Data)
  - [(Legacy) Json Example Banner Data](../wiki/Json-Example-Banner-Data)
  - [(Legacy) Json Example Spray Data](../wiki/Json-Example-Spray-Data)
  - [(Legacy) Json Example Announcer Data](../wiki/Json-Example-Announcer-Data)
  - [(Legacy) Json Example Voice Line Data](../wiki/Json-Example-Voice-Line-Data)
  - [(Legacy) Json Example Portrait Pack Data](../wiki/Json-Example-Portrait-Pack-Data)
  - [(Legacy) Json Example Reward Portrait Data](../wiki/Json-Example-Reward-Portrait-Data)
  - [(Legacy) Json Example Emoticon Data](../wiki/Json-Example-Emoticon-Data)
  - [(Legacy) Json Example Emoticon Pack Data](../wiki/Json-Example-Emoticon-Pack-Data)
  - [(Legacy) Json Example Behavior Veterancy Data](../wiki/Json-Example-Behavior-Veterancy-Data)
  - [(Legacy) Json Example Boost Data](../wiki/Json-Example-Boost-Data)
  - [(Legacy) Json Example Bundle Data](../wiki/Json-Example-Bundle-Data)
  - [(Legacy) Json Example Loot Chest Data](../wiki/Json-Example-Loot-Chest-Data)
  - [(Legacy) Json Example Type Description Data](../wiki/Json-Example-Type-Description-Data)
