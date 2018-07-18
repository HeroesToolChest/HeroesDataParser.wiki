Replay version: 2.35.0.66488
```
"Abathur": {
    "name": "Abathur",
    "cHeroId": "Abathur",
    "cUnitId": "HeroAbathur",
    "attributeId": "Abat",
    "difficulty": "VeryHard",
    "franchise": "Starcraft",
    "gender": "Neutral",
    "innerRadius": 0.75,
    "radius": 0.75,
    "releaseDate": "2014-03-13",
    "sight": 12.0,
    "speed": 4.3984,
    "type": "Melee",
    "rarity": "Legendary",
    "description": "A unique Hero that can manipulate the battle from anywhere on the map.",
    "portraits": {
      "heroSelect": "storm_ui_ingame_heroselect_btn_infestor.png",
      "leaderboard": "storm_ui_ingame_hero_leaderboard_abathur.png",
      "loading": "storm_ui_ingame_hero_loadingscreen_abathur.png",
      "partyPanel": "storm_ui_ingame_partypanel_btn_abathur.png",
      "target": "ui_targetportrait_hero_abathur.png"
    },
    "life": {
      "lifeAmount": 685.0,
      "lifeScale": 0.04,
      "lifeRegenRate": 1.4257,
      "regenScale": 0.04
    },
    "roles": [
      "Specialist"
    ],
    "ratings": {
      "complexity": 9.0,
      "damage": 3.0,
      "survivability": 1.0,
      "utility": 7.0
    },
    "weapons": [
      {
        "nameId": "HeroAbathur",
        "range": 1.0,
        "period": 0.7,
        "damage": 26.0,
        "damageScale": 0.04
      }
    ],
    "abilities": {
      "basic": [
        {
          "nameId": "AbathurSymbiote",
          "name": "Symbiote",
          "shortTooltipId": "AbathurSymbiote",
          "fullTooltipId": "AbathurSymbiote",
          "icon": "storm_ui_icon_abathur_symbiote.png",
          "cooldown": {
            "value": 4.0
          },
          "shortTooltip": "Assist an ally and gain new abilities",
          "fullTooltip": "Spawn and attach a Symbiote to a target ally or Structure. While active, Abathur controls the Symbiote, gaining access to new Abilities. The Symbiote is able to gain XP from nearby enemy deaths."
        },
        {
          "nameId": "AbathurToxicNest",
          "name": "Toxic Nest",
          "shortTooltipId": "AbathurToxicNest",
          "fullTooltipId": "AbathurToxicNest",
          "icon": "storm_ui_icon_abathur_toxicnest.png",
          "cooldown": {
            "value": 10.0,
            "recast": 0.0625
          },
          "charges": {
            "countMax": 3,
            "countUse": 1,
            "countStart": 3
          },
          "shortTooltip": "Spawn a mine",
          "fullTooltip": "Spawn a mine that becomes active after a short time. Deals <c val=\"#TooltipNumbers\">153~~0.04~~</c> damage and reveals the enemy for <c val=\"#TooltipNumbers\">4</c> seconds. Lasts <c val=\"#TooltipNumbers\">90</c> seconds.<n/><n/>Stores up to <c val=\"#TooltipNumbers\">3</c> charges."
        }
      ],
      "heroic": [
        {
          "nameId": "AbathurUltimateEvolution",
          "name": "Ultimate Evolution",
          "shortTooltipId": "AbathurUltimateEvolution",
          "fullTooltipId": "AbathurUltimateEvolution",
          "icon": "storm_ui_icon_abathur_ultimateevolution.png",
          "cooldown": {
            "value": 70.0
          },
          "shortTooltip": "Clone target allied Hero and control it",
          "fullTooltip": "Clone target allied Hero and control it for <c val=\"#TooltipNumbers\">20</c> seconds. Abathur has perfected the clone, granting it <c val=\"#TooltipNumbers\">20%</c> Spell Power, <c val=\"#TooltipNumbers\">20%</c> bonus Attack Damage, and <c val=\"#TooltipNumbers\">10%</c> bonus Movement Speed. Cannot use their Heroic Ability."
        },
        {
          "nameId": "AbathurEvolveMonstrosity",
          "name": "Evolve Monstrosity",
          "shortTooltipId": "AbathurEvolveMonstrosityHotbar",
          "fullTooltipId": "AbathurEvolveMonstrosityHotbar",
          "icon": "storm_ui_icon_abathur_evolvemonstrosity.png",
          "cooldown": {
            "value": 90.0
          },
          "shortTooltip": "Minion or Locust becomes a powerful Monstrosity",
          "fullTooltip": "Turn an allied Minion or Locust into a Monstrosity. When enemy Minions near the Monstrosity die, it gains <c val=\"#TooltipNumbers\">5%</c> Health and <c val=\"#TooltipNumbers\">5%</c> Basic Attack damage, stacking up to <c val=\"#TooltipNumbers\">40</c> times.  The Monstrosity takes <c val=\"#TooltipNumbers\">50%</c> less damage from non-Heroic enemies.<n/><n/>Using Symbiote on the Monstrosity allows Abathur to control it, in addition to Symbiote's normal benefits.  This Ability can be reactivated to automatically cast Symbiote on his Monstrosity."
        }
      ],
      "trait": [
        {
          "nameId": "AbathurSpawnLocusts",
          "name": "Locust Strain",
          "shortTooltipId": "AbathurLocustStrain",
          "fullTooltipId": "AbathurLocustStrain",
          "icon": "storm_ui_icon_abathur_spawnlocust.png",
          "cooldown": {
            "value": 15.0
          },
          "shortTooltip": "Spawn locusts that attack down the nearest lane",
          "fullTooltip": "Spawns a Locust to attack down the nearest lane every <c val=\"#TooltipNumbers\">15</c> seconds. Locusts last for <c val=\"#TooltipNumbers\">25</c> seconds, have <c val=\"#TooltipNumbers\">316~~0.04~~</c> health and deal <c val=\"#TooltipNumbers\">34~~0.04~~</c> damage with each Basic Attack."
        }
      ],
      "mount": [
        {
          "nameId": "AbathurDeepTunnel",
          "name": "Deep Tunnel",
          "shortTooltipId": "AbathurDeepTunnel",
          "fullTooltipId": "AbathurDeepTunnel",
          "icon": "storm_ui_icon_Abathur_Mount.png",
          "cooldown": {
            "value": 30.0
          },
          "shortTooltip": "Tunnel to a location.",
          "fullTooltip": "Quickly tunnel to a visible location"
        }
      ]
    },
    "talents": {
      "level1": [
        {
          "nameId": "AbathurMasteryPressurizedGlands",
          "name": "Pressurized Glands",
          "shortTooltipId": "AbathurSymbiotePressurizedGlandsTalent",
          "fullTooltipId": "AbathurSymbiotePressurizedGlandsTalent",
          "icon": "storm_ui_icon_abathur_spikeburst.png",
          "shortTooltip": "Increases Spike Burst range and decreases cooldown",
          "fullTooltip": "Increases the range of Symbiote's Spike Burst by <c val=\"#TooltipNumbers\">25%</c> and decreases the cooldown by <c val=\"#TooltipNumbers\">1</c> second.",
          "sort": 1
        },
        {
          "nameId": "AbathurCombatStyleSurvivalInstincts",
          "name": "Survival Instincts",
          "shortTooltipId": "AbathurLocustStrainSurvivalInstinctsTalent",
          "fullTooltipId": "AbathurLocustStrainSurvivalInstinctsTalent",
          "icon": "storm_ui_icon_abathur_spawnlocust.png",
          "shortTooltip": "Increases Locust Health and duration",
          "fullTooltip": "Increases Locust's Health by <c val=\"#TooltipNumbers\">40%</c> and duration by <c val=\"#TooltipNumbers\">40%</c>.",
          "sort": 2
        },
        {
          "nameId": "AbathurMasteryRegenerativeMicrobes",
          "name": "Regenerative Microbes",
          "shortTooltipId": "AbathurSymbioteRegenerativeMicrobesTalent",
          "fullTooltipId": "AbathurSymbioteRegenerativeMicrobesTalent",
          "icon": "storm_ui_icon_abathur_carapace.png",
          "shortTooltip": "Carapace heals target",
          "fullTooltip": "Symbiote's Carapace heals the target for <c val=\"#TooltipNumbers\">68~~0.04~~</c> Health per second over <c val=\"#TooltipNumbers\">4</c> seconds.",
          "sort": 3
        },
        {
          "nameId": "AbathurMasteryEnvenomedNestsToxicNest",
          "name": "Envenomed Nest",
          "shortTooltipId": "AbathurToxicNestEnvenomedNestTalent",
          "fullTooltipId": "AbathurToxicNestEnvenomedNestTalent",
          "icon": "storm_ui_icon_abathur_toxicnest.png",
          "shortTooltip": "Toxic Nests deal more damage",
          "fullTooltip": "Toxic Nests deal <c val=\"#TooltipNumbers\">75%</c> more damage over <c val=\"#TooltipNumbers\">3</c> seconds.",
          "sort": 4
        }
      ],
      "level4": [
        {
          "nameId": "AbathurMasteryProlificDispersal",
          "name": "Prolific Dispersal",
          "shortTooltipId": "AbathurToxicNestProlificDispersalTalent",
          "fullTooltipId": "AbathurToxicNestProlificDispersalTalent",
          "icon": "storm_ui_icon_abathur_toxicnest.png",
          "shortTooltip": "Increases Toxic Nest charges",
          "fullTooltip": "Reduces the cooldown of Toxic Nest by <c val=\"#TooltipNumbers\">2</c> seconds and adds <c val=\"#TooltipNumbers\">2</c> additional charges.",
          "sort": 1
        },
        {
          "nameId": "AbathurMasteryBallistospores",
          "name": "Ballistospores",
          "shortTooltipId": "AbathurToxicNestBallistosporesTalent",
          "fullTooltipId": "AbathurToxicNestBallistosporesTalent",
          "icon": "storm_ui_icon_abathur_toxicnest_var1.png",
          "shortTooltip": "Toxic Nests have global range and last longer",
          "fullTooltip": "Increases Toxic Nest's range to global and increases duration by <c val=\"#TooltipNumbers\">25%</c>.",
          "sort": 2
        },
        {
          "nameId": "AbathurSymbioteCarapaceSustainedCarapace",
          "name": "Sustained Carapace",
          "shortTooltipId": "AbathurSymbioteCarapaceSustainedCarapaceTalent",
          "fullTooltipId": "AbathurSymbioteCarapaceSustainedCarapaceTalent",
          "icon": "storm_ui_icon_abathur_carapace.png",
          "shortTooltip": "Increases Carapace shield and persists after Symbiote",
          "fullTooltip": "Increases the Shield amount of Symbiote's Carapace by <c val=\"#TooltipNumbers\">40%</c> and allows it to persist after Symbiote ends.",
          "sort": 3
        },
        {
          "nameId": "AbathurSymbioteAdrenalOverload",
          "name": "Adrenal Overload",
          "shortTooltipId": "AbathurSymbioteAdrenalOverloadTalent",
          "fullTooltipId": "AbathurSymbioteAdrenalOverloadTalent",
          "icon": "storm_ui_icon_abathur_symbiote.png",
          "shortTooltip": "Symbiote host gains Attack Speed",
          "fullTooltip": "Heroic Symbiote hosts gain <c val=\"#TooltipNumbers\">25%</c> increased Attack Speed.",
          "sort": 4
        }
      ],
      "level7": [
        {
          "nameId": "AbathurMasteryNeedlespine",
          "name": "Needlespine",
          "shortTooltipId": "AbathurSymbioteNeedlespineTalent",
          "fullTooltipId": "AbathurSymbioteNeedlespineTalent",
          "icon": "storm_ui_icon_abathur_stab.png",
          "shortTooltip": "Increases Stab damage and range",
          "fullTooltip": "Increases the damage and range of Symbiote's Stab by <c val=\"#TooltipNumbers\">20%</c>.",
          "sort": 1
        },
        {
          "nameId": "AbathurMasteryVileNestsToxicNest",
          "name": "Vile Nest",
          "shortTooltipId": "AbathurToxicNestVileNestTalent",
          "fullTooltipId": "AbathurToxicNestVileNestTalent",
          "icon": "storm_ui_icon_abathur_toxicnest.png",
          "shortTooltip": "Toxic Nests slow Move Speed",
          "fullTooltip": "Toxic Nests slow enemy Movement Speed by <c val=\"#TooltipNumbers\">40%</c> for <c val=\"#TooltipNumbers\">2.5</c> seconds.",
          "sort": 2
        },
        {
          "nameId": "AbathurSymbioteCarapaceNetworkedCarapace",
          "name": "Networked Carapace",
          "shortTooltipId": "AbathurSymbioteCarapaceNetworkedCarapaceTalent",
          "fullTooltipId": "AbathurSymbioteCarapaceNetworkedCarapaceTalent",
          "icon": "storm_ui_icon_abathur_carapace.png",
          "shortTooltip": "Carapace shields all nearby allies",
          "fullTooltip": "Using Symbiote's Carapace also applies an untalented Carapace Shield to all nearby allied Heroes, Minions, and Mercenaries.",
          "sort": 3
        },
        {
          "nameId": "GenericTalentCalldownMULE",
          "name": "Calldown: MULE",
          "shortTooltipId": "GenericCalldownMule",
          "fullTooltipId": "GenericCalldownMule",
          "icon": "storm_ui_icon_talent_mule.png",
          "cooldown": {
            "value": 60.0
          },
          "shortTooltip": "Activate to heal Structures",
          "fullTooltip": "Activate to calldown a Mule that repairs Structures, one at a time, near target point for <c val=\"#TooltipNumbers\">40</c> seconds, healing for <c val=\"#TooltipNumbers\">100</c> Health every <c val=\"#TooltipNumbers\">1</c> second. ",
          "sort": 4
        }
      ],
      "level10": [
        {
          "nameId": "AbathurHeroicAbilityUltimateEvolution",
          "name": "Ultimate Evolution",
          "shortTooltipId": "AbathurUltimateEvolution",
          "fullTooltipId": "AbathurUltimateEvolution",
          "icon": "storm_ui_icon_abathur_ultimateevolution.png",
          "cooldown": {
            "value": 70.0
          },
          "shortTooltip": "Clone target allied Hero and control it",
          "fullTooltip": "Clone target allied Hero and control it for <c val=\"#TooltipNumbers\">20</c> seconds. Abathur has perfected the clone, granting it <c val=\"#TooltipNumbers\">20%</c> Spell Power, <c val=\"#TooltipNumbers\">20%</c> bonus Attack Damage, and <c val=\"#TooltipNumbers\">10%</c> bonus Movement Speed. Cannot use their Heroic Ability.",
          "sort": 1
        },
        {
          "nameId": "AbathurHeroicAbilityEvolveMonstrosity",
          "name": "Evolve Monstrosity",
          "shortTooltipId": "AbathurEvolveMonstrosityHotbar",
          "fullTooltipId": "AbathurEvolveMonstrosityHotbar",
          "icon": "storm_ui_icon_abathur_evolvemonstrosity.png",
          "cooldown": {
            "value": 90.0
          },
          "shortTooltip": "Minion or Locust becomes a powerful Monstrosity",
          "fullTooltip": "Turn an allied Minion or Locust into a Monstrosity. When enemy Minions near the Monstrosity die, it gains <c val=\"#TooltipNumbers\">5%</c> Health and <c val=\"#TooltipNumbers\">5%</c> Basic Attack damage, stacking up to <c val=\"#TooltipNumbers\">40</c> times.  The Monstrosity takes <c val=\"#TooltipNumbers\">50%</c> less damage from non-Heroic enemies.<n/><n/>Using Symbiote on the Monstrosity allows Abathur to control it, in addition to Symbiote's normal benefits.  This Ability can be reactivated to automatically cast Symbiote on his Monstrosity.",
          "sort": 2
        }
      ],
      "level13": [
        {
          "nameId": "AbathurCombatStyleAssaultStrain",
          "name": "Assault Strain",
          "shortTooltipId": "AbathurLocustStrainAssaultStrainTalent",
          "fullTooltipId": "AbathurLocustStrainAssaultStrainTalent",
          "icon": "storm_ui_icon_abathur_spawnlocust.png",
          "shortTooltip": "Locusts cleave and explode",
          "fullTooltip": "Locust Basic Attacks cleave for <c val=\"#TooltipNumbers\">50%</c> damage, and explode on death for <c val=\"#TooltipNumbers\">102~~0.04~~</c> damage.",
          "sort": 1
        },
        {
          "nameId": "AbathurCombatStyleBombardStrain",
          "name": "Bombard Strain",
          "shortTooltipId": "AbathurLocustStrainBombardStrainTalent",
          "fullTooltipId": "AbathurLocustStrainBombardStrainTalent",
          "icon": "storm_ui_icon_abathur_spawnlocust_var1.png",
          "shortTooltip": "Locusts gain a ranged attack",
          "fullTooltip": "Locust's Basic Attacks become a long-range siege attack that deal <c val=\"#TooltipNumbers\">70%</c> more damage.",
          "sort": 2
        },
        {
          "nameId": "AbathurMasterySpatialEfficiency",
          "name": "Spatial Efficiency",
          "shortTooltipId": "AbathurSymbioteSpatialEfficiencyTalent",
          "fullTooltipId": "AbathurSymbioteSpatialEfficiencyTalent",
          "icon": "storm_ui_icon_abathur_stab.png",
          "shortTooltip": "Stab gains an additional charge",
          "fullTooltip": "Symbiote's Stab gains <c val=\"#TooltipNumbers\">1</c> additional charge and its Cooldown is reduced by <c val=\"#TooltipNumbers\">.5</c> seconds.",
          "sort": 3
        },
        {
          "nameId": "AbathurSymbioteSpikeBurstSomaTransference",
          "name": "Soma Transference",
          "shortTooltipId": "AbathurSymbioteSpikeBurstSomaTransferenceTalent",
          "fullTooltipId": "AbathurSymbioteSpikeBurstSomaTransferenceTalent",
          "icon": "storm_ui_icon_abathur_spikeburst.png",
          "shortTooltip": "Spike Burst heals for each Hero hit",
          "fullTooltip": "Symbiote's Spike Burst heals the host for <c val=\"#TooltipNumbers\">64~~0.04~~</c> Health per enemy Hero hit.",
          "sort": 4
        }
      ],
      "level16": [
        {
          "nameId": "AbathurMasteryEnvenomedSpikes",
          "name": "Envenomed Spikes",
          "shortTooltipId": "AbathurSymbioteEnvenomedSpikesTalent",
          "fullTooltipId": "AbathurSymbioteEnvenomedSpikesTalent",
          "icon": "storm_ui_icon_abathur_spikeburst.png",
          "shortTooltip": "Spike Burst slows Move Speed",
          "fullTooltip": "Abathur's Symbiote's Spike Burst also slows enemy Movement Speed by <c val=\"#TooltipNumbers\">40%</c> for <c val=\"#TooltipNumbers\">2</c> seconds.",
          "sort": 1
        },
        {
          "nameId": "AbathurMasteryAdrenalineBoost",
          "name": "Adrenaline Boost",
          "shortTooltipId": "AbathurSymbioteAdrenalineBoostTalent",
          "fullTooltipId": "AbathurSymbioteAdrenalineBoostTalent",
          "icon": "storm_ui_icon_abathur_carapace.png",
          "shortTooltip": "Carapace increases Move Speed",
          "fullTooltip": "Symbiote's Carapace increases the Movement Speed of the target by <c val=\"#TooltipNumbers\">40%</c> for <c val=\"#TooltipNumbers\">3.5</c> seconds.",
          "sort": 2
        },
        {
          "nameId": "AbathurCombatStyleLocustBrood",
          "name": "Locust Brood",
          "shortTooltipId": "AbathurLocustSwarm",
          "fullTooltipId": "AbathurLocustSwarm",
          "icon": "storm_ui_icon_abathur_spawnlocust.png",
          "cooldown": {
            "value": 45.0
          },
          "shortTooltip": "Spawn a group of Locusts",
          "fullTooltip": "Activate to spawn <c val=\"#TooltipNumbers\">3</c> Locusts at a nearby location.",
          "sort": 3
        },
        {
          "nameId": "AbathurVolatileMutation",
          "name": "Volatile Mutation",
          "shortTooltipId": "AbathurVolatileMutationTalent",
          "fullTooltipId": "AbathurVolatileMutationTalent",
          "icon": "storm_ui_icon_abathur_volatilemutation.png",
          "shortTooltip": "Heroic summons radiate damage",
          "fullTooltip": "Ultimate Evolution clones and Monstrosities deal <c val=\"#TooltipNumbers\">137~~0.04~~</c> damage to nearby enemies every <c val=\"#TooltipNumbers\">3</c> seconds and when they die.",
          "sort": 4
        }
      ],
      "level20": [
        {
          "nameId": "AbathurUltimateEvolutionEvolutionaryLink",
          "name": "Evolutionary Link",
          "shortTooltipId": "AbathurUltimateEvolutionEvolutionaryLinkTalent",
          "fullTooltipId": "AbathurUltimateEvolutionEvolutionaryLinkTalent",
          "icon": "storm_ui_icon_abathur_ultimateevolution.png",
          "shortTooltip": "Ultimate Evolution target gets a Shield",
          "fullTooltip": "As long as the Ultimate Evolution is alive, the original target of the clone gains a Shield equal to <c val=\"#TooltipNumbers\">25%</c> of their maximum Health.  Refreshes every <c val=\"#TooltipNumbers\">5</c> seconds.",
          "sort": 1
        },
        {
          "nameId": "AbathurMasteryEvolutionComplete",
          "name": "Evolution Complete",
          "shortTooltipId": "AbathurMonstrosityEvolutionCompleteTalent",
          "fullTooltipId": "AbathurMonstrosityEvolutionCompleteTalent",
          "icon": "storm_ui_icon_abathur_evolvemonstrosity.png",
          "shortTooltip": "Monstrosity gains Deep Tunnel",
          "fullTooltip": "Monstrosity gains the ability to Deep Tunnel to any visible location once every <c val=\"#TooltipNumbers\">25</c> seconds.",
          "sort": 2
        },
        {
          "nameId": "AbathurSymbioteHivemind",
          "name": "Hivemind",
          "shortTooltipId": "AbathurSymbioteHivemindTalent",
          "fullTooltipId": "AbathurSymbioteHivemindTalent",
          "icon": "storm_ui_icon_abathur_symbiote.png",
          "shortTooltip": "Symbiote two targets",
          "fullTooltip": "Symbiote creates an additional Symbiote on a nearby allied Hero.  This Symbiote mimics the commands of the first, but does half damage and shielding.",
          "sort": 3
        },
        {
          "nameId": "AbathurMasteryLocustMaster",
          "name": "Locust Nest",
          "shortTooltipId": "AbathurLocustMasterHotbar",
          "fullTooltipId": "AbathurLocustMasterHotbar",
          "icon": "storm_ui_icon_abathur_locustnest.png",
          "cooldown": {
            "value": 45.0
          },
          "shortTooltip": "Create Locust Nests",
          "fullTooltip": "Activate to create a nest that periodically spawns Locusts. Only one Locust Nest can be active at a time.",
          "sort": 4
        }
      ]
    },
    "HeroUnits": [
      {
        "AbathurSymbiote": {
          "name": "Symbiote",
          "cUnitId": "AbathurSymbiote",
          "sight": 12.0,
          "speed": 4.3984,
          "type": "Ranged",
          "energy": {
            "energyAmount": 500.0,
            "type": "Mana",
            "energyRegenRate": 3.0
          },
          "abilities": {
            "basic": [
              {
                "nameId": "AbathurSymbioteStab",
                "name": "Stab",
                "shortTooltipId": "AbathurSymbioteStab",
                "fullTooltipId": "AbathurSymbioteStab",
                "icon": "storm_ui_icon_abathur_stab.png",
                "cooldown": {
                  "value": 3.0,
                  "recast": 1.0
                },
                "charges": {
                  "countMax": 2,
                  "countUse": 1,
                  "countStart": 2
                },
                "shortTooltip": "Shoots a spike that deals damage to the first enemy it contacts.",
                "fullTooltip": "Shoots a spike towards target area that deals <c val=\"#TooltipNumbers\">119~~0.04~~</c> damage to the first enemy it contacts."
              },
              {
                "nameId": "AbathurSymbioteSpikeBurst",
                "name": "Spike Burst",
                "shortTooltipId": "AbathurSymbioteSpikeBurst",
                "fullTooltipId": "AbathurSymbioteSpikeBurst",
                "icon": "storm_ui_icon_abathur_spikeburst.png",
                "cooldown": {
                  "value": 6.0
                },
                "shortTooltip": "Damage nearby enemies",
                "fullTooltip": "Deals <c val=\"#TooltipNumbers\">120~~0.04~~</c> damage to nearby enemies."
              },
              {
                "nameId": "AbathurSymbioteCarapace",
                "name": "Carapace",
                "shortTooltipId": "AbathurSymbioteCarapace",
                "fullTooltipId": "AbathurSymbioteCarapace",
                "icon": "storm_ui_icon_abathur_carapace.png",
                "cooldown": {
                  "value": 12.0
                },
                "fullTooltip": "Shields the assisted ally for <c val=\"#TooltipNumbers\">157~~0.04~~</c>. Lasts for <c val=\"#TooltipNumbers\">8</c> seconds."
              }
            ]
          }
        }
      }
    ]
  },
```