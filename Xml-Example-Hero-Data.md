Game version: 2.53.0.83086
```
<Heroes>
  <Abathur name="Abathur" unitId="HeroAbathur" hyperlinkId="Abathur" attributeId="Abat" difficulty="Very Hard" franchise="Starcraft" gender="Neutral" title="Evolution Master" innerRadius="0.75" radius="0.75" releaseDate="2014-03-13" sight="12" speed="4.8398" type="Melee" rarity="Legendary" scalingLinkId="HeroDummyVeterancy">
    <SearchText>Abathur Zerg Swarm HotS Heart of the Swarm StarCraft II 2 SC2 Star2 Starcraft2 SC slug</SearchText>
    <Description>A unique Hero that can manipulate the battle from anywhere on the map.</Description>
    <InfoText>Abathur, the Evolution Master of Kerrigan's Swarm, works ceaselessly to improve the zerg from the genetic level up. His hate for chaos and imperfection almost rivals his hatred of pronouns.</InfoText>
    <Descriptors>
      <Descriptor>Ganker</Descriptor>
      <Descriptor>Helper</Descriptor>
      <Descriptor>InstantTraveler</Descriptor>
      <Descriptor>RoleSpecialist</Descriptor>
      <Descriptor>TowerPusher</Descriptor>
      <Descriptor>WaveClearer</Descriptor>
    </Descriptors>
    <Units>
      <Unit>AbathurEvolvedMonstrosity</Unit>
      <Unit>AbathurLocustAssaultStrain</Unit>
      <Unit>AbathurLocustBombardStrain</Unit>
      <Unit>AbathurLocustNormal</Unit>
      <Unit>AbathurToxicNest</Unit>
    </Units>
    <Portraits>
      <HeroSelect>storm_ui_ingame_heroselect_btn_infestor.png</HeroSelect>
      <Leaderboard>storm_ui_ingame_hero_leaderboard_abathur.png</Leaderboard>
      <Loading>storm_ui_ingame_hero_loadingscreen_abathur.png</Loading>
      <PartyFrame>storm_ui_ingame_partypanel_btn_abathur.png</PartyFrame>
      <Target>ui_targetportrait_hero_abathur.png</Target>
      <DraftScreen>storm_ui_glues_draft_portrait_abathur.png</DraftScreen>
      <PartyFrames>
        <PartyFrame>storm_ui_ingame_partyframe_abathur.png</PartyFrame>
      </PartyFrames>
      <Minimap>storm_ui_minimapicon_heros_infestor.png</Minimap>
      <TargetInfo>storm_ui_ingame_partyframe_abathur.png</TargetInfo>
    </Portraits>
    <Life>
      <Amount scale="0.04" type="Health">685</Amount>
      <RegenRate scale="0.04">1.4257</RegenRate>
    </Life>
    <Roles>
      <Role>Specialist</Role>
    </Roles>
    <ExpandedRole>Support</ExpandedRole>
    <Ratings complexity="9" damage="3" survivability="1" utility="7" />
    <Weapons>
      <HeroAbathur range="1" period="0.7">
        <Damage scale="0.04">26</Damage>
      </HeroAbathur>
    </Weapons>
    <Skins>
      <Skin>AbathurUltimate</Skin>
      <Skin>AbathurPajamathur</Skin>
      <Skin>AbathurSkelethur</Skin>
      <Skin>AbathurMecha</Skin>
    </Skins>
    <VariationSkins>
      <VariationSkin>AbathurBone</VariationSkin>
      <VariationSkin>AbathurChar</VariationSkin>
      <VariationSkin>AbathurBaseVar3</VariationSkin>
    </VariationSkins>
    <VoiceLines>
      <VoiceLine>AbathurBase_VoiceLine01</VoiceLine>
      <VoiceLine>AbathurBase_VoiceLine02</VoiceLine>
      <VoiceLine>AbathurBase_VoiceLine03</VoiceLine>
      <VoiceLine>AbathurBase_VoiceLine04</VoiceLine>
      <VoiceLine>AbathurBase_VoiceLine05</VoiceLine>
    </VoiceLines>
    <Abilities>
      <Basic>
        <AbathurSymbiote buttonId="AbathurSymbiote" name="Symbiote" abilityType="Q">
          <Icon>storm_ui_icon_abathur_symbiote.png</Icon>
          <CooldownTooltip>Cooldown: 4 seconds</CooldownTooltip>
          <ShortTooltip>Assist an ally and gain new abilities</ShortTooltip>
          <FullTooltip>Spawn and attach a Symbiote to a target ally or Structure. While active, Abathur controls the Symbiote, gaining access to new Abilities. The Symbiote is able to gain XP from nearby enemy deaths.</FullTooltip>
        </AbathurSymbiote>
        <AbathurToxicNest buttonId="AbathurToxicNest" name="Toxic Nest" abilityType="W">
          <Icon>storm_ui_icon_abathur_toxicnest.png</Icon>
          <Charges consume="1" initial="3" recastCooldown="0.0625">3</Charges>
          <CooldownTooltip>Charge Cooldown: 10 seconds</CooldownTooltip>
          <ShortTooltip>Spawn a mine</ShortTooltip>
          <FullTooltip>Spawn a mine that becomes active after a short time. Deals &lt;c val="bfd4fd"&gt;153~~0.04~~&lt;/c&gt; damage and reveals the enemy for &lt;c val="bfd4fd"&gt;4&lt;/c&gt; seconds. Lasts &lt;c val="bfd4fd"&gt;90&lt;/c&gt; seconds.&lt;n/&gt;&lt;n/&gt;Stores up to &lt;c val="bfd4fd"&gt;3&lt;/c&gt; charges.</FullTooltip>
        </AbathurToxicNest>
      </Basic>
      <Heroic>
        <AbathurEvolveMonstrosity buttonId="AbathurEvolveMonstrosityHotbar" name="Evolve Monstrosity" abilityType="Heroic">
          <Icon>storm_ui_icon_abathur_evolvemonstrosity.png</Icon>
          <CooldownTooltip>Cooldown: 90 seconds</CooldownTooltip>
          <ShortTooltip>Minion or Locust becomes a powerful Monstrosity</ShortTooltip>
          <FullTooltip>Turn an allied Minion or Locust into a Monstrosity. When enemy Minions near the Monstrosity die, it gains &lt;c val="bfd4fd"&gt;2%&lt;/c&gt; Health and &lt;c val="bfd4fd"&gt;2%&lt;/c&gt; Basic Attack damage, stacking up to &lt;c val="bfd4fd"&gt;40&lt;/c&gt; times.  The Monstrosity can be healed by Carapace and has the ability to Burrow to a visible location every &lt;c val="bfd4fd"&gt;80&lt;/c&gt; seconds.&lt;n/&gt;&lt;n/&gt;Using Symbiote on the Monstrosity allows Abathur to control it, in addition to Symbiote's normal benefits.  This Ability can be reactivated to automatically cast Symbiote on his Monstrosity.</FullTooltip>
        </AbathurEvolveMonstrosity>
        <AbathurUltimateEvolution buttonId="AbathurUltimateEvolution" name="Ultimate Evolution" abilityType="Heroic">
          <Icon>storm_ui_icon_abathur_ultimateevolution.png</Icon>
          <CooldownTooltip>Cooldown: 70 seconds</CooldownTooltip>
          <ShortTooltip>Clone target allied Hero and control it</ShortTooltip>
          <FullTooltip>Clone target allied Hero and control it for &lt;c val="bfd4fd"&gt;20&lt;/c&gt; seconds. Abathur has perfected the clone, granting it &lt;c val="bfd4fd"&gt;20%&lt;/c&gt; Spell Power, &lt;c val="bfd4fd"&gt;20%&lt;/c&gt; bonus Attack Damage, and &lt;c val="bfd4fd"&gt;10%&lt;/c&gt; bonus Movement Speed. Cannot use their Heroic Ability.</FullTooltip>
        </AbathurUltimateEvolution>
      </Heroic>
      <Trait>
        <AbathurSpawnLocusts buttonId="AbathurLocustStrain" name="Locust Strain" abilityType="Trait" isActive="false">
          <Icon>storm_ui_icon_abathur_spawnlocust.png</Icon>
          <CooldownTooltip>Cooldown: 15 seconds</CooldownTooltip>
          <ShortTooltip>Spawn locusts that attack down the nearest lane</ShortTooltip>
          <FullTooltip>Spawns a Locust to attack down the nearest lane every &lt;c val="bfd4fd"&gt;15&lt;/c&gt; seconds. Locusts last for &lt;c val="bfd4fd"&gt;16&lt;/c&gt; seconds, have &lt;c val="bfd4fd"&gt;350~~0.04~~&lt;/c&gt; health and deal &lt;c val="bfd4fd"&gt;46~~0.04~~&lt;/c&gt; damage with each Basic Attack, dealing &lt;c val="bfd4fd"&gt;25%&lt;/c&gt; bonus damage to enemy Structures.</FullTooltip>
        </AbathurSpawnLocusts>
      </Trait>
      <Mount>
        <AbathurDeepTunnel buttonId="AbathurDeepTunnel" name="Deep Tunnel" abilityType="Z">
          <Icon>storm_ui_icon_abathur_mount.png</Icon>
          <CooldownTooltip>Cooldown: 30 seconds</CooldownTooltip>
          <ShortTooltip>Tunnel to a location.</ShortTooltip>
          <FullTooltip>Quickly tunnel to a visible location</FullTooltip>
        </AbathurDeepTunnel>
      </Mount>
      <Hearth>
        <Hearthstone buttonId="HearthstoneNoMana" name="Hearthstone" abilityType="B">
          <Icon>storm_ui_icon_miscrune_1.png</Icon>
          <FullTooltip>After Channeling for &lt;c val="bfd4fd"&gt;6&lt;/c&gt; seconds, teleport back to the Hall of Storms, instantly restoring &lt;c val="bfd4fd"&gt;1125&lt;/c&gt; Health.</FullTooltip>
        </Hearthstone>
      </Hearth>
      <Spray>
        <LootSpray buttonId="LootSpray" name="Quick Spray Expression" abilityType="Spray">
          <Icon>storm_temp_war3_btnhealingspray.png</Icon>
          <CooldownTooltip>Cooldown: 3 seconds</CooldownTooltip>
          <FullTooltip>Express yourself to other players by marking the ground with your selected spray.</FullTooltip>
        </LootSpray>
      </Spray>
      <Voice>
        <LootYellVoiceLine buttonId="LootYellVoiceLine" name="Quick Voice Line Expression" abilityType="Voice">
          <Icon>storm_btn_d3_barbarian_threateningshout.png</Icon>
          <CooldownTooltip>Cooldown: 7 seconds</CooldownTooltip>
          <FullTooltip>Express yourself to other players by playing your selected Voice Line.</FullTooltip>
        </LootYellVoiceLine>
      </Voice>
    </Abilities>
    <SubAbilities>
      <AbathurEvolveMonstrosity_x007C_AbathurEvolveMonstrosityHotbar_x007C_Heroic>
        <Heroic>
          <AbathurEvolveMonstrosityActiveSymbiote buttonId="EvolveMonstrosityActiveHotbar" name="Evolve Monstrosity Active" abilityType="Heroic">
            <Icon>storm_ui_icon_abathur_evolvemonstrosity.png</Icon>
            <CooldownTooltip>Cooldown: 4 seconds</CooldownTooltip>
            <FullTooltip>Activate to cast Symbiote on Abathur's Monstrosity.</FullTooltip>
          </AbathurEvolveMonstrosityActiveSymbiote>
        </Heroic>
      </AbathurEvolveMonstrosity_x007C_AbathurEvolveMonstrosityHotbar_x007C_Heroic>
    </SubAbilities>
    <Talents>
      <Level1>
        <AbathurMasteryPressurizedGlands buttonId="AbathurSymbiotePressurizedGlandsTalent" name="Pressurized Glands" abilityType="W" sort="1">
          <Icon>storm_ui_icon_abathur_spikeburst.png</Icon>
          <ShortTooltip>Increases Spike Burst range and decreases cooldown</ShortTooltip>
          <FullTooltip>Increases the range of Symbiote's Spike Burst by &lt;c val="bfd4fd"&gt;25%&lt;/c&gt; and decreases the cooldown by &lt;c val="bfd4fd"&gt;1&lt;/c&gt; second.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSymbiote</AbilityTalentLinkId>
            <AbilityTalentLinkId>AbathurSymbioteSpikeBurst</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurMasteryPressurizedGlands>
        <AbathurMasteryEnvenomedNestsToxicNest buttonId="AbathurToxicNestEnvenomedNestTalent" name="Envenomed Nest" abilityType="W" sort="2">
          <Icon>storm_ui_icon_abathur_toxicnest.png</Icon>
          <Charges consume="1" initial="3" recastCooldown="0.0625">3</Charges>
          <ShortTooltip>Toxic Nests deal more damage, reduce Armor</ShortTooltip>
          <FullTooltip>Toxic Nests deal &lt;c val="bfd4fd"&gt;75%&lt;/c&gt; more damage over &lt;c val="bfd4fd"&gt;3&lt;/c&gt; seconds and reduce the Armor of enemy Heroes hit by &lt;c val="bfd4fd"&gt;10&lt;/c&gt; for &lt;c val="bfd4fd"&gt;4&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurToxicNest</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurMasteryEnvenomedNestsToxicNest>
        <AbathurReinforcedCarapace buttonId="AbathurReinforcedCarapaceTalent" name="Reinforced Carapace" abilityType="E" sort="3">
          <Icon>storm_ui_icon_abathur_carapace.png</Icon>
          <ShortTooltip>Increase Carapace Shield</ShortTooltip>
          <FullTooltip>Increase the Shield amount of Carapace by 40%.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSymbioteCarapace</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurReinforcedCarapace>
        <AbathurCombatStyleSurvivalInstincts buttonId="AbathurLocustStrainSurvivalInstinctsTalent" name="Survival Instincts" abilityType="Trait" sort="4">
          <Icon>storm_ui_icon_abathur_spawnlocust.png</Icon>
          <ShortTooltip>Increases Locust Health and damage</ShortTooltip>
          <FullTooltip>Increases Locust's Health by &lt;c val="bfd4fd"&gt;100%&lt;/c&gt; and damage by &lt;c val="bfd4fd"&gt;60%&lt;/c&gt;.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSpawnLocusts</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurCombatStyleSurvivalInstincts>
      </Level1>
      <Level4>
        <AbathurSymbioteAdrenalOverload buttonId="AbathurSymbioteAdrenalOverloadTalent" name="Adrenal Overload" abilityType="Q" sort="1">
          <Icon>storm_ui_icon_abathur_symbiote.png</Icon>
          <ShortTooltip>Symbiote host gains Attack Speed</ShortTooltip>
          <FullTooltip>Heroic Symbiote hosts gain &lt;c val="bfd4fd"&gt;25%&lt;/c&gt; increased Attack Speed.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSymbiote</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurSymbioteAdrenalOverload>
        <AbathurMasteryNeedlespine buttonId="AbathurSymbioteNeedlespineTalent" name="Needlespine" abilityType="Q" sort="2">
          <Icon>storm_ui_icon_abathur_stab.png</Icon>
          <Charges consume="1" initial="2" recastCooldown="1">2</Charges>
          <ShortTooltip>Increases Stab damage and range</ShortTooltip>
          <FullTooltip>Increases the damage and range of Symbiote's Stab by &lt;c val="bfd4fd"&gt;20%&lt;/c&gt;.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSymbiote</AbilityTalentLinkId>
            <AbilityTalentLinkId>AbathurSymbioteStab</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurMasteryNeedlespine>
        <AbathurMasteryProlificDispersal buttonId="AbathurToxicNestProlificDispersalTalent" name="Prolific Dispersal" abilityType="W" sort="3">
          <Icon>storm_ui_icon_abathur_toxicnest.png</Icon>
          <Charges consume="1" initial="3" recastCooldown="0.0625">3</Charges>
          <ShortTooltip>Increases Toxic Nest charges, duration</ShortTooltip>
          <FullTooltip>Increase the duration of Toxic Nests by &lt;c val="bfd4fd"&gt;45&lt;/c&gt; seconds, reduce its cooldown by &lt;c val="bfd4fd"&gt;2&lt;/c&gt; seconds, and add &lt;c val="bfd4fd"&gt;2&lt;/c&gt; additional charges.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurToxicNest</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurMasteryProlificDispersal>
      </Level4>
      <Level7>
        <AbathurMasteryVileNestsToxicNest buttonId="AbathurToxicNestVileNestTalent" name="Vile Nest" abilityType="W" sort="1">
          <Icon>storm_ui_icon_abathur_toxicnest.png</Icon>
          <Charges consume="1" initial="3" recastCooldown="0.0625">3</Charges>
          <ShortTooltip>Toxic Nests slow Move Speed</ShortTooltip>
          <FullTooltip>Toxic Nests Slow enemy Movement Speed by &lt;c val="bfd4fd"&gt;40%&lt;/c&gt; for &lt;c val="bfd4fd"&gt;2.5&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurToxicNest</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurMasteryVileNestsToxicNest>
        <AbathurSymbioteCarapaceNetworkedCarapace buttonId="AbathurSymbioteCarapaceNetworkedCarapaceTalent" name="Networked Carapace" abilityType="E" sort="2">
          <Icon>storm_ui_icon_abathur_carapace.png</Icon>
          <ShortTooltip>Carapace Shields all nearby allies</ShortTooltip>
          <FullTooltip>Using Symbiote's Carapace also applies an untalented Carapace Shield to all nearby allied Heroes, Minions, and Mercenaries.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSymbiote</AbilityTalentLinkId>
            <AbilityTalentLinkId>AbathurSymbioteCarapace</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurSymbioteCarapaceNetworkedCarapace>
        <GenericTalentCalldownMULE buttonId="GenericCalldownMule" name="Calldown: MULE" abilityType="Active" isActive="true" sort="3">
          <Icon>storm_ui_icon_talent_mule.png</Icon>
          <CooldownTooltip>Cooldown: 60 seconds</CooldownTooltip>
          <ShortTooltip>Activate to heal Structures</ShortTooltip>
          <FullTooltip>Activate to calldown a Mule that repairs Structures, one at a time, near target point for &lt;c val="bfd4fd"&gt;40&lt;/c&gt; seconds, healing for &lt;c val="bfd4fd"&gt;90&lt;/c&gt; Health every &lt;c val="bfd4fd"&gt;1&lt;/c&gt; second. </FullTooltip>
        </GenericTalentCalldownMULE>
      </Level7>
      <Level10>
        <AbathurHeroicAbilityUltimateEvolution buttonId="AbathurUltimateEvolution" name="Ultimate Evolution" abilityType="Heroic" isActive="true" sort="1">
          <Icon>storm_ui_icon_abathur_ultimateevolution.png</Icon>
          <CooldownTooltip>Cooldown: 70 seconds</CooldownTooltip>
          <ShortTooltip>Clone target allied Hero and control it</ShortTooltip>
          <FullTooltip>Clone target allied Hero and control it for &lt;c val="bfd4fd"&gt;20&lt;/c&gt; seconds. Abathur has perfected the clone, granting it &lt;c val="bfd4fd"&gt;20%&lt;/c&gt; Spell Power, &lt;c val="bfd4fd"&gt;20%&lt;/c&gt; bonus Attack Damage, and &lt;c val="bfd4fd"&gt;10%&lt;/c&gt; bonus Movement Speed. Cannot use their Heroic Ability.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurUltimateEvolution</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurHeroicAbilityUltimateEvolution>
        <AbathurHeroicAbilityEvolveMonstrosity buttonId="AbathurEvolveMonstrosityHotbar" name="Evolve Monstrosity" abilityType="Heroic" isActive="true" sort="2">
          <Icon>storm_ui_icon_abathur_evolvemonstrosity.png</Icon>
          <CooldownTooltip>Cooldown: 90 seconds</CooldownTooltip>
          <ShortTooltip>Minion or Locust becomes a powerful Monstrosity</ShortTooltip>
          <FullTooltip>Turn an allied Minion or Locust into a Monstrosity. When enemy Minions near the Monstrosity die, it gains &lt;c val="bfd4fd"&gt;2%&lt;/c&gt; Health and &lt;c val="bfd4fd"&gt;2%&lt;/c&gt; Basic Attack damage, stacking up to &lt;c val="bfd4fd"&gt;40&lt;/c&gt; times.  The Monstrosity can be healed by Carapace and has the ability to Burrow to a visible location every &lt;c val="bfd4fd"&gt;80&lt;/c&gt; seconds.&lt;n/&gt;&lt;n/&gt;Using Symbiote on the Monstrosity allows Abathur to control it, in addition to Symbiote's normal benefits.  This Ability can be reactivated to automatically cast Symbiote on his Monstrosity.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurEvolveMonstrosity</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurHeroicAbilityEvolveMonstrosity>
      </Level10>
      <Level13>
        <AbathurMasterySpatialEfficiency buttonId="AbathurSymbioteSpatialEfficiencyTalent" name="Spatial Efficiency" abilityType="Q" sort="1">
          <Icon>storm_ui_icon_abathur_stab.png</Icon>
          <Charges consume="1" initial="2" recastCooldown="1">2</Charges>
          <ShortTooltip>Stab gains an additional charge</ShortTooltip>
          <FullTooltip>Symbiote's Stab gains &lt;c val="bfd4fd"&gt;1&lt;/c&gt; additional charge and its cooldown is reduced by &lt;c val="bfd4fd"&gt;.5&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSymbiote</AbilityTalentLinkId>
            <AbilityTalentLinkId>AbathurSymbioteStab</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurMasterySpatialEfficiency>
        <AbathurSymbioteSpikeBurstSomaTransference buttonId="AbathurSymbioteSpikeBurstSomaTransferenceTalent" name="Soma Transference" abilityType="W" sort="2">
          <Icon>storm_ui_icon_abathur_spikeburst.png</Icon>
          <ShortTooltip>Spike Burst heals for each Hero hit</ShortTooltip>
          <FullTooltip>Symbiote's Spike Burst heals the host for &lt;c val="bfd4fd"&gt;64~~0.04~~&lt;/c&gt; Health per enemy Hero hit.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSymbiote</AbilityTalentLinkId>
            <AbilityTalentLinkId>AbathurSymbioteSpikeBurst</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurSymbioteSpikeBurstSomaTransference>
        <AbathurCombatStyleBombardStrain buttonId="AbathurLocustStrainBombardStrainTalent" name="Bombard Strain" abilityType="Trait" sort="3">
          <Icon>storm_ui_icon_abathur_spawnlocust_var1.png</Icon>
          <ShortTooltip>Locusts gain a ranged attack, increased duration</ShortTooltip>
          <FullTooltip>Locust's Basic Attacks become a long-range siege attack and their duration is increased by &lt;c val="bfd4fd"&gt;75%&lt;/c&gt;.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSpawnLocusts</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurCombatStyleBombardStrain>
      </Level13>
      <Level16>
        <AbathurMasteryEnvenomedSpikes buttonId="AbathurSymbioteEnvenomedSpikesTalent" name="Envenomed Spikes" abilityType="W" sort="1">
          <Icon>storm_ui_icon_abathur_spikeburst.png</Icon>
          <ShortTooltip>Spike Burst Slows Move Speed</ShortTooltip>
          <FullTooltip>Abathur's Symbiote's Spike Burst also Slows enemy Movement Speed by &lt;c val="bfd4fd"&gt;40%&lt;/c&gt; for &lt;c val="bfd4fd"&gt;2&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSymbiote</AbilityTalentLinkId>
            <AbilityTalentLinkId>AbathurSymbioteSpikeBurst</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurMasteryEnvenomedSpikes>
        <AbathurMasteryAdrenalineBoost buttonId="AbathurSymbioteAdrenalineBoostTalent" name="Adrenaline Boost" abilityType="E" sort="2">
          <Icon>storm_ui_icon_abathur_carapace.png</Icon>
          <ShortTooltip>Carapace increases Move Speed</ShortTooltip>
          <FullTooltip>Symbiote's Carapace increases the Movement Speed of the target by &lt;c val="bfd4fd"&gt;40%&lt;/c&gt; for &lt;c val="bfd4fd"&gt;3.5&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSymbiote</AbilityTalentLinkId>
            <AbilityTalentLinkId>AbathurSymbioteCarapace</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurMasteryAdrenalineBoost>
        <AbathurVolatileMutation buttonId="AbathurVolatileMutationTalent" name="Volatile Mutation" abilityType="Heroic" sort="3">
          <Icon>storm_ui_icon_abathur_volatilemutation.png</Icon>
          <ShortTooltip>Heroic summons radiate damage</ShortTooltip>
          <FullTooltip>Ultimate Evolution clones and Monstrosities deal &lt;c val="bfd4fd"&gt;137~~0.04~~&lt;/c&gt; damage to nearby enemies every &lt;c val="bfd4fd"&gt;3&lt;/c&gt; seconds and when they die. Enemy Heroes hit heal the clone or Monstrosity for &lt;c val="bfd4fd"&gt;100%&lt;/c&gt; of the damage dealt.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurEvolveMonstrosity</AbilityTalentLinkId>
            <AbilityTalentLinkId>AbathurUltimateEvolution</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurVolatileMutation>
        <AbathurCombatStyleLocustBrood buttonId="AbathurLocustSwarm" name="Locust Brood" abilityType="Active" isActive="true" sort="4">
          <Icon>storm_ui_icon_abathur_spawnlocust.png</Icon>
          <CooldownTooltip>Cooldown: 45 seconds</CooldownTooltip>
          <ShortTooltip>Spawn a group of Locusts</ShortTooltip>
          <FullTooltip>Activate to spawn &lt;c val="bfd4fd"&gt;3&lt;/c&gt; Locusts at a nearby location.</FullTooltip>
        </AbathurCombatStyleLocustBrood>
      </Level16>
      <Level20>
        <AbathurUltimateEvolutionEvolutionaryLink buttonId="AbathurUltimateEvolutionEvolutionaryLinkTalent" name="Evolutionary Link" abilityType="Heroic" sort="1">
          <Icon>storm_ui_icon_abathur_ultimateevolution.png</Icon>
          <ShortTooltip>Ultimate Evolution target gets a Shield</ShortTooltip>
          <FullTooltip>Increase the duration of Ultimate Evolution by &lt;c val="bfd4fd"&gt;50%&lt;/c&gt;.  As long as the Ultimate Evolution is alive, the original target of the clone gains a Shield equal to &lt;c val="bfd4fd"&gt;35%&lt;/c&gt; of their maximum Health.  Refreshes every &lt;c val="bfd4fd"&gt;5&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurUltimateEvolution</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
          <PrerequisiteTalentIds>
            <PrerequisiteTalentId>AbathurHeroicAbilityUltimateEvolution</PrerequisiteTalentId>
          </PrerequisiteTalentIds>
        </AbathurUltimateEvolutionEvolutionaryLink>
        <AbathurMasteryEvolutionComplete buttonId="AbathurMonstrosityEvolutionCompleteTalent" name="Evolution Complete" abilityType="Heroic" sort="2">
          <Icon>storm_ui_icon_abathur_evolvemonstrosity.png</Icon>
          <ShortTooltip>Monstrosity gains Attack Damage</ShortTooltip>
          <FullTooltip>Increase Monstrosity's Basic Attack damage by &lt;c val="bfd4fd"&gt;100%&lt;/c&gt;.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurEvolveMonstrosity</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
          <PrerequisiteTalentIds>
            <PrerequisiteTalentId>AbathurHeroicAbilityEvolveMonstrosity</PrerequisiteTalentId>
          </PrerequisiteTalentIds>
        </AbathurMasteryEvolutionComplete>
        <AbathurSymbioteHivemind buttonId="AbathurSymbioteHivemindTalent" name="Hivemind" abilityType="Q" sort="3">
          <Icon>storm_ui_icon_abathur_symbiote.png</Icon>
          <ShortTooltip>Symbiote two targets</ShortTooltip>
          <FullTooltip>Symbiote creates an additional Symbiote on a nearby allied Hero.  This Symbiote mimics the commands of the first, but does half damage and Shielding.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>AbathurSymbiote</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </AbathurSymbioteHivemind>
        <AbathurMasteryLocustMaster buttonId="AbathurLocustMasterHotbar" name="Locust Nest" abilityType="Active" isActive="true" sort="4">
          <Icon>storm_ui_icon_abathur_locustnest.png</Icon>
          <CooldownTooltip>Cooldown: 45 seconds</CooldownTooltip>
          <ShortTooltip>Create Locust Nests</ShortTooltip>
          <FullTooltip>Activate to create a nest that periodically spawns Locusts. Only one Locust Nest can be active at a time.</FullTooltip>
        </AbathurMasteryLocustMaster>
      </Level20>
    </Talents>
    <HeroUnits>
      <AbathurSymbiote>
        <AbathurSymbiote name="Symbiote" hyperlinkId="AbathurSymbiote" radius="1.5" sight="4" speed="0.0117">
          <Attributes>
            <Attribute>IgnoredByTowerAI</Attribute>
            <Attribute>ImmuneToAOE</Attribute>
            <Attribute>ImmuneToFriendlyAbilities</Attribute>
            <Attribute>ImmuneToSkillshots</Attribute>
            <Attribute>NoMinionAggro</Attribute>
            <Attribute>Summoned</Attribute>
          </Attributes>
          <Portraits>
            <TargetInfo>ui_targetportrait_hero_symbiote.png</TargetInfo>
            <Minimap>storm_ui_minimapicon_abathur_hat.png</Minimap>
          </Portraits>
          <Life>
            <Amount scale="0">1</Amount>
            <RegenRate scale="0">0</RegenRate>
          </Life>
          <Abilities>
            <Basic>
              <AbathurSymbioteStab buttonId="AbathurSymbioteStab" name="Stab" abilityType="Q">
                <Icon>storm_ui_icon_abathur_stab.png</Icon>
                <Charges consume="1" initial="2" recastCooldown="1">2</Charges>
                <CooldownTooltip>Charge Cooldown: 3 seconds</CooldownTooltip>
                <ShortTooltip>Shoots a spike that deals damage to the first enemy it contacts.</ShortTooltip>
                <FullTooltip>Shoots a spike towards target area that deals &lt;c val="bfd4fd"&gt;119~~0.04~~&lt;/c&gt; damage to the first enemy it contacts.</FullTooltip>
              </AbathurSymbioteStab>
              <AbathurSymbioteSpikeBurst buttonId="AbathurSymbioteSpikeBurst" name="Spike Burst" abilityType="W">
                <Icon>storm_ui_icon_abathur_spikeburst.png</Icon>
                <CooldownTooltip>Cooldown: 6 seconds</CooldownTooltip>
                <ShortTooltip>Damage nearby enemies</ShortTooltip>
                <FullTooltip>Deals &lt;c val="bfd4fd"&gt;120~~0.04~~&lt;/c&gt; damage to nearby enemies.</FullTooltip>
              </AbathurSymbioteSpikeBurst>
              <AbathurSymbioteCarapace buttonId="AbathurSymbioteCarapace" name="Carapace" abilityType="E">
                <Icon>storm_ui_icon_abathur_carapace.png</Icon>
                <CooldownTooltip>Cooldown: 6 seconds</CooldownTooltip>
                <FullTooltip>Shields the assisted ally for &lt;c val="bfd4fd"&gt;150~~0.04~~&lt;/c&gt;. Allied Heroes are healed for &lt;c val="bfd4fd"&gt;22~~0.04~~&lt;/c&gt; Health per second while the Shield is active. Lasts for &lt;c val="bfd4fd"&gt;6&lt;/c&gt; seconds.</FullTooltip>
              </AbathurSymbioteCarapace>
            </Basic>
            <Heroic>
              <AbathurAssumingDirectControlCancel buttonId="AbathurSymbioteCancel" name="Cancel Symbiote" abilityType="Heroic">
                <Icon>hud_btn_bg_ability_cancel.png</Icon>
                <CooldownTooltip>Cooldown: 1.5 seconds</CooldownTooltip>
                <FullTooltip>Cancels the Symbiote ability.</FullTooltip>
              </AbathurAssumingDirectControlCancel>
            </Heroic>
            <Mount>
              <AbathurMonstrosityDeepTunnel buttonId="AbathurMonstrosityDeepTunnel" name="Deep Tunnel" abilityType="Z">
                <Icon>storm_ui_icon_abathur_mount.png</Icon>
                <CooldownTooltip>Cooldown: 80 seconds</CooldownTooltip>
                <ShortTooltip>Tunnel to a location.</ShortTooltip>
                <FullTooltip>Order your Evolved Monstrosity to quickly tunnel to a visible location</FullTooltip>
              </AbathurMonstrosityDeepTunnel>
            </Mount>
          </Abilities>
        </AbathurSymbiote>
      </AbathurSymbiote>
    </HeroUnits>
  </Abathur>
...
</Heroes>
```