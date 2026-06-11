> [!NOTE]
> For the map-specific match awards, `-e map` will be needed to acquire the full data.

## Properties
### Match Award Id
The object property for each item is the match award id. Used to identify the match award for a given player in the replay file.

### gameLink
In the replay file, under a `ScoreResult` event for Tracker events.

### scoreScreenName
The name of the match award on the score screen.

### scoreScreenDescription
The description of the match award on the score screen.

### endOfMatchName
The name of the match award on the end-of-match screen.

### endOfMatchDescription
The description of the match award on the end-of-match screen.

`~AwardValue~` is the match award value which in the replay file.

### endOfMatchTooltipText
The tooltip on the match award on the end-of-match screen.

### mvpScreenIcon
Icon that is displayed during the MVP screen.

`%color%` is either `red`, `blue`, or `gold`.

### scoreScreenIcon
Icon that is displayed in the end of match stat screen.

`%team%` is either `red` or `blue`.