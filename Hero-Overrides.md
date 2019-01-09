Hero override files are configuration files that are part of the parsing process. They allow specific data for a hero to be parsed or overridden.

The file(s) can be found in the `herooverrides` folder.

## Override files
`hero-overrides.xml` is the default file and will be used for the latest build of Heroes of the Storm. Otherwise it will use a specific override found for the matching build or the earliest (older) one.

**Note**: Each override file (below) describes the difference from the **previous** override file.

## Contents
[hero-overrides.xml](../wiki/Hero-Overrides#hero-overridesxml)  
[hero-overrides_71138.xml](../wiki/Hero-Overrides#hero-overrides_71138xml)  
[hero-overrides_69264.xml](../wiki/Hero-Overrides#hero-overrides_69264xml)

***

### hero-overrides.xml
**Notes**: Also used for PTR build 71134

**From**: 71138

**Modified**:
```
// from
<Button id="PortBackToBase" parent="StormButtonParent">
// to
<Button id="Hearthstone" parent="StormButtonParent">

// from
<Button id="PortBackToBaseNoMana" parent="StormButtonParent">
// to
<Button id="HearthstoneNoMana" parent="StormButtonParent">
```

***

### hero-overrides_71138.xml
**Notes**: 71138 and 69264 can be used interchangeably. This includes PTR builds 69099 and 69228.

**From**: 69264

**Removed**:
```
<!--Image Transmission --> 
<Ability id="SamuroIllusionMaster" button="SamuroAdvancingStrikes" add="true" /> 
```

***

### hero-overrides_69264.xml
**From**: N/A
