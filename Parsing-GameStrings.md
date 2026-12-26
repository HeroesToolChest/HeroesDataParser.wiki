These tips are for the formats that keep the tags: `RawText`, `ColoredText`, and `ColoredTextWithScaling`. See [`--gamestring-text`](https://github.com/HeroesToolChest/HeroesDataParser#-g---gamestring-text) for all the formats.

For .NET, the [Heroes Locale Text](https://github.com/HeroesToolChest/Heroes.LocaleText) library can convert the gamestrings between the formats.

## General Tips
- Newlines are represented as `<n/>`
- `<sp/>` tags represent a single space character and only appear in `RawText`
- Tags are never nested
  - A nested tag, for example, is `<c val="FFFFFF"><c val="AAAAAA"></c></c>`
- Do not use an XML parser, as the text is not always valid XML
  - A `<` can be part of the text, such as `<c val="bfd4fd"><25</c>`
  - The space between two attributes can be missing, such as `width="20"height="22"`
- Ignore unknown tags, but keep the text inside of them
- Unicode characters may appear, usually in locales other than `enUS`
  - A common one is `\u00A0`, which is the Non-Breaking Space (NBSP) character
- Error tags `##ERROR##` only appear in `RawText` from HDP v4 or earlier
  - The error tag indicates that the value immediately preceding it was not parsed correctly
  - For example `<c val="#TooltipNumbers">0##ERROR##</c>`

## Level Expressions and Scaling
A value that changes with the hero's level is written as a level expression, `{{value:formula:precision}}`. In `RawText`, it is followed by its scaling in a separate tag:
```
<c val="#TooltipNumbers">{{200:scaled(40,0.0400390625)*5:0}}</c><c val="#ColorGray">~~0.04~~</c>
```
- To display the text, replace the level expression with its `value`, which is the value at level 0
- `~~0.04~~` is the scaling per level, which is 4%. The game does not show it, so it can be removed
- If the formula is not known, only the value is written, such as `200`

To work out the value at other levels, see [Scaled Values at a Level](https://github.com/HeroesToolChest/HeroesDataParser/wiki/Scaled-Values-at-a-Level).

## Style and Constant Tags
Constant tags are `<c>` and style tags are `<s>`. A constant is only a color. A style is a color along with other text settings, such as the font size, which are defined in the game files and are not in the tag.

The `val` attribute's value is one of the following:

| Value | Example |
| --- | --- |
| Constant name | `<c val="#TooltipNumbers">` |
| Style name | `<s val="StandardTooltipHeader">` |
| Color hex value, without a `#` | `<c val="bfd4fd">` |
| Gradient, two color hex values | `<s val="cbe8ff-ffffff">` |

- A hex value can have fewer than six digits. Add zeros to the start, so `ff00` is `00ff00`
- `val` can be empty, in which case use the default text color
- The names can be replaced with their hex values when extracting. The `hlt-name` attribute is the original name, if it was preserved. See the [`--gs-replace` and `--gs-preserve` options](https://github.com/HeroesToolChest/HeroesDataParser#--gs-replace-constant-vars---gs-replace-style-vars----gs-preserve-constant-vars---gs-preserve-style-vars)

## Image Tags
Image tags are self-closing:
```
<img path="@UI/StormTalentInTextQuestIcon" alignment="uppermiddle" color="B48E4C" width="20" height="22"/>
```

| Attribute | Description |
| --- | --- |
| `path` | The icon to use |
| `alignment` | The alignment of the icon with the text |
| `color` | The color hex value of the icon |
| `width`, `height` | The size of the icon |

The current `path` values and their icons:

| Path value | Icon |
| --- | --- |
| `@UI/StormTalentInTextQuestIcon` | `storm_ui_ingame_talentpanel_upgrade_quest_icon.dds` |
| `@UI/StormTalentInTextArmorIcon` | `storm_ui_ingame_status_resistshieldc3.dds` |

## Language Tags
Language tags are `<lang>`. They contain the forms of a word, separated by commas, and the `rule` attribute determines which one to use. If there is only one form, always use it.

They appear in the gamestrings of match awards, abilities, talents, and units.

> [!NOTE]
> The plain text formats remove the tag but keep all of the forms, such as `Geôlier,Geôlière`. Use one of the other formats to be able to choose the form.

### gender
Use the first form for a male hero and the second for a female hero. The `word` attribute is a placeholder for the hero, either `~HeroName~` or `%gender%`.

For the `frFR` locale, use either "Geôlier" or "Geôlière":
```
<lang rule="gender" word="~HeroName~">Geôlier,Geôlière</lang>
```

### plural
The form depends on a number. The `val` attribute is the placeholder of the number. If `val` is empty or missing, use the number before the tag.

For the `deDE` locale, use either "Tod" or "Tode", depending on `~TooltipSecondaryAmount~`:
```
~TooltipSecondaryAmount~ <lang rule="plural" val="~TooltipSecondaryAmount~">Tod,Tode</lang>
```

The `ruRU` locale has three forms, for numbers such as 1, 2, and 5:
```
<c val="#TooltipNumbers">6</c> <lang rule="plural">меч,меча,мечей</lang>
```

### jongsung
Only in the `koKR` locale. The form depends on how the word or number before the tag ends when it is read aloud. For `으로,로`, use `로` after a vowel or the consonant `ㄹ`, otherwise use `으로`:
```
<c val="#TooltipNumbers">60</c><lang rule="jongsung">으로,로</lang>
```

## Other Tags
- `<w>` tags appear in the `deDE` and `plPL` locales. Remove the tag and keep its text
- `<k val="SmartCommand"/>` represents the hotkey of a command