# Escape Settings

## stars
### (Default: 1)

Sets the amount of wanted stars the player has at the start.

**Example:** `<stars>3</stars>`

## initCopCount
### (Default: 0)

Sets the amount of police that spawn near the player at the beginning of the mission.

> [!NOTE]
> Police will still spawn on occasion as the mission progresses no matter the number.

**Example:** `<initCopCount>4</initCopCount>`

## gang
### (Default: false)

If set to true, the cop cars spawned and any visuals will change that to be of enemy members.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/escape/gang.png" align="left" width="250" height="300" >
<br clear="left"></br>
&nbsp;

**Example:** `<gang>true</gang>`

## policeSpawnParams
### (Default: default parameters)

This setting lets you set an entity regarding percentages on how police cars will spawn and where along with behavior.

**Example:** `<policeSpawnParams>CE17D20300000000</policeSpawnParams>`

For more information, consider checking reference id `832B9A0300000000` within `archetypes.entities.bin` inside the game.

## arrestConditions

### (Default: Default arrest conditions, 30km maxSpeedForArrest, 2.5 second arrest timer, 12.5 distanceForArrest)
This setting sets custom parameters for arrest conditions.

Start by making an arrestConditions element inside the root element.

```xml
<root>
	<arrestConditions>
		<!-- settings go here -->
	</arrestConditions>
</root>
```

### maxSpeedForArrest
#### (Default: 30.0)

This is the max speed in kilometers the player can be where the game will consider them "being arrested" (the countdown).

**Example:** 
```xml
<arrestConditions>
	<maxSpeedForArrest>50</maxSpeedForArrest>
</arrestConditions>
```

### arrestTimer
#### (Default: 2.5)

Sets the amount of time a player has to evade arrest when the timer begins.

**Example:** 
```xml
<arrestConditions>
	<arrestTimer>5.5</arrestTimer>
</arrestConditions>
```

### maxDistanceForArrest
#### (Default: 12.5)

Sets the range the player is from a police car that is considered an "under arrest" range.

**Example:** 
```xml
<arrestConditions>
	<maxDistanceForArrest>30</maxDistanceForArrest>
</arrestConditions>
```

### minPoliceArrest
#### (Default: 1)

Sets the amount of police cars required to be in range to trigger an arrest.

**Example:** 
```xml
<arrestConditions>
	<minPoliceArrest>2</minPoliceArrest>
</arrestConditions>
```

### arrestDistanceFromRoadBlock
#### (Default: 10.0)

Sets the range the player can be from a road block that can trigger an arrest.

**Example:**
```xml
<arrestConditions>
	<arrestDistanceFromRoadBlock>20</arrestDistanceFromRoadBlock>
</arrestConditions>
```
