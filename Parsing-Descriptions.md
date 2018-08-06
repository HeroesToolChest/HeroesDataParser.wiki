## Tips
- All new lines are `<n/>`
- There are no nested tags
- All [color tags](/koliva8245/HeroesDataParser/wiki/Parsing-Descriptions#color-values)  are `<c val=""></c>`
- [Image tags](/koliva8245/HeroesDataParser/wiki/Parsing-Descriptions#image-tags) `<img path="" ... />` all start with `<image path=` and are self-closing

## Color values
The `val` attribute for `<c>` tags sometimes contains a color hex value and other times a text variable

Please note the text variables were all set to uppercase

| Text Variable  | Hex Value |
| ------------- | ------------- |
| #TOOLTIPNUMBERS  | #BFD4FD  |
| #STANDARDTOOLTIPHEADER  | #FFFFFF  |
| #TOOLTIPQUEST | #E4B800 |
| #ABILITYPASSIVE | #00FF90 |
| #COLORVIOLET | #D65CFF |
| #COLORCREAMYELLOW | #FFFF80 |
| #MALTHAELTRAIT | #00DFDF |
| #GLOWCOLORRED | #FF5858 |
| #WHITEMANEDESPERATION| #FF8B8B |
| #WHITEMANEZEAL| #FFF5C2 |

## Image tags
The `path` attribute value determines the image icon to use

Here is a list of current path values and their icons:

| Path value  | Icon |
| ------------- | ------------- |
| @UI/StormTalentInTextQuestIcon  | storm_ui_taskbar_buttonicon_quests.dds  |
| @UI/StormTalentInTextArmorIcon  | storm_ui_ingame_status_resistshieldc3.dds  |

For the `ArmorIcon`, there are three different colors to determine if it is for `Spell`, `Physical`, or `Both` Armor.  The color attribute values are listed below:

Please note there is no `#` in the hex values

| Color value  | Type |
| ------------- | ------------- |
| e12bfc  | Spell  |
| ff6600  | Physical  |
| BBBBBB  | Both  |

There is a also a `height` and `width` attribute to determine the size of the icon.