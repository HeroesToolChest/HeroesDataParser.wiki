This contains the license ID of each reward. Rewards that have no license are not included.

It should be used with the data files that have the `rewardLicenseIds` property, such as [Hero Data](../wiki/Hero-Data) and [Skin Data](../wiki/Skin-Data).

## Properties
### Id
The object property for each item is the identifier of the reward. It can be different from the id of the collection item that uses it.

### licenseId
The number of the license. It is not unique, as a few rewards share the same license.

## Finding the License of an Item
The `rewardLicenseIds` property of an item has the ids of its rewards, not the license numbers. Use each one to look up the `licenseId` in the `rewardlicensedata` file.

For example, from `bannerdata`:
```json
"BannerD3DemonHunter": {
  "hyperlinkId": "DemonHunterBanner",
  ...
  "rewardLicenseIds": [
    "DemonHunterBanner"
  ]
}
```

From `rewardlicensedata`:
```json
"DemonHunterBanner": {
  "licenseId": 18969
}
```

- An item can have more than one reward, such as the emoticon pack `SapperPackBonus`
- An item may have no rewards, and then has no license