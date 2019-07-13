Replay version: 2.46.1.75132
```
{
  "AbathurEvolvedMonstrosity": {
    "name": "Evolved Monstrosity",
    "hyperlinkId": "AbathurEvolvedMonstrosity",
    "innerRadius": 0.375,
    "radius": 1.0,
    "sight": 9.0,
    "speed": 4.0,
    "damageType": "Summon",
    "attributes": [
      "Summoned"
    ],
    "portraits": {
      "targetInfo": "storm_ui_ingame_targetinfopanel_unit_abathur_monstrosity.png",
      "minimap": "storm_ui_minimapicon_monstrosity.png"
    },
    "life": {
      "amount": 1350.0,
      "scale": 0.04,
      "regenRate": 0.0,
      "regenScale": 0.0
    },
    "weapons": [
      {
        "nameId": "AbathurEvolveMonstrosityWeapon",
        "range": 2.0,
        "period": 1.0,
        "damage": 85.0,
        "damageScale": 0.04
      },
      {
        "nameId": "AbathurEvolveMonstrosityWeaponMelee",
        "range": 0.5,
        "period": 1.0,
        "damage": 85.0,
        "damageScale": 0.04
      }
    ],
    "abilities": {
      "mount": [
        {
          "nameId": "AbathurMonstrosityDeepTunnel",
          "buttonId": "AbathurMonstrosityDeepTunnel",
          "name": "Deep Tunnel",
          "icon": "storm_ui_icon_abathur_mount.png",
          "cooldownTooltip": "Cooldown: 80 seconds",
          "shortTooltip": "Tunnel to a location.",
          "fullTooltip": "Order your Evolved Monstrosity to quickly tunnel to a visible location",
          "abilityType": "Z"
        }
      ],
      "action": [
        {
          "nameId": "HeroGenericSummonedUnitSpecialCaseInteraction",
          "buttonId": "SummonedUnitSpecialCaseInteraction",
          "name": "Summoned Unit Special Case Interaction",
          "icon": "storm_temp_btn-ability-protoss-prismaticbeam-color.png",
          "abilityType": "Hold"
        }
      ]
    }
  },
…
}
```