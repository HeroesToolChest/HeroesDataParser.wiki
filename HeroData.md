## Properties
### Hero Id
The object property for each item is the hero id.

### unitId
Always has the "Hero" prefix. Can be used to identify the heroes in the replay files as the hero's real names are localized.

### hyperlinkId
See [HyperlinkId](../wiki/HyperlinkId).

### attributeId
A four character identifier. Used for bans in the replay file.

### scalingLinkIds
An id for a `veterancydata` item.

### summonedUnitIds
An id for a `unit` item.

### defaultMountId
An id for a `mountdata` item.

### skinIds
An id for a `skindata` item.

### variationSkinIds
An id for a `skindata` item.

### voiceLineIds
An id for a `voiceline` item.

### mountCategoryIds
An id for a `mount` item.

### abilities
See [Abilities and Talents](../wiki/Abilities-and-Talents).

### subAbilities
Example of a subability for `DemonHunter`
```json
  "subAbilities": {
	"DemonHunterGloom|DemonHunterGloom|Active|Level13": {
	  "Activable": [
		{
		  "linkId": "DemonHunterGloom|DemonHunterGloomItem|Active",
		  "abilityId": "DemonHunterGloom",
		  "buttonId": "DemonHunterGloomItem",
		  "name": "Gloom",
		  "icon": "storm_ui_icon_valla_hatred_var1.png",
		  "cooldownText": "Cooldown: 5 seconds",
		  "shortText": "Consume Hatred to gain Spell Armor",
		  "fullText": "Activate to consume all Hatred, granting <c val=\"bfd4fd\" hlt-name=\"#TooltipNumbers\">3</c> Spell Armor per Hatred consumed for <c val=\"bfd4fd\" hlt-name=\"#TooltipNumbers\">5</c> seconds.<n/><n/><c val=\"00ff90\" hlt-name=\"#AbilityPassive\">Passive:</c> Gain <c val=\"bfd4fd\" hlt-name=\"#TooltipNumbers\">15</c> Spell Armor, and each stack of Hatred heals for <c val=\"bfd4fd\" hlt-name=\"#TooltipNumbers\">1.2</c><c val=\"a7a7a7\" hlt-name=\"#ColorGray\">~~0.04~~</c> Health per second.",
		  "abilityType": "Active"
		}
	  ]
    }
  },
```
### talents
See [Abilities and Talents](../wiki/Abilities-and-Talents).
