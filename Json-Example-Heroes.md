Replay version: 2.42.0.71449
```
  "Ragnaros": {
    "name": "Ragnaros",
    "cHeroId": "Ragnaros",
    "cUnitId": "HeroRagnaros",
    "attributeId": "Ragn",
    "difficulty": "Medium",
    "franchise": "Warcraft",
    "gender": "Male",
    "title": "The Firelord",
    "innerRadius": 0.875,
    "radius": 1.0,
    "releaseDate": "2016-12-14",
    "sight": 12.0,
    "speed": 4.3984,
    "type": "Melee",
    "rarity": "Epic",
    "mountLinkId": "SummonMount",
    "hearthLinkId": "Hearthstone",
    "searchText": "Ragnaros Firelord Molten Core MC Elemental WoW World of Warcraft Cataclysm Hearthstone HS",
    "description": "A Bruiser that can nullify enemy pushes against his Forts and Keeps.",
    "descriptors": [
      "EnergyImportant",
      "Escaper",
      "Overconfident",
      "RoleCaster",
      "WaveClearer"
    ],
    "portraits": {
      "heroSelect": "storm_ui_ingame_heroselect_btn_ragnaros.png",
      "leaderboard": "storm_ui_ingame_hero_leaderboard_ragnaros.png",
      "loading": "storm_ui_ingame_hero_loadingscreen_ragnaros.png",
      "partyPanel": "storm_ui_ingame_partypanel_btn_ragnaros.png",
      "target": "ui_targetportrait_hero_ragnaros.png"
    },
    "life": {
      "amount": 2000.0,
      "scale": 0.04,
      "regenRate": 4.168,
      "regenScale": 0.04
    },
    "energy": {
      "amount": 500.0,
      "type": "Mana",
      "regenRate": 3.0
    },
    "roles": [
      "Assassin"
    ],
    "ratings": {
      "complexity": 7.0,
      "damage": 8.0,
      "survivability": 8.0,
      "utility": 7.0
    },
    "weapons": [
      {
        "nameId": "RagnarosAttackWeapon",
        "range": 2.0,
        "period": 1.2,
        "damage": 171.0,
        "damageScale": 0.04
      }
    ],
    "abilities": {
      "basic": [
        {
          "nameId": "RagnarosEmpowerSulfuras",
          "name": "Empower Sulfuras",
          "shortTooltipId": "RagnarosEmpowerSulfuras",
          "fullTooltipId": "RagnarosEmpowerSulfuras",
          "icon": "storm_ui_icon_ragnaros_empowersulfuras.png",
          "energyTooltip": "<s val=\"StandardTooltipDetails\">Mana: 25</s>",
          "cooldownTooltip": "Cooldown: 4 seconds",
          "shortTooltip": "Deal damage in an area and heal Ragnaros",
          "fullTooltip": "Ragnaros's next Basic Attack is instant, dealing <c val=\"#TooltipNumbers\">191~~0.04~~</c> Ability damage in an area, and heals for <c val=\"#TooltipNumbers\">20%</c> of the damage dealt. Healing doubled versus Heroes.<n/><n/><c val=\"#ColorViolet\">Molten Core: Molten Swing</c><n/>Stun and damage nearby enemies.",
          "abilityType": "Q"
        },
        {
          "nameId": "RagnarosLivingMeteor",
          "name": "Living Meteor",
          "shortTooltipId": "RagnarosLivingMeteor",
          "fullTooltipId": "RagnarosLivingMeteor",
          "icon": "storm_ui_icon_ragnaros_livingmeteor.png",
          "energyTooltip": "<s val=\"StandardTooltipDetails\">Mana: 60</s>",
          "cooldownTooltip": "Cooldown: 12 seconds",
          "shortTooltip": "Summon a meteor to damage enemies in a line",
          "fullTooltip": "<c val=\"#TooltipNumbers\">Vector Targeting</c><n/>Summon a meteor at the target point that deals <c val=\"#TooltipNumbers\">68~~0.04~~</c> damage, then rolls in the target direction dealing <c val=\"#TooltipNumbers\">272~~0.04~~</c> damage per second for <c val=\"#TooltipNumbers\">1.75</c> seconds.<n/><n/><c val=\"#ColorViolet\">Molten Core: Meteor Shower</c><n/>Drop a line of meteor impacts.",
          "abilityType": "W"
        },
        {
          "nameId": "RagnarosBlastWave",
          "name": "Blast Wave",
          "shortTooltipId": "RagnarosBlastWave",
          "fullTooltipId": "RagnarosBlastWave",
          "icon": "storm_ui_icon_ragnaros_blastwave.png",
          "energyTooltip": "<s val=\"StandardTooltipDetails\">Mana: 50</s>",
          "cooldownTooltip": "Cooldown: 9 seconds",
          "shortTooltip": "Cause a delayed explosion around an ally",
          "fullTooltip": "Ignite Ragnaros or an ally, granting <c val=\"#TooltipNumbers\">25%</c> Movement Speed for <c val=\"#TooltipNumbers\">1.5</c> seconds before exploding dealing <c val=\"#TooltipNumbers\">104~~0.04~~</c> damage to nearby enemies.<n/><n/><c val=\"#ColorViolet\">Molten Core: Explosive Rune</c><n/>Cause a delayed explosion in a large area.",
          "abilityType": "E"
        }
      ],
      "heroic": [
        {
          "nameId": "RagnarosSulfurasSmash",
          "name": "Sulfuras Smash",
          "shortTooltipId": "RagnarosSulfurasSmash",
          "fullTooltipId": "RagnarosSulfurasSmash",
          "icon": "storm_ui_icon_ragnaros_sulfurassmash.png",
          "energyTooltip": "<s val=\"StandardTooltipDetails\">Mana: 75</s>",
          "cooldownTooltip": "Cooldown: 80 seconds",
          "shortTooltip": "Damage and Stun enemies in an area",
          "fullTooltip": "Hurl Sulfuras at the target area, landing after <c val=\"#TooltipNumbers\">0.75</c> seconds, dealing <c val=\"#TooltipNumbers\">198~~0.04~~</c> damage. Enemies in the center take <c val=\"#TooltipNumbers\">594~~0.04~~</c> damage instead and are Stunned for <c val=\"#TooltipNumbers\">0.5</c> seconds.",
          "abilityType": "Heroic"
        },
        {
          "nameId": "RagnarosLavaWaveTargetPoint",
          "name": "Lava Wave",
          "shortTooltipId": "RagnarosLavaWaveTargetPoint",
          "fullTooltipId": "RagnarosLavaWaveTargetPoint",
          "icon": "storm_ui_icon_ragnaros_lavawave.png",
          "energyTooltip": "<s val=\"StandardTooltipDetails\">Mana: 80</s>",
          "charges": {
            "countMax": 1,
            "countUse": 1,
            "countStart": 1,
            "hideCount": true,
            "recastCooldown": 5.0
          },
          "cooldownTooltip": "Cooldown: 120 seconds",
          "shortTooltip": "Send a wave of lava down a lane",
          "fullTooltip": "Release a wave of lava from Ragnaros's Core that travels down the targeted lane, dealing <c val=\"#TooltipNumbers\">240~~0.04~~</c> damage per second to non-Structure enemies in its path and instantly killing enemy Minions. Damage increased by <c val=\"#TooltipNumbers\">100%</c> versus Heroes.",
          "abilityType": "Heroic"
        }
      ],
      "trait": [
        {
          "nameId": "RagnarosMoltenCore",
          "name": "Molten Core",
          "shortTooltipId": "RagnarosMoltenCore",
          "fullTooltipId": "RagnarosMoltenCore",
          "icon": "storm_ui_icon_ragnaros_moltencore.png",
          "cooldownTooltip": "Cooldown: 120 seconds",
          "shortTooltip": "Take over a destroyed or Allied fort to unleash Ragnaros's full power",
          "fullTooltip": "Channel on an allied or destroyed Fort or Keep to replace it with Ragnaros's ultimate form, temporarily gaining new Abilities, having <c val=\"#TooltipNumbers\">3996~~0.04~~</c> Health that burns away over <c val=\"#TooltipNumbers\">18</c> seconds.<n/><n/>Ragnaros returns to his normal form upon losing all Health in Molten Core.",
          "abilityType": "Trait"
        }
      ]
    },
    "talents": {
      "level1": [
        {
          "nameId": "RagnarosEmpowerSulfurasSulfurasHungers",
          "name": "Sulfuras Hungers",
          "shortTooltipId": "RagnarosEmpowerSulfurasSulfurasHungers",
          "fullTooltipId": "RagnarosEmpowerSulfurasSulfurasHungers",
          "icon": "storm_ui_icon_ragnaros_empowersulfuras.png",
          "shortTooltip": "<c val=\"#TooltipQuest\">Quest:</c> Kill Minions with Empower Sulfuras to increase its damage",
          "fullTooltip": "<img path=\"@UI/StormTalentInTextQuestIcon\" alignment=\"uppermiddle\" color=\"B48E4C\" width=\"20\" height=\"22\"/><c val=\"#TooltipQuest\">Quest:</c> Every time Empower Sulfuras kills a Minion, its damage is increased by <c val=\"#TooltipNumbers\">1</c>, up to <c val=\"#TooltipNumbers\">30</c>.<n/><n/><img path=\"@UI/StormTalentInTextQuestIcon\" alignment=\"uppermiddle\" color=\"B48E4C\" width=\"20\" height=\"22\"/><c val=\"#TooltipQuest\">Reward:</c> After killing <c val=\"#TooltipNumbers\">30</c> Minions, increase its damage by an additional <c val=\"#TooltipNumbers\">90</c>.",
          "abilityType": "Q",
          "isQuest": true,
          "sort": 1,
          "abilityTalentLinkIds": [
            "RagnarosEmpowerSulfuras"
          ]
        },
        {
          "nameId": "RagnarosLivingMeteorShiftingMeteor",
          "name": "Shifting Meteor",
          "shortTooltipId": "RagnarosLivingMeteorShiftingMeteor",
          "fullTooltipId": "RagnarosLivingMeteorShiftingMeteor",
          "icon": "storm_ui_icon_ragnaros_livingmeteor.png",
          "shortTooltip": "<c val=\"#TooltipQuest\">Quest:</c> Hit Heroes to empower Living Meteor",
          "fullTooltip": "Each time an enemy is hit by the same Living Meteor, they take <c val=\"#TooltipNumbers\">3%</c> increased damage from it.<n/><n/><img path=\"@UI/StormTalentInTextQuestIcon\" alignment=\"uppermiddle\" color=\"B48E4C\" width=\"20\" height=\"22\"/><c val=\"#TooltipQuest\">Quest:</c> Hit <c val=\"#TooltipNumbers\">75</c> Heroes with Living Meteor.<n/><n/><img path=\"@UI/StormTalentInTextQuestIcon\" alignment=\"uppermiddle\" color=\"B48E4C\" width=\"20\" height=\"22\"/><c val=\"#TooltipQuest\">Reward:</c> After hitting <c val=\"#TooltipNumbers\">75</c> Heroes with Living Meteor, its duration is increased to <c val=\"#TooltipNumbers\">2.25</c> seconds, and it can be reactivated to change its direction once per use.",
          "abilityType": "W",
          "isQuest": true,
          "sort": 2,
          "abilityTalentLinkIds": [
            "RagnarosLivingMeteor"
          ]
        },
        {
          "nameId": "RagnarosBlastWaveEngulfingFlame",
          "name": "Engulfing Flame",
          "shortTooltipId": "RagnarosBlastWaveEngulfingFlame",
          "fullTooltipId": "RagnarosBlastWaveEngulfingFlame",
          "icon": "storm_ui_icon_ragnaros_blastwave.png",
          "shortTooltip": "Increase Blast Wave damage, radius",
          "fullTooltip": "Increase Blast Wave's damage by <c val=\"#TooltipNumbers\">75%</c> and its radius by <c val=\"#TooltipNumbers\">15%</c>.",
          "abilityType": "E",
          "sort": 3,
          "abilityTalentLinkIds": [
            "RagnarosBlastWave"
          ]
        }
      ],
      "level4": [
        {
          "nameId": "RagnarosLivingMeteorFireWard",
          "name": "Fire Ward",
          "shortTooltipId": "RagnarosLivingMeteorFireWard",
          "fullTooltipId": "RagnarosLivingMeteorFireWard",
          "icon": "storm_ui_icon_ragnaros_livingmeteor.png",
          "shortTooltip": "Living Meteor grants Spell Armor",
          "fullTooltip": "When Living Meteor hits an enemy Hero, gain a charge of Spell Armor, reducing damage from the next enemy ability by <c val=\"#TooltipNumbers\">50%</c>.<n/><n/>Stores up to <c val=\"#TooltipNumbers\">2</c> charges.",
          "abilityType": "W",
          "sort": 1,
          "abilityTalentLinkIds": [
            "RagnarosLivingMeteor"
          ]
        },
        {
          "nameId": "RagnarosBlastWaveSlowBurn",
          "name": "Slow Burn",
          "shortTooltipId": "RagnarosBlastWaveSlowBurn",
          "fullTooltipId": "RagnarosBlastWaveSlowBurn",
          "icon": "storm_ui_icon_ragnaros_blastwave.png",
          "shortTooltip": "Blast Wave slows enemies",
          "fullTooltip": "Blast Wave slows enemies hit by <c val=\"#TooltipNumbers\">40%</c> for <c val=\"#TooltipNumbers\">2</c> seconds.",
          "abilityType": "E",
          "sort": 2,
          "abilityTalentLinkIds": [
            "RagnarosBlastWave"
          ]
        },
        {
          "nameId": "RagnarosCatchingFire",
          "name": "Catching Fire",
          "shortTooltipId": "RagnarosCatchingFireTalent",
          "fullTooltipId": "RagnarosCatchingFireTalent",
          "icon": "storm_ui_icon_ragnaros_catchingfire.png",
          "cooldownTooltip": "Cooldown: 30 seconds",
          "shortTooltip": "<c val=\"#TooltipQuest\">Quest:</c> Regen Globes increase Health Regen",
          "fullTooltip": "<img path=\"@UI/StormTalentInTextQuestIcon\" alignment=\"uppermiddle\" color=\"B48E4C\" width=\"20\" height=\"22\"/><c val=\"#TooltipQuest\">Quest:</c> Gathering a Regeneration Globe increases Ragnaros' Health Regeneration by <c val=\"#TooltipNumbers\">1.25</c> per second, up to <c val=\"#TooltipNumbers\">18.75</c>.<n/><n/><img path=\"@UI/StormTalentInTextQuestIcon\" alignment=\"uppermiddle\" color=\"B48E4C\" width=\"20\" height=\"22\"/><c val=\"#TooltipQuest\">Reward:</c> After gathering <c val=\"#TooltipNumbers\">15</c> Regeneration Globes, activate Catching Fire to gain <c val=\"#TooltipNumbers\">25</c> Armor for <c val=\"#TooltipNumbers\">3</c> seconds, reducing damage taken by <c val=\"#TooltipNumbers\">25%</c>.",
          "abilityType": "Active",
          "isActive": true,
          "isQuest": true,
          "sort": 3
        }
      ],
      "level7": [
        {
          "nameId": "RagnarosEmpowerSulfurasHandOfRagnaros",
          "name": "Hand of Ragnaros",
          "shortTooltipId": "RagnarosEmpowerSulfurasHandOfRagnaros",
          "fullTooltipId": "RagnarosEmpowerSulfurasHandOfRagnaros",
          "icon": "storm_ui_icon_ragnaros_empowersulfuras.png",
          "shortTooltip": "Reduce Empower Sulfuras cooldown",
          "fullTooltip": "If Empower Sulfuras hits at least <c val=\"#TooltipNumbers\">2</c> enemy Heroes, it restores <c val=\"#TooltipNumbers\">10</c> Mana and its cooldown is reduced by <c val=\"#TooltipNumbers\">2</c> seconds.",
          "abilityType": "Q",
          "sort": 1,
          "abilityTalentLinkIds": [
            "RagnarosEmpowerSulfuras"
          ]
        },
        {
          "nameId": "RagnarosLivingMeteorMoltenPower",
          "name": "Molten Power",
          "shortTooltipId": "RagnarosLivingMeteorMoltenPower",
          "fullTooltipId": "RagnarosLivingMeteorMoltenPower",
          "icon": "storm_ui_icon_ragnaros_livingmeteor.png",
          "shortTooltip": "After hitting Heroes, next Living Meteor deals increased damage",
          "fullTooltip": "Each enemy Hero hit by Living Meteor increases the damage of the next Living Meteor by <c val=\"#TooltipNumbers\">20%</c>, up to a maximum of <c val=\"#TooltipNumbers\">100%</c>.",
          "abilityType": "W",
          "sort": 2,
          "abilityTalentLinkIds": [
            "RagnarosLivingMeteor"
          ]
        },
        {
          "nameId": "RagnarosBlisteringAttacks",
          "name": "Blistering Attacks",
          "shortTooltipId": "RagnarosBlisteringAttacks",
          "fullTooltipId": "RagnarosBlisteringAttacks",
          "icon": "storm_ui_icon_talent_autoattack_damage.png",
          "shortTooltip": "Periodically empower Basic Attacks against Heroes",
          "fullTooltip": "Every <c val=\"#TooltipNumbers\">10</c> seconds, Ragnaros's next Basic Attack against a Hero deals <c val=\"#TooltipNumbers\">60%</c> bonus damage. Hitting enemies with Basic Abilities reduces this cooldown by <c val=\"#TooltipNumbers\">1</c> second.",
          "abilityType": "Passive",
          "sort": 3
        }
      ],
      "level10": [
        {
          "nameId": "RagnarosSulfurasSmash",
          "name": "Sulfuras Smash",
          "shortTooltipId": "RagnarosSulfurasSmash",
          "fullTooltipId": "RagnarosSulfurasSmash",
          "icon": "storm_ui_icon_ragnaros_sulfurassmash.png",
          "energyTooltip": "<s val=\"StandardTooltipDetails\">Mana: 75</s>",
          "cooldownTooltip": "Cooldown: 80 seconds",
          "shortTooltip": "Damage and Stun enemies in an area",
          "fullTooltip": "Hurl Sulfuras at the target area, landing after <c val=\"#TooltipNumbers\">0.75</c> seconds, dealing <c val=\"#TooltipNumbers\">198~~0.04~~</c> damage. Enemies in the center take <c val=\"#TooltipNumbers\">594~~0.04~~</c> damage instead and are Stunned for <c val=\"#TooltipNumbers\">0.5</c> seconds.",
          "abilityType": "Heroic",
          "isActive": true,
          "sort": 1,
          "abilityTalentLinkIds": [
            "RagnarosSulfurasSmash"
          ]
        },
        {
          "nameId": "RagnarosLavaWave",
          "name": "Lava Wave",
          "shortTooltipId": "RagnarosLavaWaveTargetPoint",
          "fullTooltipId": "RagnarosLavaWaveTargetPoint",
          "icon": "storm_ui_icon_ragnaros_lavawave.png",
          "energyTooltip": "<s val=\"StandardTooltipDetails\">Mana: 80</s>",
          "charges": {
            "countMax": 1,
            "countUse": 1,
            "countStart": 1,
            "hideCount": true,
            "recastCooldown": 5.0
          },
          "cooldownTooltip": "Cooldown: 120 seconds",
          "shortTooltip": "Send a wave of lava down a lane",
          "fullTooltip": "Release a wave of lava from Ragnaros's Core that travels down the targeted lane, dealing <c val=\"#TooltipNumbers\">240~~0.04~~</c> damage per second to non-Structure enemies in its path and instantly killing enemy Minions. Damage increased by <c val=\"#TooltipNumbers\">100%</c> versus Heroes.",
          "abilityType": "Heroic",
          "isActive": true,
          "sort": 2,
          "abilityTalentLinkIds": [
            "RagnarosLavaWaveTargetPoint"
          ]
        }
      ],
      "level13": [
        {
          "nameId": "RagnarosEmpowerSulfurasCauterizeWounds",
          "name": "Cauterize Wounds",
          "shortTooltipId": "RagnarosEmpowerSulfurasCauterizeWounds",
          "fullTooltipId": "RagnarosEmpowerSulfurasCauterizeWounds",
          "icon": "storm_ui_icon_ragnaros_empowersulfuras.png",
          "shortTooltip": "Empower Sulfuras healing increased",
          "fullTooltip": "Empower Sulfuras heals for an additional <c val=\"#TooltipNumbers\">40%</c> of damage dealt to Heroes over <c val=\"#TooltipNumbers\">2</c> seconds.",
          "abilityType": "Q",
          "sort": 1,
          "abilityTalentLinkIds": [
            "RagnarosEmpowerSulfuras"
          ]
        },
        {
          "nameId": "RagnarosBlastWaveTemperedFlame",
          "name": "Tempered Flame",
          "shortTooltipId": "RagnarosBlastWaveTemperedFlame",
          "fullTooltipId": "RagnarosBlastWaveTemperedFlame",
          "icon": "storm_ui_icon_ragnaros_blastwave.png",
          "shortTooltip": "Blast Wave damage gives Shields",
          "fullTooltip": "When Blast Wave damages an enemy Hero, gain a Shield equal to <c val=\"#TooltipNumbers\">100%</c> of the damage dealt for <c val=\"#TooltipNumbers\">3</c> seconds.",
          "abilityType": "E",
          "sort": 2,
          "abilityTalentLinkIds": [
            "RagnarosBlastWave"
          ]
        },
        {
          "nameId": "RagnarosResilientFlame",
          "name": "Resilient Flame",
          "shortTooltipId": "RagnarosResilientFlame",
          "fullTooltipId": "RagnarosResilientFlame",
          "icon": "storm_ui_icon_Talent_Resistance.png",
          "shortTooltip": "Gain Armor when Stunned",
          "fullTooltip": "When Ragnaros is Stunned, he gains <c val=\"#TooltipNumbers\">40</c> Armor for <c val=\"#TooltipNumbers\">3</c> seconds, reducing damage taken by <c val=\"#TooltipNumbers\">40%</c>. <n/><n/>This effect has a <c val=\"#TooltipNumbers\">15</c> second cooldown.",
          "abilityType": "Passive",
          "sort": 3
        }
      ],
      "level16": [
        {
          "nameId": "RagnarosEmpowerSulfurasGiantScorcher",
          "name": "Giant Scorcher",
          "shortTooltipId": "RagnarosEmpowerSulfurasGiantScorcher",
          "fullTooltipId": "RagnarosEmpowerSulfurasGiantScorcher",
          "icon": "storm_ui_icon_ragnaros_empowersulfuras.png",
          "shortTooltip": "Empower Sulfuras deals extra damage to Heroes",
          "fullTooltip": "Empower Sulfuras burns enemy Heroes for <c val=\"#TooltipNumbers\">9%</c> of their maximum Health over <c val=\"#TooltipNumbers\">3</c> seconds. This additional damage does not heal Ragnaros.",
          "abilityType": "Q",
          "sort": 1,
          "abilityTalentLinkIds": [
            "RagnarosEmpowerSulfuras"
          ]
        },
        {
          "nameId": "RagnarosLivingMeteorMeteorBomb",
          "name": "Meteor Bomb",
          "shortTooltipId": "RagnarosLivingMeteorMeteorBomb",
          "fullTooltipId": "RagnarosLivingMeteorMeteorBomb",
          "icon": "storm_ui_icon_ragnaros_livingmeteor.png",
          "shortTooltip": "Living Meteor explodes at the end of its path",
          "fullTooltip": "Living Meteor explodes at the end of its path, dealing <c val=\"#TooltipNumbers\">220~~0.04~~</c> damage to all nearby enemies.",
          "abilityType": "W",
          "sort": 2,
          "abilityTalentLinkIds": [
            "RagnarosLivingMeteor"
          ]
        },
        {
          "nameId": "RagnarosBlastWaveBlastEcho",
          "name": "Blast Echo",
          "shortTooltipId": "RagnarosBlastWaveBlastEcho",
          "fullTooltipId": "RagnarosBlastWaveBlastEcho",
          "icon": "storm_ui_icon_ragnaros_blastwave.png",
          "shortTooltip": "A second Blast Wave is created after the first",
          "fullTooltip": "After Blast Wave explodes, another Blast Wave is created on Ragnaros.",
          "abilityType": "E",
          "sort": 3,
          "abilityTalentLinkIds": [
            "RagnarosBlastWave"
          ]
        }
      ],
      "level20": [
        {
          "nameId": "RagnarosSulfurasSmashFlamesOfSulfuron",
          "name": "Flames of Sulfuron",
          "shortTooltipId": "RagnarosSulfurasSmashFlamesOfSulfuron",
          "fullTooltipId": "RagnarosSulfurasSmashFlamesOfSulfuron",
          "icon": "storm_ui_icon_ragnaros_sulfurassmash.png",
          "shortTooltip": "Sulfuras Smash slows enemies, stuns longer",
          "fullTooltip": "Sulfuras Smash slows enemies by <c val=\"#TooltipNumbers\">50%</c> for <c val=\"#TooltipNumbers\">2</c> seconds, and enemies in the center are stunned for an additional <c val=\"#TooltipNumbers\">0.5</c> seconds.",
          "abilityType": "Heroic",
          "sort": 1,
          "abilityTalentLinkIds": [
            "RagnarosSulfurasSmash"
          ]
        },
        {
          "nameId": "RagnarosLavaWaveLavaSurge",
          "name": "Lava Surge",
          "shortTooltipId": "RagnarosLavaWaveLavaSurge",
          "fullTooltipId": "RagnarosLavaWaveLavaSurge",
          "icon": "storm_ui_icon_ragnaros_lavawave.png",
          "shortTooltip": "Lava Wave has two charges",
          "fullTooltip": "Lava Wave gains an additional charge and its cooldown is reduced by <c val=\"#TooltipNumbers\">30</c> seconds.",
          "abilityType": "Heroic",
          "sort": 2,
          "abilityTalentLinkIds": [
            "RagnarosLavaWaveTargetPoint"
          ]
        },
        {
          "nameId": "RagnarosMoltenCoreHeroicDifficulty",
          "name": "Heroic Difficulty",
          "shortTooltipId": "RagnarosMoltenCoreHeroicDifficulty",
          "fullTooltipId": "RagnarosMoltenCoreHeroicDifficulty",
          "icon": "storm_ui_icon_ragnaros_moltencore.png",
          "shortTooltip": "Enhances Molten Core Health, cooldown, damage",
          "fullTooltip": "Molten Core has <c val=\"#TooltipNumbers\">25%</c> increased Health and Damage, and its cooldown is reduced by <c val=\"#TooltipNumbers\">50</c> seconds.",
          "abilityType": "Trait",
          "sort": 3,
          "abilityTalentLinkIds": [
            "RagnarosMoltenCore"
          ]
        },
        {
          "nameId": "RagnarosSubmerge",
          "name": "Submerge",
          "shortTooltipId": "RagnarosSubmerge",
          "fullTooltipId": "RagnarosSubmerge",
          "icon": "storm_ui_icon_ragnaros_submerge.png",
          "toggleCooldown": 0.5,
          "cooldownTooltip": "Cooldown: 90 seconds",
          "shortTooltip": "Activate to heal and enter Stasis",
          "fullTooltip": "Ragnaros submerges below, entering Stasis and healing for <c val=\"#TooltipNumbers\">600~~0.04~~</c> Health over <c val=\"#TooltipNumbers\">3</c> seconds.",
          "abilityType": "Active",
          "isActive": true,
          "sort": 4
        }
      ]
    },
    "HeroUnits": [
      {
        "RagnarosBigRag": {
          "name": "Ragnaros",
          "cUnitId": "RagnarosBigRag",
          "radius": 3.0,
          "sight": 12.0,
          "speed": 4.3984,
          "type": "Ranged",
          "life": {
            "amount": 3996.0,
            "scale": 0.04,
            "regenRate": -222.0,
            "regenScale": 0.04
          },
          "energy": {
            "amount": 500.0,
            "type": "Mana",
            "regenRate": 3.0
          },
          "abilities": {
            "basic": [
              {
                "nameId": "RagnarosBigRagMoltenSwing",
                "name": "Molten Swing",
                "shortTooltipId": "RagnarosBigRagMoltenSwing",
                "fullTooltipId": "RagnarosBigRagMoltenSwing",
                "icon": "storm_ui_icon_ragnaros_moltenswing.png",
                "cooldownTooltip": "Cooldown: 6 seconds",
                "shortTooltip": "Stun and damage nearby enemies",
                "fullTooltip": "Swing Sulfuras in a wide arc, dealing <c val=\"#TooltipNumbers\">161~~0.04~~</c> damage and Stunning enemies for <c val=\"#TooltipNumbers\">1</c> second.<n/><n/>Damage increased by <c val=\"#TooltipNumbers\">25%</c> versus Minions, Mercenaries, and Monsters.",
                "abilityType": "Q"
              },
              {
                "nameId": "RagnarosBigRagMeteorShower",
                "name": "Meteor Shower",
                "shortTooltipId": "RagnarosBigRagMeteorShower",
                "fullTooltipId": "RagnarosBigRagMeteorShower",
                "icon": "storm_ui_icon_ragnaros_meteorshower.png",
                "cooldownTooltip": "Cooldown: 2.5 seconds",
                "shortTooltip": "Summon a line of meteors",
                "fullTooltip": "<c val=\"#TooltipNumbers\">Vector Targeting</c><n/>Summon <c val=\"#TooltipNumbers\">3</c> meteors at the target point that fall in the target direction. Each meteor deals <c val=\"#TooltipNumbers\">151~~0.04~~</c> damage and slows enemies by <c val=\"#TooltipNumbers\">25%</c> for <c val=\"#TooltipNumbers\">2</c> seconds.<n/><n/>Damage increased by <c val=\"#TooltipNumbers\">25%</c> versus Minions, Mercenaries, and Monsters.",
                "abilityType": "W"
              },
              {
                "nameId": "RagnarosBigRagExplosiveRune",
                "name": "Explosive Rune",
                "shortTooltipId": "RagnarosBigRagExplosiveRune",
                "fullTooltipId": "RagnarosBigRagExplosiveRune",
                "icon": "storm_ui_icon_ragnaros_explosiverune.png",
                "cooldownTooltip": "Cooldown: 4 seconds",
                "shortTooltip": "Cause a delayed explosion in a large area",
                "fullTooltip": "Create a rune that deals <c val=\"#TooltipNumbers\">285~~0.04~~</c> damage to non-Structure enemies after <c val=\"#TooltipNumbers\">1.5</c> seconds.<n/><n/>Damage increased by <c val=\"#TooltipNumbers\">25%</c> versus Minions, Mercenaries, and Monsters.",
                "abilityType": "E"
              }
            ]
          }
        }
      }
    ]
  }
```