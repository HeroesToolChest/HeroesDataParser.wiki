This contains all the "units" except for Heroes. 

## Properties
### Id (unitId)
The object property for each item is the identifier

### scalingLinkIds
Ids for `veterancydata` items.

### summonedUnitIds
Ids for `unit` items. These are other units that the unit can "summon".

### abilities
See [Abilities and Talents](../wiki/Abilities-and-Talents).

### subAbilities
Sub-abilities are abilities that are not part of the "base" abilities. These abilities become available when another ability (including another sub-ability) is used or through a selected talent.

Example of sub-abilities for `Genji`.
```json
...
      "subAbilities": {
        "GenjiDragonblade|GenjiDragonblade|Heroic": {
          "Basic": [
            {
              "linkId": "GenjiDragonbladeAttack|GenjiDragonbladeAttack|Q",
              ...
            }
          ],
          "Heroic": [
            {
              "linkId": "GenjiDragonbladeAttack|GenjiDragonbladeAttack|Heroic",
              ...
            }
          ]
        },
        "Mount|SummonMount|Z": {
          "Mount": [
            {
              "linkId": "Dismount|UnsummonMount|Z",
              ...
            }
          ]
        },
        "GenjiDeflectDragonClaw|GenjiDeflectDragonClawTalent|Active|Level4": {
          "Activable": [
            {
              "linkId": "GenjiDeflectDragonClaw|GenjiDeflectDragonClawAbility|Active",
              ...
            }
          ]
        }
      },
...
```
There are four sub-abilities:
```
GenjiDragonbladeAttack|GenjiDragonbladeAttack|Q
GenjiDragonbladeAttack|GenjiDragonbladeAttack|Heroic
Dismount|UnsummonMount|Z
GenjiDeflectDragonClaw|GenjiDeflectDragonClawAbility|Active
```
In three `linkId` groups:
```
GenjiDragonblade|GenjiDragonblade|Heroic
Mount|SummonMount|Z
GenjiDeflectDragonClaw|GenjiDeflectDragonClawTalent|Active|Level4
```
These `linkId` groups are either abilities, other sub-abilities, or talents.
