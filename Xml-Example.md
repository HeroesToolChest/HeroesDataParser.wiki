Replay version: 2.35.0.66488
```
<Abathur name="Abathur" cHeroId="Abathur" cUnitId="HeroAbathur" attributeId="Abat" difficulty="VeryHard" franchise="Starcraft" gender="Neutral" innerRadius="0.75" radius="0.75" releaseDate="2014-03-13" sight="12" speed="4.3984" type="Melee" rarity="Legendary">
    <Description>A unique Hero that can manipulate the battle from anywhere on the map.</Description>
    <Portraits>
      <HeroSelect>storm_ui_ingame_heroselect_btn_infestor.png</HeroSelect>
      <Loaderboard>storm_ui_ingame_hero_leaderboard_abathur.png</Loaderboard>
      <Loading>storm_ui_ingame_hero_loadingscreen_abathur.png</Loading>
      <PartyFrame>storm_ui_ingame_partypanel_btn_abathur.png</PartyFrame>
      <Target>ui_targetportrait_hero_abathur.png</Target>
    </Portraits>
    <Life>
      <LifeAmount scale="0.04">685</LifeAmount>
      <LifeRegenRate scale="0.04">1.4257</LifeRegenRate>
    </Life>
    <Roles>
      <Role>Specialist</Role>
    </Roles>
    <Ratings complexity="9" damage="3" survivability="1" utility="7" />
    <Weapons>
      <HeroAbathur range="1" period="0.7">
        <Damage scale="0.04">26</Damage>
      </HeroAbathur>
    </Weapons>
    <Abilities>
      <Basic>
        <AbathurSymbiote name="Symbiote" shortTooltipId="AbathurSymbiote" fullTooltipId="AbathurSymbiote">
          <Icon>storm_ui_icon_abathur_symbiote.png</Icon>
          <Cooldown>4</Cooldown>
          <ShortTooltip>Assist an ally and gain new abilities</ShortTooltip>
          <FullTooltip>Spawn and attach a Symbiote to a target ally or Structure. While active, Abathur controls the Symbiote, gaining access to new Abilities. The Symbiote is able to gain XP from nearby enemy deaths.</FullTooltip>
        </AbathurSymbiote>
        <AbathurToxicNest name="Toxic Nest" shortTooltipId="AbathurToxicNest" fullTooltipId="AbathurToxicNest">
          <Icon>storm_ui_icon_abathur_toxicnest.png</Icon>
          <Cooldown recast="0.0625">10</Cooldown>
          <Charges consume="1" initial="3">3</Charges>
          <ShortTooltip>Spawn a mine</ShortTooltip>
          <FullTooltip>Spawn a mine that becomes active after a short time. Deals &lt;c val="#TooltipNumbers"&gt;153~~0.04~~&lt;/c&gt; damage and reveals the enemy for &lt;c val="#TooltipNumbers"&gt;4&lt;/c&gt; seconds. Lasts &lt;c val="#TooltipNumbers"&gt;90&lt;/c&gt; seconds.&lt;n/&gt;&lt;n/&gt;Stores up to &lt;c val="#TooltipNumbers"&gt;3&lt;/c&gt; charges.</FullTooltip>
        </AbathurToxicNest>
      </Basic>
      <Heroic>
        <AbathurUltimateEvolution name="Ultimate Evolution" shortTooltipId="AbathurUltimateEvolution" fullTooltipId="AbathurUltimateEvolution">
          <Icon>storm_ui_icon_abathur_ultimateevolution.png</Icon>
          <Cooldown>70</Cooldown>
          <ShortTooltip>Clone target allied Hero and control it</ShortTooltip>
          <FullTooltip>Clone target allied Hero and control it for &lt;c val="#TooltipNumbers"&gt;20&lt;/c&gt; seconds. Abathur has perfected the clone, granting it &lt;c val="#TooltipNumbers"&gt;20%&lt;/c&gt; Spell Power, &lt;c val="#TooltipNumbers"&gt;20%&lt;/c&gt; bonus Attack Damage, and &lt;c val="#TooltipNumbers"&gt;10%&lt;/c&gt; bonus Movement Speed. Cannot use their Heroic Ability.</FullTooltip>
        </AbathurUltimateEvolution>
        <AbathurEvolveMonstrosity name="Evolve Monstrosity" shortTooltipId="AbathurEvolveMonstrosityHotbar" fullTooltipId="AbathurEvolveMonstrosityHotbar">
          <Icon>storm_ui_icon_abathur_evolvemonstrosity.png</Icon>
          <Cooldown>90</Cooldown>
          <ShortTooltip>Minion or Locust becomes a powerful Monstrosity</ShortTooltip>
          <FullTooltip>Turn an allied Minion or Locust into a Monstrosity. When enemy Minions near the Monstrosity die, it gains &lt;c val="#TooltipNumbers"&gt;5%&lt;/c&gt; Health and &lt;c val="#TooltipNumbers"&gt;5%&lt;/c&gt; Basic Attack damage, stacking up to &lt;c val="#TooltipNumbers"&gt;40&lt;/c&gt; times.  The Monstrosity takes &lt;c val="#TooltipNumbers"&gt;50%&lt;/c&gt; less damage from non-Heroic enemies.&lt;n/&gt;&lt;n/&gt;Using Symbiote on the Monstrosity allows Abathur to control it, in addition to Symbiote's normal benefits.  This Ability can be reactivated to automatically cast Symbiote on his Monstrosity.</FullTooltip>
        </AbathurEvolveMonstrosity>
      </Heroic>
      <Trait>
        <AbathurSpawnLocusts name="Locust Strain" shortTooltipId="AbathurLocustStrain" fullTooltipId="AbathurLocustStrain">
          <Icon>storm_ui_icon_abathur_spawnlocust.png</Icon>
          <Cooldown>15</Cooldown>
          <ShortTooltip>Spawn locusts that attack down the nearest lane</ShortTooltip>
          <FullTooltip>Spawns a Locust to attack down the nearest lane every &lt;c val="#TooltipNumbers"&gt;15&lt;/c&gt; seconds. Locusts last for &lt;c val="#TooltipNumbers"&gt;25&lt;/c&gt; seconds, have &lt;c val="#TooltipNumbers"&gt;316~~0.04~~&lt;/c&gt; health and deal &lt;c val="#TooltipNumbers"&gt;34~~0.04~~&lt;/c&gt; damage with each Basic Attack.</FullTooltip>
        </AbathurSpawnLocusts>
      </Trait>
      <Mount>
        <AbathurDeepTunnel name="Deep Tunnel" shortTooltipId="AbathurDeepTunnel" fullTooltipId="AbathurDeepTunnel">
          <Icon>storm_ui_icon_Abathur_Mount.png</Icon>
          <Cooldown>30</Cooldown>
          <ShortTooltip>Tunnel to a location.</ShortTooltip>
          <FullTooltip>Quickly tunnel to a visible location</FullTooltip>
        </AbathurDeepTunnel>
      </Mount>
    </Abilities>
    <Talents>
      <Level1>
        <AbathurMasteryPressurizedGlands name="Pressurized Glands" shortTooltipId="AbathurSymbiotePressurizedGlandsTalent" fullTooltipId="AbathurSymbiotePressurizedGlandsTalent" sort="1">
          <Icon>storm_ui_icon_abathur_spikeburst.png</Icon>
          <ShortTooltip>Increases Spike Burst range and decreases cooldown</ShortTooltip>
          <FullTooltip>Increases the range of Symbiote's Spike Burst by &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt; and decreases the cooldown by &lt;c val="#TooltipNumbers"&gt;1&lt;/c&gt; second.</FullTooltip>
        </AbathurMasteryPressurizedGlands>
        <AbathurCombatStyleSurvivalInstincts name="Survival Instincts" shortTooltipId="AbathurLocustStrainSurvivalInstinctsTalent" fullTooltipId="AbathurLocustStrainSurvivalInstinctsTalent" sort="2">
          <Icon>storm_ui_icon_abathur_spawnlocust.png</Icon>
          <ShortTooltip>Increases Locust Health and duration</ShortTooltip>
          <FullTooltip>Increases Locust's Health by &lt;c val="#TooltipNumbers"&gt;40%&lt;/c&gt; and duration by &lt;c val="#TooltipNumbers"&gt;40%&lt;/c&gt;.</FullTooltip>
        </AbathurCombatStyleSurvivalInstincts>
        <AbathurMasteryRegenerativeMicrobes name="Regenerative Microbes" shortTooltipId="AbathurSymbioteRegenerativeMicrobesTalent" fullTooltipId="AbathurSymbioteRegenerativeMicrobesTalent" sort="3">
          <Icon>storm_ui_icon_abathur_carapace.png</Icon>
          <ShortTooltip>Carapace heals target</ShortTooltip>
          <FullTooltip>Symbiote's Carapace heals the target for &lt;c val="#TooltipNumbers"&gt;68~~0.04~~&lt;/c&gt; Health per second over &lt;c val="#TooltipNumbers"&gt;4&lt;/c&gt; seconds.</FullTooltip>
        </AbathurMasteryRegenerativeMicrobes>
        <AbathurMasteryEnvenomedNestsToxicNest name="Envenomed Nest" shortTooltipId="AbathurToxicNestEnvenomedNestTalent" fullTooltipId="AbathurToxicNestEnvenomedNestTalent" sort="4">
          <Icon>storm_ui_icon_abathur_toxicnest.png</Icon>
          <ShortTooltip>Toxic Nests deal more damage</ShortTooltip>
          <FullTooltip>Toxic Nests deal &lt;c val="#TooltipNumbers"&gt;75%&lt;/c&gt; more damage over &lt;c val="#TooltipNumbers"&gt;3&lt;/c&gt; seconds.</FullTooltip>
        </AbathurMasteryEnvenomedNestsToxicNest>
      </Level1>
      <Level4>
        <AbathurMasteryProlificDispersal name="Prolific Dispersal" shortTooltipId="AbathurToxicNestProlificDispersalTalent" fullTooltipId="AbathurToxicNestProlificDispersalTalent" sort="1">
          <Icon>storm_ui_icon_abathur_toxicnest.png</Icon>
          <ShortTooltip>Increases Toxic Nest charges</ShortTooltip>
          <FullTooltip>Reduces the cooldown of Toxic Nest by &lt;c val="#TooltipNumbers"&gt;2&lt;/c&gt; seconds and adds &lt;c val="#TooltipNumbers"&gt;2&lt;/c&gt; additional charges.</FullTooltip>
        </AbathurMasteryProlificDispersal>
        <AbathurMasteryBallistospores name="Ballistospores" shortTooltipId="AbathurToxicNestBallistosporesTalent" fullTooltipId="AbathurToxicNestBallistosporesTalent" sort="2">
          <Icon>storm_ui_icon_abathur_toxicnest_var1.png</Icon>
          <ShortTooltip>Toxic Nests have global range and last longer</ShortTooltip>
          <FullTooltip>Increases Toxic Nest's range to global and increases duration by &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt;.</FullTooltip>
        </AbathurMasteryBallistospores>
        <AbathurSymbioteCarapaceSustainedCarapace name="Sustained Carapace" shortTooltipId="AbathurSymbioteCarapaceSustainedCarapaceTalent" fullTooltipId="AbathurSymbioteCarapaceSustainedCarapaceTalent" sort="3">
          <Icon>storm_ui_icon_abathur_carapace.png</Icon>
          <ShortTooltip>Increases Carapace shield and persists after Symbiote</ShortTooltip>
          <FullTooltip>Increases the Shield amount of Symbiote's Carapace by &lt;c val="#TooltipNumbers"&gt;40%&lt;/c&gt; and allows it to persist after Symbiote ends.</FullTooltip>
        </AbathurSymbioteCarapaceSustainedCarapace>
        <AbathurSymbioteAdrenalOverload name="Adrenal Overload" shortTooltipId="AbathurSymbioteAdrenalOverloadTalent" fullTooltipId="AbathurSymbioteAdrenalOverloadTalent" sort="4">
          <Icon>storm_ui_icon_abathur_symbiote.png</Icon>
          <ShortTooltip>Symbiote host gains Attack Speed</ShortTooltip>
          <FullTooltip>Heroic Symbiote hosts gain &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt; increased Attack Speed.</FullTooltip>
        </AbathurSymbioteAdrenalOverload>
      </Level4>
      <Level7>
        <AbathurMasteryNeedlespine name="Needlespine" shortTooltipId="AbathurSymbioteNeedlespineTalent" fullTooltipId="AbathurSymbioteNeedlespineTalent" sort="1">
          <Icon>storm_ui_icon_abathur_stab.png</Icon>
          <ShortTooltip>Increases Stab damage and range</ShortTooltip>
          <FullTooltip>Increases the damage and range of Symbiote's Stab by &lt;c val="#TooltipNumbers"&gt;20%&lt;/c&gt;.</FullTooltip>
        </AbathurMasteryNeedlespine>
        <AbathurMasteryVileNestsToxicNest name="Vile Nest" shortTooltipId="AbathurToxicNestVileNestTalent" fullTooltipId="AbathurToxicNestVileNestTalent" sort="2">
          <Icon>storm_ui_icon_abathur_toxicnest.png</Icon>
          <ShortTooltip>Toxic Nests slow Move Speed</ShortTooltip>
          <FullTooltip>Toxic Nests slow enemy Movement Speed by &lt;c val="#TooltipNumbers"&gt;40%&lt;/c&gt; for &lt;c val="#TooltipNumbers"&gt;2.5&lt;/c&gt; seconds.</FullTooltip>
        </AbathurMasteryVileNestsToxicNest>
        <AbathurSymbioteCarapaceNetworkedCarapace name="Networked Carapace" shortTooltipId="AbathurSymbioteCarapaceNetworkedCarapaceTalent" fullTooltipId="AbathurSymbioteCarapaceNetworkedCarapaceTalent" sort="3">
          <Icon>storm_ui_icon_abathur_carapace.png</Icon>
          <ShortTooltip>Carapace shields all nearby allies</ShortTooltip>
          <FullTooltip>Using Symbiote's Carapace also applies an untalented Carapace Shield to all nearby allied Heroes, Minions, and Mercenaries.</FullTooltip>
        </AbathurSymbioteCarapaceNetworkedCarapace>
        <GenericTalentCalldownMULE name="Calldown: MULE" shortTooltipId="GenericCalldownMule" fullTooltipId="GenericCalldownMule" sort="4">
          <Icon>storm_ui_icon_talent_mule.png</Icon>
          <Cooldown>60</Cooldown>
          <ShortTooltip>Activate to heal Structures</ShortTooltip>
          <FullTooltip>Activate to calldown a Mule that repairs Structures, one at a time, near target point for &lt;c val="#TooltipNumbers"&gt;40&lt;/c&gt; seconds, healing for &lt;c val="#TooltipNumbers"&gt;100&lt;/c&gt; Health every &lt;c val="#TooltipNumbers"&gt;1&lt;/c&gt; second. </FullTooltip>
        </GenericTalentCalldownMULE>
      </Level7>
      <Level10>
        <AbathurHeroicAbilityUltimateEvolution name="Ultimate Evolution" shortTooltipId="AbathurUltimateEvolution" fullTooltipId="AbathurUltimateEvolution" sort="1">
          <Icon>storm_ui_icon_abathur_ultimateevolution.png</Icon>
          <Cooldown>70</Cooldown>
          <ShortTooltip>Clone target allied Hero and control it</ShortTooltip>
          <FullTooltip>Clone target allied Hero and control it for &lt;c val="#TooltipNumbers"&gt;20&lt;/c&gt; seconds. Abathur has perfected the clone, granting it &lt;c val="#TooltipNumbers"&gt;20%&lt;/c&gt; Spell Power, &lt;c val="#TooltipNumbers"&gt;20%&lt;/c&gt; bonus Attack Damage, and &lt;c val="#TooltipNumbers"&gt;10%&lt;/c&gt; bonus Movement Speed. Cannot use their Heroic Ability.</FullTooltip>
        </AbathurHeroicAbilityUltimateEvolution>
        <AbathurHeroicAbilityEvolveMonstrosity name="Evolve Monstrosity" shortTooltipId="AbathurEvolveMonstrosityHotbar" fullTooltipId="AbathurEvolveMonstrosityHotbar" sort="2">
          <Icon>storm_ui_icon_abathur_evolvemonstrosity.png</Icon>
          <Cooldown>90</Cooldown>
          <ShortTooltip>Minion or Locust becomes a powerful Monstrosity</ShortTooltip>
          <FullTooltip>Turn an allied Minion or Locust into a Monstrosity. When enemy Minions near the Monstrosity die, it gains &lt;c val="#TooltipNumbers"&gt;5%&lt;/c&gt; Health and &lt;c val="#TooltipNumbers"&gt;5%&lt;/c&gt; Basic Attack damage, stacking up to &lt;c val="#TooltipNumbers"&gt;40&lt;/c&gt; times.  The Monstrosity takes &lt;c val="#TooltipNumbers"&gt;50%&lt;/c&gt; less damage from non-Heroic enemies.&lt;n/&gt;&lt;n/&gt;Using Symbiote on the Monstrosity allows Abathur to control it, in addition to Symbiote's normal benefits.  This Ability can be reactivated to automatically cast Symbiote on his Monstrosity.</FullTooltip>
        </AbathurHeroicAbilityEvolveMonstrosity>
      </Level10>
      <Level13>
        <AbathurCombatStyleAssaultStrain name="Assault Strain" shortTooltipId="AbathurLocustStrainAssaultStrainTalent" fullTooltipId="AbathurLocustStrainAssaultStrainTalent" sort="1">
          <Icon>storm_ui_icon_abathur_spawnlocust.png</Icon>
          <ShortTooltip>Locusts cleave and explode</ShortTooltip>
          <FullTooltip>Locust Basic Attacks cleave for &lt;c val="#TooltipNumbers"&gt;50%&lt;/c&gt; damage, and explode on death for &lt;c val="#TooltipNumbers"&gt;102~~0.04~~&lt;/c&gt; damage.</FullTooltip>
        </AbathurCombatStyleAssaultStrain>
        <AbathurCombatStyleBombardStrain name="Bombard Strain" shortTooltipId="AbathurLocustStrainBombardStrainTalent" fullTooltipId="AbathurLocustStrainBombardStrainTalent" sort="2">
          <Icon>storm_ui_icon_abathur_spawnlocust_var1.png</Icon>
          <ShortTooltip>Locusts gain a ranged attack</ShortTooltip>
          <FullTooltip>Locust's Basic Attacks become a long-range siege attack that deal &lt;c val="#TooltipNumbers"&gt;70%&lt;/c&gt; more damage.</FullTooltip>
        </AbathurCombatStyleBombardStrain>
        <AbathurMasterySpatialEfficiency name="Spatial Efficiency" shortTooltipId="AbathurSymbioteSpatialEfficiencyTalent" fullTooltipId="AbathurSymbioteSpatialEfficiencyTalent" sort="3">
          <Icon>storm_ui_icon_abathur_stab.png</Icon>
          <ShortTooltip>Stab gains an additional charge</ShortTooltip>
          <FullTooltip>Symbiote's Stab gains &lt;c val="#TooltipNumbers"&gt;1&lt;/c&gt; additional charge and its Cooldown is reduced by &lt;c val="#TooltipNumbers"&gt;.5&lt;/c&gt; seconds.</FullTooltip>
        </AbathurMasterySpatialEfficiency>
        <AbathurSymbioteSpikeBurstSomaTransference name="Soma Transference" shortTooltipId="AbathurSymbioteSpikeBurstSomaTransferenceTalent" fullTooltipId="AbathurSymbioteSpikeBurstSomaTransferenceTalent" sort="4">
          <Icon>storm_ui_icon_abathur_spikeburst.png</Icon>
          <ShortTooltip>Spike Burst heals for each Hero hit</ShortTooltip>
          <FullTooltip>Symbiote's Spike Burst heals the host for &lt;c val="#TooltipNumbers"&gt;64~~0.04~~&lt;/c&gt; Health per enemy Hero hit.</FullTooltip>
        </AbathurSymbioteSpikeBurstSomaTransference>
      </Level13>
      <Level16>
        <AbathurMasteryEnvenomedSpikes name="Envenomed Spikes" shortTooltipId="AbathurSymbioteEnvenomedSpikesTalent" fullTooltipId="AbathurSymbioteEnvenomedSpikesTalent" sort="1">
          <Icon>storm_ui_icon_abathur_spikeburst.png</Icon>
          <ShortTooltip>Spike Burst slows Move Speed</ShortTooltip>
          <FullTooltip>Abathur's Symbiote's Spike Burst also slows enemy Movement Speed by &lt;c val="#TooltipNumbers"&gt;40%&lt;/c&gt; for &lt;c val="#TooltipNumbers"&gt;2&lt;/c&gt; seconds.</FullTooltip>
        </AbathurMasteryEnvenomedSpikes>
        <AbathurMasteryAdrenalineBoost name="Adrenaline Boost" shortTooltipId="AbathurSymbioteAdrenalineBoostTalent" fullTooltipId="AbathurSymbioteAdrenalineBoostTalent" sort="2">
          <Icon>storm_ui_icon_abathur_carapace.png</Icon>
          <ShortTooltip>Carapace increases Move Speed</ShortTooltip>
          <FullTooltip>Symbiote's Carapace increases the Movement Speed of the target by &lt;c val="#TooltipNumbers"&gt;40%&lt;/c&gt; for &lt;c val="#TooltipNumbers"&gt;3.5&lt;/c&gt; seconds.</FullTooltip>
        </AbathurMasteryAdrenalineBoost>
        <AbathurCombatStyleLocustBrood name="Locust Brood" shortTooltipId="AbathurLocustSwarm" fullTooltipId="AbathurLocustSwarm" sort="3">
          <Icon>storm_ui_icon_abathur_spawnlocust.png</Icon>
          <Cooldown>45</Cooldown>
          <ShortTooltip>Spawn a group of Locusts</ShortTooltip>
          <FullTooltip>Activate to spawn &lt;c val="#TooltipNumbers"&gt;3&lt;/c&gt; Locusts at a nearby location.</FullTooltip>
        </AbathurCombatStyleLocustBrood>
        <AbathurVolatileMutation name="Volatile Mutation" shortTooltipId="AbathurVolatileMutationTalent" fullTooltipId="AbathurVolatileMutationTalent" sort="4">
          <Icon>storm_ui_icon_abathur_volatilemutation.png</Icon>
          <ShortTooltip>Heroic summons radiate damage</ShortTooltip>
          <FullTooltip>Ultimate Evolution clones and Monstrosities deal &lt;c val="#TooltipNumbers"&gt;137~~0.04~~&lt;/c&gt; damage to nearby enemies every &lt;c val="#TooltipNumbers"&gt;3&lt;/c&gt; seconds and when they die.</FullTooltip>
        </AbathurVolatileMutation>
      </Level16>
      <Level20>
        <AbathurUltimateEvolutionEvolutionaryLink name="Evolutionary Link" shortTooltipId="AbathurUltimateEvolutionEvolutionaryLinkTalent" fullTooltipId="AbathurUltimateEvolutionEvolutionaryLinkTalent" sort="1">
          <Icon>storm_ui_icon_abathur_ultimateevolution.png</Icon>
          <ShortTooltip>Ultimate Evolution target gets a Shield</ShortTooltip>
          <FullTooltip>As long as the Ultimate Evolution is alive, the original target of the clone gains a Shield equal to &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt; of their maximum Health.  Refreshes every &lt;c val="#TooltipNumbers"&gt;5&lt;/c&gt; seconds.</FullTooltip>
        </AbathurUltimateEvolutionEvolutionaryLink>
        <AbathurMasteryEvolutionComplete name="Evolution Complete" shortTooltipId="AbathurMonstrosityEvolutionCompleteTalent" fullTooltipId="AbathurMonstrosityEvolutionCompleteTalent" sort="2">
          <Icon>storm_ui_icon_abathur_evolvemonstrosity.png</Icon>
          <ShortTooltip>Monstrosity gains Deep Tunnel</ShortTooltip>
          <FullTooltip>Monstrosity gains the ability to Deep Tunnel to any visible location once every &lt;c val="#TooltipNumbers"&gt;25&lt;/c&gt; seconds.</FullTooltip>
        </AbathurMasteryEvolutionComplete>
        <AbathurSymbioteHivemind name="Hivemind" shortTooltipId="AbathurSymbioteHivemindTalent" fullTooltipId="AbathurSymbioteHivemindTalent" sort="3">
          <Icon>storm_ui_icon_abathur_symbiote.png</Icon>
          <ShortTooltip>Symbiote two targets</ShortTooltip>
          <FullTooltip>Symbiote creates an additional Symbiote on a nearby allied Hero.  This Symbiote mimics the commands of the first, but does half damage and shielding.</FullTooltip>
        </AbathurSymbioteHivemind>
        <AbathurMasteryLocustMaster name="Locust Nest" shortTooltipId="AbathurLocustMasterHotbar" fullTooltipId="AbathurLocustMasterHotbar" sort="4">
          <Icon>storm_ui_icon_abathur_locustnest.png</Icon>
          <Cooldown>45</Cooldown>
          <ShortTooltip>Create Locust Nests</ShortTooltip>
          <FullTooltip>Activate to create a nest that periodically spawns Locusts. Only one Locust Nest can be active at a time.</FullTooltip>
        </AbathurMasteryLocustMaster>
      </Level20>
    </Talents>
    <HeroUnits>
      <AbathurSymbiote>
        <AbathurSymbiote name="Symbiote" cUnitId="AbathurSymbiote" sight="12" speed="4.3984" type="Ranged">
          <Energy>
            <EnergyAmount type="Mana">500</EnergyAmount>
            <EnergyRegenRate>3</EnergyRegenRate>
          </Energy>
          <Abilities>
            <Basic>
              <AbathurSymbioteStab name="Stab" shortTooltipId="AbathurSymbioteStab" fullTooltipId="AbathurSymbioteStab">
                <Icon>storm_ui_icon_abathur_stab.png</Icon>
                <Cooldown recast="1">3</Cooldown>
                <Charges consume="1" initial="2">2</Charges>
                <ShortTooltip>Shoots a spike that deals damage to the first enemy it contacts.</ShortTooltip>
                <FullTooltip>Shoots a spike towards target area that deals &lt;c val="#TooltipNumbers"&gt;119~~0.04~~&lt;/c&gt; damage to the first enemy it contacts.</FullTooltip>
              </AbathurSymbioteStab>
              <AbathurSymbioteSpikeBurst name="Spike Burst" shortTooltipId="AbathurSymbioteSpikeBurst" fullTooltipId="AbathurSymbioteSpikeBurst">
                <Icon>storm_ui_icon_abathur_spikeburst.png</Icon>
                <Cooldown>6</Cooldown>
                <ShortTooltip>Damage nearby enemies</ShortTooltip>
                <FullTooltip>Deals &lt;c val="#TooltipNumbers"&gt;120~~0.04~~&lt;/c&gt; damage to nearby enemies.</FullTooltip>
              </AbathurSymbioteSpikeBurst>
              <AbathurSymbioteCarapace name="Carapace" shortTooltipId="AbathurSymbioteCarapace" fullTooltipId="AbathurSymbioteCarapace">
                <Icon>storm_ui_icon_abathur_carapace.png</Icon>
                <Cooldown>12</Cooldown>
                <FullTooltip>Shields the assisted ally for &lt;c val="#TooltipNumbers"&gt;157~~0.04~~&lt;/c&gt;. Lasts for &lt;c val="#TooltipNumbers"&gt;8&lt;/c&gt; seconds.</FullTooltip>
              </AbathurSymbioteCarapace>
            </Basic>
          </Abilities>
        </AbathurSymbiote>
      </AbathurSymbiote>
    </HeroUnits>
  </Abathur>
```