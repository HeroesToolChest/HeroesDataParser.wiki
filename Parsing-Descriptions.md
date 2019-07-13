## Tips
- All new lines are `<n/>`
- There are no nested tags
- All [color tags](/koliva8245/HeroesDataParser/wiki/Parsing-Descriptions#color-values)  are `<c val=""></c>`
- [Image tags](/koliva8245/HeroesDataParser/wiki/Parsing-Descriptions#image-tags) `<img path="" ... />` all start with `<image path=` and are self-closing

## Color values
**Beginning with v4.0.0, the variable names will be automatically replaced with the hex value.**

The `val` attribute for `<c>` tags sometimes contains a color hex value and other times a text variable

Please note the text variables were all set to uppercase

| Text Variable  | Hex Value |
| ------------- | ------------- |
| #ABILITYPASSIVE | #00FF90 |
| #COLORCREAMYELLOW | #FFFF80 |
| #COLORRED| #FF0000 |
| #COLORVIOLET | #D65CFF |
| #COLORYELLOW | #E1C72C|
| #GLOWCOLORRED | #FF5858 |
| #MALTHAELTRAIT | #00DFDF |
| #STANDARDTOOLTIPHEADER  | #FFFFFF  |
| #TOOLTIPNUMBERS  | #BFD4FD  |
| #TOOLTIPQUEST | #E4B800 |
| #WHITEMANEDESPERATION| #FF8B8B |
| #WHITEMANEZEAL| #FFF5C2 |

## Image tags
The `path` attribute value determines the image icon to use

Here is a list of current path values and their icons:

| Path value  | Icon |
| ------------- | ------------- |
| @UI/StormTalentInTextQuestIcon  | storm_ui_ingame_talentpanel_upgrade_quest_icon.dds  |
| @UI/StormTalentInTextArmorIcon  | storm_ui_ingame_status_resistshieldc3.dds  |

For the `ArmorIcon`, there are three different colors to determine if it is for `Spell`, `Physical`, or `Both` Armor.  The color attribute values are listed below:

Please note there is no `#` in the hex values

| Color value  | Type |
| ------------- | ------------- |
| e12bfc  | Spell  |
| ff6600  | Physical  |
| BBBBBB  | Both  |

There is a also a `height` and `width` attribute to determine the size of the icon.