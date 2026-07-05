# Drift Trial Settings

## instantStart
### (Default: false)

Setting this to true instant starts the race after any movie cutscene, this overrides any [ttog](./MissionMaker-Global-Settings#ttog) set.

**Example:** `<instantStart>false</instantStart>`

## time
### (Default: 120.0 seconds)

Sets the amount of time a player has to accumulate points by drifting.

**Example:** `<time>60</time>`

## carSelectTime
### (Default: 20.0)

Sets the amount of time in seconds a player has to select their car.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/time-attack/car-select.png" align="left" width="400" >
<br clear="left"></br>

**Example:** `<carSelectTime>0</carSelectTime>`

## disableCarSelectScreen
### (Default: false)
Setting this to true will turn off the car selection screen shown in the image above.

**Example:** `<disableCarSelectScreen>true</disableCarSelectScreen>`

## scoring
### (Default: Default scoring system shown below)

This setting allows you to customize the scoring system for drift trials with different sub-settings.

First, make a \<scoring> element as shown below:
```xml
<root>
	<scoring>
	</scoring>
</root>	
```

Then add any of the following sub-settings to customize it:
- \<maxMultiplier> (Default: 99) - Sets the maximum the multiplier will be allowed to go.
- \<pointsPerSecond> (Default: 100.0) - Sets how many points are awarded during a drift each second.
- \<multiplierWait> (Default: 0.8) - How long in seconds does it take until the multiplier is increased.
- \<multiplierHoldTime> (Default: 1.0) - How long in seconds will the game wait after a drift ends to bank the points.
- \<multiplierIncrease> (Default: 1.0) - How much does the multiplier increase by each multiplierWait session. (50 would make it go from x1 to x51)

**Example:**
```xml
<root>
	<scoring>
		<pointsPerSecond>50</pointsPerSecond>
		<multiplierHoldTime>0.2</multiplierHoldTime>
		<multiplierWait>0.5</multiplierWait>
	</scoring>
</root>	
```

