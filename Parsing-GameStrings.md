## General Tips
- All newlines are represented as `<n/>`
- All [color tags](/HeroesToolChest/HeroesDataParser/wiki/Parsing-Gamestrings#color-tags) use the format `<c val=""></c>` or `<s val=""></s>`
- [Image tags](/HeroesToolChest/HeroesDataParser/wiki/Parsing-Gamestrings#image-tags) use the format `<img path="" ... />` and are self-closing
- Tags are never nested
  - A nested tag, for example, is `<c val="FFFFFF"><c val="AAAAAA"></c></c>`
- Error tags `##ERROR##` only appear in `RawText`
  - The error tag indicates that the value immediately preceding it was not parsed correctly
  - For example `<c val=\"#TooltipNumbers\">0##ERROR##</c>`
- `<sp/>` tags represent a single space character

## Color Tags
Color tags are `<c>` (constant) or `<s>` (style). Constants only contain a `val` attribute, while styles also contain text-related attributes.

The `val` attribute's value is either a color hex value or a named variable.

## Image tags
Image tags are `<img>`. The `path` attribute value determines the image icon to use.

Here is a list of current path values and their icons:

| Path value  | Icon |
| ------------- | ------------- |
| @UI/StormTalentInTextQuestIcon  | storm_ui_ingame_talentpanel_upgrade_quest_icon.dds  |
| @UI/StormTalentInTextArmorIcon  | storm_ui_ingame_status_resistshieldc3.dds  |

There are also `height` and `width` attributes that determine the size of the icon.