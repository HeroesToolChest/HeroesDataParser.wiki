Hero override files are configuration files that are part of the parsing process. They allow specific data for a hero to be parsed or overridden.

The file(s) can be found in the `HeroOverridesXml` folder.

## Override files
`HeroOverrides.xml` is the default file and will be used for the latest build of Heroes of the Storm. Otherwise it will use a specific override found for the matching build or the earliest (older) one.

**Note**: Each override file (below) describes the difference from the **previous** override file.

***

### Contents
[HeroOverrides_69264.xml](../wiki/Hero-Overrides#herooverrides_69264xml)

***

### HeroOverrides_69264.xml
**Notes**: Default and _69264 can be used interchangeably. This includes PTR builds _69099 and _69228.

**From**: Default

**Removed**:
```
<!--Image Transmission --> 
<Ability id="SamuroIllusionMaster" button="SamuroAdvancingStrikes" add="true" /> 
```

