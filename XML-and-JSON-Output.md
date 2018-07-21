**(Under construction)**

Listed here are all the XML and JSON data elements for the output.  
If a value is empty or null it will not appear in the output.

## Index
- [shortName](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#shortname)
- [name](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#name)
- [cHeroId](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#cheroid)
- [cUnitId](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#cunitid)
- [attributeId](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#attributeid)
- [difficulty](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#difficulty)
- [franchise](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#franchise)
- [gender](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#gender)
- [innerRadius](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#innerradius)
- [radius](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#radius)
- [releaseDate](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#releasedate)
- [sight](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#sight)
- [speed](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#speed)
- [type](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#type) 
- [rarity](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#rarity)
- [description](/koliva8245/HeroesDataParser/wiki/Xml-and-Json-Output#description)
- portraits
  - heroSelect
  - leaderboard
  - loading
  - partyPanel
  - target

## Elements

### shortName
XML: _name_  
JSON: _property_  
Values: _string_  
Example: `Anubarak`  

***

### name
XML: _attribute_  
JSON: _property_  
Values: _string_  
Example: `Anub'arak`

***

### cHeroId
XML: _attribute_  
JSON: _property_  
Values: _string_  
Example: `Anubarak`

***

### cUnitId
XML: _attribute_  
JSON: _property_  
Values: _string_  
Example: `HeroAnubarak`

***

### attributeId
XML: _attribute_  
JSON: _property_  
Values: _string_  
Example: `Anub`

***

### difficulty
XML: _attribute_  
JSON: _property_  
Values: _string_ | [possible values](https://github.com/koliva8245/Heroes.Models/blob/master/Heroes.Models/HeroDifficulty.cs)  
Example: `VeryHard`  

***

### franchise
XML: _attribute_  
JSON: _property_  
Values: _string_ | [possible values](https://github.com/koliva8245/Heroes.Models/blob/master/Heroes.Models/HeroFranchise.cs)  
Example: `Starcraft`  

***

### gender
XML: _attribute_  
JSON: _property_  
Values: _string_ | [possible values](https://github.com/koliva8245/Heroes.Models/blob/master/Heroes.Models/HeroGender.cs)  
Example: `Male` 

***

### innerRadius
XML: _attribute_ | Value: _double_  
JSON: _property_ | Value: _number_  
Example: `0.75` 

***

### radius
XML: _attribute_ | Value: _double_  
JSON: _property_ | Value: _number_  
Example: `0.75` 

***

### releaseDate
XML: _attribute_ | Value: _dateTime_  
JSON: _property_ | Value: _string_  
Example: `2014-03-13` 

***

### sight
XML: _attribute_ | Value: _double_  
JSON: _property_ | Value: _number_  
Example: `12` 

***

### speed
XML: _attribute_ | Value: _double_  
JSON: _property_ | Value: _number_  
Example: `4.3984` 

***

### type
XML: _attribute_  
JSON: _property_  
Values: _string_ | [possible values](https://github.com/koliva8245/Heroes.Models/blob/master/Heroes.Models/UnitType.cs)  
Example: `Melee` 

***

### rarity
XML: _attribute_  
JSON: _property_  
Values: _string_ | [possible values](https://github.com/koliva8245/Heroes.Models/blob/master/Heroes.Models/HeroRarity.cs)  
Example: `Legendary` 

***

### description
XML: _name_  
JSON: _property_  
Values: _string_  
Example: `A unique Hero that can manipulate the battle from anywhere on the map.`
