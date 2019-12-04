## Tips
- All new lines are `<n/>`
- There are no nested tags
- All [color tags](/koliva8245/HeroesDataParser/wiki/Parsing-Descriptions#color-values)  are `<c val=""></c>` or `<s val=""></s>`
- [Image tags](/koliva8245/HeroesDataParser/wiki/Parsing-Descriptions#image-tags) `<img path="" ... />` all start with `<image path=` and are self-closing
- Error tags `##ERROR##`only appear in raw descriptions (0)
  - The error tag means the number left of the tag is incorrect as it was not parsed correctly

## Color values
**Beginning with v4.0.0, the variable names are automatically replaced with the hex value and as such the table below will not be updated anymore.**

The `val` attribute for `<c>` and `<s>` tags sometimes contains a color hex value and other times a text variable.

Internally the `c` ones signifies that it's a constant with a hex value while the `s` is a style and contains other things such a height, template, font style, etc...

The file with all the constants and styles is located at `\core.stormmod\base.stormdata\ui\fontstyles.stormstyle`. This file can be extracted using the `extract` command.

Please note the text variables were all set to uppercase.

**Legacy Table, not being updated anymore**

| Text Variable  | Hex Value |
| ------------- | ------------- |
| #ABILITYPASSIVE | 00FF90 |
| #COLORCREAMYELLOW | FFFF80 |
| #COLORRED| FF0000 |
| #COLORVIOLET | D65CFF |
| #COLORYELLOW | E1C72C|
| #GLOWCOLORRED | FF5858 |
| #MALTHAELTRAIT | 00DFDF |
| #STANDARDTOOLTIPHEADER  | FFFFFF  |
| #TOOLTIPNUMBERS  | BFD4FD  |
| #TOOLTIPQUEST | E4B800 |
| #WHITEMANEDESPERATION| FF8B8B |
| #WHITEMANEZEAL| FFF5C2 |

## Image tags
The `path` attribute value determines the image icon to use.

Here is a list of current path values and their icons:

| Path value  | Icon |
| ------------- | ------------- |
| @UI/StormTalentInTextQuestIcon  | storm_ui_ingame_talentpanel_upgrade_quest_icon.dds  |
| @UI/StormTalentInTextArmorIcon  | storm_ui_ingame_status_resistshieldc3.dds  |

For the `ArmorIcon`, there are three different colors to determine if it is for `Spell`, `Physical`, or `Both` Armor.  The color attribute values are listed below:

| Color value  | Type |
| ------------- | ------------- |
| e12bfc  | Spell  |
| ff6600  | Physical  |
| BBBBBB  | Both  |

There is a also a `height` and `width` attribute to determine the size of the icon.