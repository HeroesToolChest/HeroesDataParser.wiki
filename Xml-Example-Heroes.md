Replay version: 2.42.0.71449
```
  <Ragnaros name="Ragnaros" cHeroId="Ragnaros" cUnitId="HeroRagnaros" attributeId="Ragn" difficulty="Medium" franchise="Warcraft" gender="Male" title="The Firelord" innerRadius="0.875" radius="1" releaseDate="2016-12-14" sight="12" speed="4.3984" type="Melee" rarity="Epic">
    <MountLinkId>SummonMount</MountLinkId>
    <HearthLinkId>Hearthstone</HearthLinkId>
    <SearchText>Ragnaros Firelord Molten Core MC Elemental WoW World of Warcraft Cataclysm Hearthstone HS</SearchText>
    <Description>A Bruiser that can nullify enemy pushes against his Forts and Keeps.</Description>
    <Descriptors>
      <Descriptor>EnergyImportant</Descriptor>
      <Descriptor>Escaper</Descriptor>
      <Descriptor>Overconfident</Descriptor>
      <Descriptor>RoleCaster</Descriptor>
      <Descriptor>WaveClearer</Descriptor>
    </Descriptors>
    <Portraits>
      <HeroSelect>storm_ui_ingame_heroselect_btn_ragnaros.png</HeroSelect>
      <Leaderboard>storm_ui_ingame_hero_leaderboard_ragnaros.png</Leaderboard>
      <Loading>storm_ui_ingame_hero_loadingscreen_ragnaros.png</Loading>
      <PartyFrame>storm_ui_ingame_partypanel_btn_ragnaros.png</PartyFrame>
      <Target>ui_targetportrait_hero_ragnaros.png</Target>
    </Portraits>
    <Life>
      <Amount scale="0.04">2000</Amount>
      <RegenRate scale="0.04">4.168</RegenRate>
    </Life>
    <Energy>
      <Amount type="Mana">500</Amount>
      <RegenRate>3</RegenRate>
    </Energy>
    <Roles>
      <Role>Assassin</Role>
    </Roles>
    <Ratings complexity="7" damage="8" survivability="8" utility="7" />
    <Weapons>
      <RagnarosAttackWeapon range="2" period="1.2">
        <Damage scale="0.04">171</Damage>
      </RagnarosAttackWeapon>
    </Weapons>
    <Abilities>
      <Basic>
        <RagnarosEmpowerSulfuras name="Empower Sulfuras" shortTooltipId="RagnarosEmpowerSulfuras" fullTooltipId="RagnarosEmpowerSulfuras" abilityType="Q">
          <Icon>storm_ui_icon_ragnaros_empowersulfuras.png</Icon>
          <EnergyTooltip>&lt;s val="StandardTooltipDetails"&gt;Mana: 25&lt;/s&gt;</EnergyTooltip>
          <CooldownTooltip>Cooldown: 4 seconds</CooldownTooltip>
          <ShortTooltip>Deal damage in an area and heal Ragnaros</ShortTooltip>
          <FullTooltip>Ragnaros's next Basic Attack is instant, dealing &lt;c val="#TooltipNumbers"&gt;191~~0.04~~&lt;/c&gt; Ability damage in an area, and heals for &lt;c val="#TooltipNumbers"&gt;20%&lt;/c&gt; of the damage dealt. Healing doubled versus Heroes.&lt;n/&gt;&lt;n/&gt;&lt;c val="#ColorViolet"&gt;Molten Core: Molten Swing&lt;/c&gt;&lt;n/&gt;Stun and damage nearby enemies.</FullTooltip>
        </RagnarosEmpowerSulfuras>
        <RagnarosLivingMeteor name="Living Meteor" shortTooltipId="RagnarosLivingMeteor" fullTooltipId="RagnarosLivingMeteor" abilityType="W">
          <Icon>storm_ui_icon_ragnaros_livingmeteor.png</Icon>
          <EnergyTooltip>&lt;s val="StandardTooltipDetails"&gt;Mana: 60&lt;/s&gt;</EnergyTooltip>
          <CooldownTooltip>Cooldown: 12 seconds</CooldownTooltip>
          <ShortTooltip>Summon a meteor to damage enemies in a line</ShortTooltip>
          <FullTooltip>&lt;c val="#TooltipNumbers"&gt;Vector Targeting&lt;/c&gt;&lt;n/&gt;Summon a meteor at the target point that deals &lt;c val="#TooltipNumbers"&gt;68~~0.04~~&lt;/c&gt; damage, then rolls in the target direction dealing &lt;c val="#TooltipNumbers"&gt;272~~0.04~~&lt;/c&gt; damage per second for &lt;c val="#TooltipNumbers"&gt;1.75&lt;/c&gt; seconds.&lt;n/&gt;&lt;n/&gt;&lt;c val="#ColorViolet"&gt;Molten Core: Meteor Shower&lt;/c&gt;&lt;n/&gt;Drop a line of meteor impacts.</FullTooltip>
        </RagnarosLivingMeteor>
        <RagnarosBlastWave name="Blast Wave" shortTooltipId="RagnarosBlastWave" fullTooltipId="RagnarosBlastWave" abilityType="E">
          <Icon>storm_ui_icon_ragnaros_blastwave.png</Icon>
          <EnergyTooltip>&lt;s val="StandardTooltipDetails"&gt;Mana: 50&lt;/s&gt;</EnergyTooltip>
          <CooldownTooltip>Cooldown: 9 seconds</CooldownTooltip>
          <ShortTooltip>Cause a delayed explosion around an ally</ShortTooltip>
          <FullTooltip>Ignite Ragnaros or an ally, granting &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt; Movement Speed for &lt;c val="#TooltipNumbers"&gt;1.5&lt;/c&gt; seconds before exploding dealing &lt;c val="#TooltipNumbers"&gt;104~~0.04~~&lt;/c&gt; damage to nearby enemies.&lt;n/&gt;&lt;n/&gt;&lt;c val="#ColorViolet"&gt;Molten Core: Explosive Rune&lt;/c&gt;&lt;n/&gt;Cause a delayed explosion in a large area.</FullTooltip>
        </RagnarosBlastWave>
      </Basic>
      <Heroic>
        <RagnarosSulfurasSmash name="Sulfuras Smash" shortTooltipId="RagnarosSulfurasSmash" fullTooltipId="RagnarosSulfurasSmash" abilityType="Heroic">
          <Icon>storm_ui_icon_ragnaros_sulfurassmash.png</Icon>
          <EnergyTooltip>&lt;s val="StandardTooltipDetails"&gt;Mana: 75&lt;/s&gt;</EnergyTooltip>
          <CooldownTooltip>Cooldown: 80 seconds</CooldownTooltip>
          <ShortTooltip>Damage and Stun enemies in an area</ShortTooltip>
          <FullTooltip>Hurl Sulfuras at the target area, landing after &lt;c val="#TooltipNumbers"&gt;0.75&lt;/c&gt; seconds, dealing &lt;c val="#TooltipNumbers"&gt;198~~0.04~~&lt;/c&gt; damage. Enemies in the center take &lt;c val="#TooltipNumbers"&gt;594~~0.04~~&lt;/c&gt; damage instead and are Stunned for &lt;c val="#TooltipNumbers"&gt;0.5&lt;/c&gt; seconds.</FullTooltip>
        </RagnarosSulfurasSmash>
        <RagnarosLavaWaveTargetPoint name="Lava Wave" shortTooltipId="RagnarosLavaWaveTargetPoint" fullTooltipId="RagnarosLavaWaveTargetPoint" abilityType="Heroic">
          <Icon>storm_ui_icon_ragnaros_lavawave.png</Icon>
          <EnergyTooltip>&lt;s val="StandardTooltipDetails"&gt;Mana: 80&lt;/s&gt;</EnergyTooltip>
          <Charges consume="1" initial="1" isHidden="true" recastCooldown="5">1</Charges>
          <CooldownTooltip>Cooldown: 120 seconds</CooldownTooltip>
          <ShortTooltip>Send a wave of lava down a lane</ShortTooltip>
          <FullTooltip>Release a wave of lava from Ragnaros's Core that travels down the targeted lane, dealing &lt;c val="#TooltipNumbers"&gt;240~~0.04~~&lt;/c&gt; damage per second to non-Structure enemies in its path and instantly killing enemy Minions. Damage increased by &lt;c val="#TooltipNumbers"&gt;100%&lt;/c&gt; versus Heroes.</FullTooltip>
        </RagnarosLavaWaveTargetPoint>
      </Heroic>
      <Trait>
        <RagnarosMoltenCore name="Molten Core" shortTooltipId="RagnarosMoltenCore" fullTooltipId="RagnarosMoltenCore" abilityType="Trait">
          <Icon>storm_ui_icon_ragnaros_moltencore.png</Icon>
          <CooldownTooltip>Cooldown: 120 seconds</CooldownTooltip>
          <ShortTooltip>Take over a destroyed or Allied fort to unleash Ragnaros's full power</ShortTooltip>
          <FullTooltip>Channel on an allied or destroyed Fort or Keep to replace it with Ragnaros's ultimate form, temporarily gaining new Abilities, having &lt;c val="#TooltipNumbers"&gt;3996~~0.04~~&lt;/c&gt; Health that burns away over &lt;c val="#TooltipNumbers"&gt;18&lt;/c&gt; seconds.&lt;n/&gt;&lt;n/&gt;Ragnaros returns to his normal form upon losing all Health in Molten Core.</FullTooltip>
        </RagnarosMoltenCore>
      </Trait>
    </Abilities>
    <Talents>
      <Level1>
        <RagnarosEmpowerSulfurasSulfurasHungers name="Sulfuras Hungers" shortTooltipId="RagnarosEmpowerSulfurasSulfurasHungers" fullTooltipId="RagnarosEmpowerSulfurasSulfurasHungers" abilityType="Q" isQuest="true" sort="1">
          <Icon>storm_ui_icon_ragnaros_empowersulfuras.png</Icon>
          <ShortTooltip>&lt;c val="#TooltipQuest"&gt;Quest:&lt;/c&gt; Kill Minions with Empower Sulfuras to increase its damage</ShortTooltip>
          <FullTooltip>&lt;img path="@UI/StormTalentInTextQuestIcon" alignment="uppermiddle" color="B48E4C" width="20" height="22"/&gt;&lt;c val="#TooltipQuest"&gt;Quest:&lt;/c&gt; Every time Empower Sulfuras kills a Minion, its damage is increased by &lt;c val="#TooltipNumbers"&gt;1&lt;/c&gt;, up to &lt;c val="#TooltipNumbers"&gt;30&lt;/c&gt;.&lt;n/&gt;&lt;n/&gt;&lt;img path="@UI/StormTalentInTextQuestIcon" alignment="uppermiddle" color="B48E4C" width="20" height="22"/&gt;&lt;c val="#TooltipQuest"&gt;Reward:&lt;/c&gt; After killing &lt;c val="#TooltipNumbers"&gt;30&lt;/c&gt; Minions, increase its damage by an additional &lt;c val="#TooltipNumbers"&gt;90&lt;/c&gt;.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosEmpowerSulfuras</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosEmpowerSulfurasSulfurasHungers>
        <RagnarosLivingMeteorShiftingMeteor name="Shifting Meteor" shortTooltipId="RagnarosLivingMeteorShiftingMeteor" fullTooltipId="RagnarosLivingMeteorShiftingMeteor" abilityType="W" isQuest="true" sort="2">
          <Icon>storm_ui_icon_ragnaros_livingmeteor.png</Icon>
          <ShortTooltip>&lt;c val="#TooltipQuest"&gt;Quest:&lt;/c&gt; Hit Heroes to empower Living Meteor</ShortTooltip>
          <FullTooltip>Each time an enemy is hit by the same Living Meteor, they take &lt;c val="#TooltipNumbers"&gt;3%&lt;/c&gt; increased damage from it.&lt;n/&gt;&lt;n/&gt;&lt;img path="@UI/StormTalentInTextQuestIcon" alignment="uppermiddle" color="B48E4C" width="20" height="22"/&gt;&lt;c val="#TooltipQuest"&gt;Quest:&lt;/c&gt; Hit &lt;c val="#TooltipNumbers"&gt;75&lt;/c&gt; Heroes with Living Meteor.&lt;n/&gt;&lt;n/&gt;&lt;img path="@UI/StormTalentInTextQuestIcon" alignment="uppermiddle" color="B48E4C" width="20" height="22"/&gt;&lt;c val="#TooltipQuest"&gt;Reward:&lt;/c&gt; After hitting &lt;c val="#TooltipNumbers"&gt;75&lt;/c&gt; Heroes with Living Meteor, its duration is increased to &lt;c val="#TooltipNumbers"&gt;2.25&lt;/c&gt; seconds, and it can be reactivated to change its direction once per use.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosLivingMeteor</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosLivingMeteorShiftingMeteor>
        <RagnarosBlastWaveEngulfingFlame name="Engulfing Flame" shortTooltipId="RagnarosBlastWaveEngulfingFlame" fullTooltipId="RagnarosBlastWaveEngulfingFlame" abilityType="E" sort="3">
          <Icon>storm_ui_icon_ragnaros_blastwave.png</Icon>
          <ShortTooltip>Increase Blast Wave damage, radius</ShortTooltip>
          <FullTooltip>Increase Blast Wave's damage by &lt;c val="#TooltipNumbers"&gt;75%&lt;/c&gt; and its radius by &lt;c val="#TooltipNumbers"&gt;15%&lt;/c&gt;.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosBlastWave</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosBlastWaveEngulfingFlame>
      </Level1>
      <Level4>
        <RagnarosLivingMeteorFireWard name="Fire Ward" shortTooltipId="RagnarosLivingMeteorFireWard" fullTooltipId="RagnarosLivingMeteorFireWard" abilityType="W" sort="1">
          <Icon>storm_ui_icon_ragnaros_livingmeteor.png</Icon>
          <ShortTooltip>Living Meteor grants Spell Armor</ShortTooltip>
          <FullTooltip>When Living Meteor hits an enemy Hero, gain a charge of Spell Armor, reducing damage from the next enemy ability by &lt;c val="#TooltipNumbers"&gt;50%&lt;/c&gt;.&lt;n/&gt;&lt;n/&gt;Stores up to &lt;c val="#TooltipNumbers"&gt;2&lt;/c&gt; charges.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosLivingMeteor</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosLivingMeteorFireWard>
        <RagnarosBlastWaveSlowBurn name="Slow Burn" shortTooltipId="RagnarosBlastWaveSlowBurn" fullTooltipId="RagnarosBlastWaveSlowBurn" abilityType="E" sort="2">
          <Icon>storm_ui_icon_ragnaros_blastwave.png</Icon>
          <ShortTooltip>Blast Wave slows enemies</ShortTooltip>
          <FullTooltip>Blast Wave slows enemies hit by &lt;c val="#TooltipNumbers"&gt;40%&lt;/c&gt; for &lt;c val="#TooltipNumbers"&gt;2&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosBlastWave</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosBlastWaveSlowBurn>
        <RagnarosCatchingFire name="Catching Fire" shortTooltipId="RagnarosCatchingFireTalent" fullTooltipId="RagnarosCatchingFireTalent" abilityType="Active" isActive="true" isQuest="true" sort="3">
          <Icon>storm_ui_icon_ragnaros_catchingfire.png</Icon>
          <CooldownTooltip>Cooldown: 30 seconds</CooldownTooltip>
          <ShortTooltip>&lt;c val="#TooltipQuest"&gt;Quest:&lt;/c&gt; Regen Globes increase Health Regen</ShortTooltip>
          <FullTooltip>&lt;img path="@UI/StormTalentInTextQuestIcon" alignment="uppermiddle" color="B48E4C" width="20" height="22"/&gt;&lt;c val="#TooltipQuest"&gt;Quest:&lt;/c&gt; Gathering a Regeneration Globe increases Ragnaros' Health Regeneration by &lt;c val="#TooltipNumbers"&gt;1.25&lt;/c&gt; per second, up to &lt;c val="#TooltipNumbers"&gt;18.75&lt;/c&gt;.&lt;n/&gt;&lt;n/&gt;&lt;img path="@UI/StormTalentInTextQuestIcon" alignment="uppermiddle" color="B48E4C" width="20" height="22"/&gt;&lt;c val="#TooltipQuest"&gt;Reward:&lt;/c&gt; After gathering &lt;c val="#TooltipNumbers"&gt;15&lt;/c&gt; Regeneration Globes, activate Catching Fire to gain &lt;c val="#TooltipNumbers"&gt;25&lt;/c&gt; Armor for &lt;c val="#TooltipNumbers"&gt;3&lt;/c&gt; seconds, reducing damage taken by &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt;.</FullTooltip>
        </RagnarosCatchingFire>
      </Level4>
      <Level7>
        <RagnarosEmpowerSulfurasHandOfRagnaros name="Hand of Ragnaros" shortTooltipId="RagnarosEmpowerSulfurasHandOfRagnaros" fullTooltipId="RagnarosEmpowerSulfurasHandOfRagnaros" abilityType="Q" sort="1">
          <Icon>storm_ui_icon_ragnaros_empowersulfuras.png</Icon>
          <ShortTooltip>Reduce Empower Sulfuras cooldown</ShortTooltip>
          <FullTooltip>If Empower Sulfuras hits at least &lt;c val="#TooltipNumbers"&gt;2&lt;/c&gt; enemy Heroes, it restores &lt;c val="#TooltipNumbers"&gt;10&lt;/c&gt; Mana and its cooldown is reduced by &lt;c val="#TooltipNumbers"&gt;2&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosEmpowerSulfuras</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosEmpowerSulfurasHandOfRagnaros>
        <RagnarosLivingMeteorMoltenPower name="Molten Power" shortTooltipId="RagnarosLivingMeteorMoltenPower" fullTooltipId="RagnarosLivingMeteorMoltenPower" abilityType="W" sort="2">
          <Icon>storm_ui_icon_ragnaros_livingmeteor.png</Icon>
          <ShortTooltip>After hitting Heroes, next Living Meteor deals increased damage</ShortTooltip>
          <FullTooltip>Each enemy Hero hit by Living Meteor increases the damage of the next Living Meteor by &lt;c val="#TooltipNumbers"&gt;20%&lt;/c&gt;, up to a maximum of &lt;c val="#TooltipNumbers"&gt;100%&lt;/c&gt;.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosLivingMeteor</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosLivingMeteorMoltenPower>
        <RagnarosBlisteringAttacks name="Blistering Attacks" shortTooltipId="RagnarosBlisteringAttacks" fullTooltipId="RagnarosBlisteringAttacks" abilityType="Passive" sort="3">
          <Icon>storm_ui_icon_talent_autoattack_damage.png</Icon>
          <ShortTooltip>Periodically empower Basic Attacks against Heroes</ShortTooltip>
          <FullTooltip>Every &lt;c val="#TooltipNumbers"&gt;10&lt;/c&gt; seconds, Ragnaros's next Basic Attack against a Hero deals &lt;c val="#TooltipNumbers"&gt;60%&lt;/c&gt; bonus damage. Hitting enemies with Basic Abilities reduces this cooldown by &lt;c val="#TooltipNumbers"&gt;1&lt;/c&gt; second.</FullTooltip>
        </RagnarosBlisteringAttacks>
      </Level7>
      <Level10>
        <RagnarosSulfurasSmash name="Sulfuras Smash" shortTooltipId="RagnarosSulfurasSmash" fullTooltipId="RagnarosSulfurasSmash" abilityType="Heroic" isActive="true" sort="1">
          <Icon>storm_ui_icon_ragnaros_sulfurassmash.png</Icon>
          <EnergyTooltip>&lt;s val="StandardTooltipDetails"&gt;Mana: 75&lt;/s&gt;</EnergyTooltip>
          <CooldownTooltip>Cooldown: 80 seconds</CooldownTooltip>
          <ShortTooltip>Damage and Stun enemies in an area</ShortTooltip>
          <FullTooltip>Hurl Sulfuras at the target area, landing after &lt;c val="#TooltipNumbers"&gt;0.75&lt;/c&gt; seconds, dealing &lt;c val="#TooltipNumbers"&gt;198~~0.04~~&lt;/c&gt; damage. Enemies in the center take &lt;c val="#TooltipNumbers"&gt;594~~0.04~~&lt;/c&gt; damage instead and are Stunned for &lt;c val="#TooltipNumbers"&gt;0.5&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosSulfurasSmash</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosSulfurasSmash>
        <RagnarosLavaWave name="Lava Wave" shortTooltipId="RagnarosLavaWaveTargetPoint" fullTooltipId="RagnarosLavaWaveTargetPoint" abilityType="Heroic" isActive="true" sort="2">
          <Icon>storm_ui_icon_ragnaros_lavawave.png</Icon>
          <EnergyTooltip>&lt;s val="StandardTooltipDetails"&gt;Mana: 80&lt;/s&gt;</EnergyTooltip>
          <Charges consume="1" initial="1" isHidden="true" recastCooldown="5">1</Charges>
          <CooldownTooltip>Cooldown: 120 seconds</CooldownTooltip>
          <ShortTooltip>Send a wave of lava down a lane</ShortTooltip>
          <FullTooltip>Release a wave of lava from Ragnaros's Core that travels down the targeted lane, dealing &lt;c val="#TooltipNumbers"&gt;240~~0.04~~&lt;/c&gt; damage per second to non-Structure enemies in its path and instantly killing enemy Minions. Damage increased by &lt;c val="#TooltipNumbers"&gt;100%&lt;/c&gt; versus Heroes.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosLavaWaveTargetPoint</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosLavaWave>
      </Level10>
      <Level13>
        <RagnarosEmpowerSulfurasCauterizeWounds name="Cauterize Wounds" shortTooltipId="RagnarosEmpowerSulfurasCauterizeWounds" fullTooltipId="RagnarosEmpowerSulfurasCauterizeWounds" abilityType="Q" sort="1">
          <Icon>storm_ui_icon_ragnaros_empowersulfuras.png</Icon>
          <ShortTooltip>Empower Sulfuras healing increased</ShortTooltip>
          <FullTooltip>Empower Sulfuras heals for an additional &lt;c val="#TooltipNumbers"&gt;40%&lt;/c&gt; of damage dealt to Heroes over &lt;c val="#TooltipNumbers"&gt;2&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosEmpowerSulfuras</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosEmpowerSulfurasCauterizeWounds>
        <RagnarosBlastWaveTemperedFlame name="Tempered Flame" shortTooltipId="RagnarosBlastWaveTemperedFlame" fullTooltipId="RagnarosBlastWaveTemperedFlame" abilityType="E" sort="2">
          <Icon>storm_ui_icon_ragnaros_blastwave.png</Icon>
          <ShortTooltip>Blast Wave damage gives Shields</ShortTooltip>
          <FullTooltip>When Blast Wave damages an enemy Hero, gain a Shield equal to &lt;c val="#TooltipNumbers"&gt;100%&lt;/c&gt; of the damage dealt for &lt;c val="#TooltipNumbers"&gt;3&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosBlastWave</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosBlastWaveTemperedFlame>
        <RagnarosResilientFlame name="Resilient Flame" shortTooltipId="RagnarosResilientFlame" fullTooltipId="RagnarosResilientFlame" abilityType="Passive" sort="3">
          <Icon>storm_ui_icon_Talent_Resistance.png</Icon>
          <ShortTooltip>Gain Armor when Stunned</ShortTooltip>
          <FullTooltip>When Ragnaros is Stunned, he gains &lt;c val="#TooltipNumbers"&gt;40&lt;/c&gt; Armor for &lt;c val="#TooltipNumbers"&gt;3&lt;/c&gt; seconds, reducing damage taken by &lt;c val="#TooltipNumbers"&gt;40%&lt;/c&gt;. &lt;n/&gt;&lt;n/&gt;This effect has a &lt;c val="#TooltipNumbers"&gt;15&lt;/c&gt; second cooldown.</FullTooltip>
        </RagnarosResilientFlame>
      </Level13>
      <Level16>
        <RagnarosEmpowerSulfurasGiantScorcher name="Giant Scorcher" shortTooltipId="RagnarosEmpowerSulfurasGiantScorcher" fullTooltipId="RagnarosEmpowerSulfurasGiantScorcher" abilityType="Q" sort="1">
          <Icon>storm_ui_icon_ragnaros_empowersulfuras.png</Icon>
          <ShortTooltip>Empower Sulfuras deals extra damage to Heroes</ShortTooltip>
          <FullTooltip>Empower Sulfuras burns enemy Heroes for &lt;c val="#TooltipNumbers"&gt;9%&lt;/c&gt; of their maximum Health over &lt;c val="#TooltipNumbers"&gt;3&lt;/c&gt; seconds. This additional damage does not heal Ragnaros.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosEmpowerSulfuras</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosEmpowerSulfurasGiantScorcher>
        <RagnarosLivingMeteorMeteorBomb name="Meteor Bomb" shortTooltipId="RagnarosLivingMeteorMeteorBomb" fullTooltipId="RagnarosLivingMeteorMeteorBomb" abilityType="W" sort="2">
          <Icon>storm_ui_icon_ragnaros_livingmeteor.png</Icon>
          <ShortTooltip>Living Meteor explodes at the end of its path</ShortTooltip>
          <FullTooltip>Living Meteor explodes at the end of its path, dealing &lt;c val="#TooltipNumbers"&gt;220~~0.04~~&lt;/c&gt; damage to all nearby enemies.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosLivingMeteor</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosLivingMeteorMeteorBomb>
        <RagnarosBlastWaveBlastEcho name="Blast Echo" shortTooltipId="RagnarosBlastWaveBlastEcho" fullTooltipId="RagnarosBlastWaveBlastEcho" abilityType="E" sort="3">
          <Icon>storm_ui_icon_ragnaros_blastwave.png</Icon>
          <ShortTooltip>A second Blast Wave is created after the first</ShortTooltip>
          <FullTooltip>After Blast Wave explodes, another Blast Wave is created on Ragnaros.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosBlastWave</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosBlastWaveBlastEcho>
      </Level16>
      <Level20>
        <RagnarosSulfurasSmashFlamesOfSulfuron name="Flames of Sulfuron" shortTooltipId="RagnarosSulfurasSmashFlamesOfSulfuron" fullTooltipId="RagnarosSulfurasSmashFlamesOfSulfuron" abilityType="Heroic" sort="1">
          <Icon>storm_ui_icon_ragnaros_sulfurassmash.png</Icon>
          <ShortTooltip>Sulfuras Smash slows enemies, stuns longer</ShortTooltip>
          <FullTooltip>Sulfuras Smash slows enemies by &lt;c val="#TooltipNumbers"&gt;50%&lt;/c&gt; for &lt;c val="#TooltipNumbers"&gt;2&lt;/c&gt; seconds, and enemies in the center are stunned for an additional &lt;c val="#TooltipNumbers"&gt;0.5&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosSulfurasSmash</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosSulfurasSmashFlamesOfSulfuron>
        <RagnarosLavaWaveLavaSurge name="Lava Surge" shortTooltipId="RagnarosLavaWaveLavaSurge" fullTooltipId="RagnarosLavaWaveLavaSurge" abilityType="Heroic" sort="2">
          <Icon>storm_ui_icon_ragnaros_lavawave.png</Icon>
          <ShortTooltip>Lava Wave has two charges</ShortTooltip>
          <FullTooltip>Lava Wave gains an additional charge and its cooldown is reduced by &lt;c val="#TooltipNumbers"&gt;30&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosLavaWaveTargetPoint</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosLavaWaveLavaSurge>
        <RagnarosMoltenCoreHeroicDifficulty name="Heroic Difficulty" shortTooltipId="RagnarosMoltenCoreHeroicDifficulty" fullTooltipId="RagnarosMoltenCoreHeroicDifficulty" abilityType="Trait" sort="3">
          <Icon>storm_ui_icon_ragnaros_moltencore.png</Icon>
          <ShortTooltip>Enhances Molten Core Health, cooldown, damage</ShortTooltip>
          <FullTooltip>Molten Core has &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt; increased Health and Damage, and its cooldown is reduced by &lt;c val="#TooltipNumbers"&gt;50&lt;/c&gt; seconds.</FullTooltip>
          <AbilityTalentLinkIds>
            <AbilityTalentLinkId>RagnarosMoltenCore</AbilityTalentLinkId>
          </AbilityTalentLinkIds>
        </RagnarosMoltenCoreHeroicDifficulty>
        <RagnarosSubmerge name="Submerge" shortTooltipId="RagnarosSubmerge" fullTooltipId="RagnarosSubmerge" abilityType="Active" isActive="true" sort="4">
          <Icon>storm_ui_icon_ragnaros_submerge.png</Icon>
          <ToggleCooldown>0.5</ToggleCooldown>
          <CooldownTooltip>Cooldown: 90 seconds</CooldownTooltip>
          <ShortTooltip>Activate to heal and enter Stasis</ShortTooltip>
          <FullTooltip>Ragnaros submerges below, entering Stasis and healing for &lt;c val="#TooltipNumbers"&gt;600~~0.04~~&lt;/c&gt; Health over &lt;c val="#TooltipNumbers"&gt;3&lt;/c&gt; seconds.</FullTooltip>
        </RagnarosSubmerge>
      </Level20>
    </Talents>
    <HeroUnits>
      <RagnarosBigRag>
        <RagnarosBigRag name="Ragnaros" cUnitId="RagnarosBigRag" radius="3" sight="12" speed="4.3984" type="Ranged">
          <Life>
            <Amount scale="0.04">3996</Amount>
            <RegenRate scale="0.04">-222</RegenRate>
          </Life>
          <Energy>
            <Amount type="Mana">500</Amount>
            <RegenRate>3</RegenRate>
          </Energy>
          <Abilities>
            <Basic>
              <RagnarosBigRagMoltenSwing name="Molten Swing" shortTooltipId="RagnarosBigRagMoltenSwing" fullTooltipId="RagnarosBigRagMoltenSwing" abilityType="Q">
                <Icon>storm_ui_icon_ragnaros_moltenswing.png</Icon>
                <CooldownTooltip>Cooldown: 6 seconds</CooldownTooltip>
                <ShortTooltip>Stun and damage nearby enemies</ShortTooltip>
                <FullTooltip>Swing Sulfuras in a wide arc, dealing &lt;c val="#TooltipNumbers"&gt;161~~0.04~~&lt;/c&gt; damage and Stunning enemies for &lt;c val="#TooltipNumbers"&gt;1&lt;/c&gt; second.&lt;n/&gt;&lt;n/&gt;Damage increased by &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt; versus Minions, Mercenaries, and Monsters.</FullTooltip>
              </RagnarosBigRagMoltenSwing>
              <RagnarosBigRagMeteorShower name="Meteor Shower" shortTooltipId="RagnarosBigRagMeteorShower" fullTooltipId="RagnarosBigRagMeteorShower" abilityType="W">
                <Icon>storm_ui_icon_ragnaros_meteorshower.png</Icon>
                <CooldownTooltip>Cooldown: 2.5 seconds</CooldownTooltip>
                <ShortTooltip>Summon a line of meteors</ShortTooltip>
                <FullTooltip>&lt;c val="#TooltipNumbers"&gt;Vector Targeting&lt;/c&gt;&lt;n/&gt;Summon &lt;c val="#TooltipNumbers"&gt;3&lt;/c&gt; meteors at the target point that fall in the target direction. Each meteor deals &lt;c val="#TooltipNumbers"&gt;151~~0.04~~&lt;/c&gt; damage and slows enemies by &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt; for &lt;c val="#TooltipNumbers"&gt;2&lt;/c&gt; seconds.&lt;n/&gt;&lt;n/&gt;Damage increased by &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt; versus Minions, Mercenaries, and Monsters.</FullTooltip>
              </RagnarosBigRagMeteorShower>
              <RagnarosBigRagExplosiveRune name="Explosive Rune" shortTooltipId="RagnarosBigRagExplosiveRune" fullTooltipId="RagnarosBigRagExplosiveRune" abilityType="E">
                <Icon>storm_ui_icon_ragnaros_explosiverune.png</Icon>
                <CooldownTooltip>Cooldown: 4 seconds</CooldownTooltip>
                <ShortTooltip>Cause a delayed explosion in a large area</ShortTooltip>
                <FullTooltip>Create a rune that deals &lt;c val="#TooltipNumbers"&gt;285~~0.04~~&lt;/c&gt; damage to non-Structure enemies after &lt;c val="#TooltipNumbers"&gt;1.5&lt;/c&gt; seconds.&lt;n/&gt;&lt;n/&gt;Damage increased by &lt;c val="#TooltipNumbers"&gt;25%&lt;/c&gt; versus Minions, Mercenaries, and Monsters.</FullTooltip>
              </RagnarosBigRagExplosiveRune>
            </Basic>
          </Abilities>
        </RagnarosBigRag>
      </RagnarosBigRag>
    </HeroUnits>
  </Ragnaros>
```