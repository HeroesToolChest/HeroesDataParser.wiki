This is the so called "flat" scaling.

## Properties
### Id
The object property for each item is the identifier.

### combineModifications
If true, then `veterancyLevels.veterancyModification` stack with one another.

### combineXP
If true, then `veterancyLevels.minimumVeterancyXP` stack with one another.

### veterancyLevels
Contains an array of objects. Each object can be considered a level and has a `minVeterancyXP` requirement.
If the experience requirement is met, then `veterancyModification` is applied.
