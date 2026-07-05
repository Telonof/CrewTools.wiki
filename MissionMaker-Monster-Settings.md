# Monster Settings

## instantStart
### (Default: false)

Setting this to true instant starts the race after any movie cutscene, this overrides any [ttog](./MissionMaker-Global-Settings#ttog) set.

**Example:** `<instantStart>false</instantStart>`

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

## jumpPointsPerSecond
### (Default: 150.0)

Sets how much points are awarded per second in the air.

**Example:** `<jumpPointsPerSecond>50</jumpPointsPerSecond>`

## time
### (Default: 300.0)

Sets the amount of time given to complete the mission.

**Example:** `<time>60</time>`

## targets
### (Default: no targets)

These are the point targets players will destroy during the mission.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/monster/targets.png" align="left" width="550" >
<br clear="left"></br>

> [!NOTE]
> Target positions can be obtained by setting down generic points with the position grabber and using their location data.

Start by making a \<targets> element, then a \<target> element for each target you want placed down.

**Example:**
```xml
<root>
	<targets>
		<target>
			<!-- Position data goes here -->
		</target>
	</targets>
</root>
```

Each target requires a \<position> setting with xyz coordinates, and optional \<yaw>, \<roll>, \<pitch> settings.
For more information, read the [movie setting](./MissionMaker-Global-Settings#movie).

On top of that, each target also accepts a category to assign it to.

\<type> (Default: bronze) - Sets the type of target to break.

Possible options are:
- bronze (100 points)
- silver (500 points)
- gold (1000 points)
- platinum (5000 points)

> [!WARNING]
> Gold targets may end up in the ground despite the Z coordinate being correct. Consider upping the z coordinate if that happens, it is **very** strict on it's height in relation to the player. It may need to be slightly in the ground to register if placing a target on the road.

**Example:**
```xml
	<target>
		<type>gold</type>
		<yaw>27</yaw>
		<position>9804.056,50948.78,294.63354</position>
	</target>
```

## respawnTimes
### (Default: no respawns)

This sets the respawn timer in seconds for each category letting the player recollect certain target types.

First, make a \<respawnTimes> element:

```xml
<root>
	<respawnTimes>
	</respawnTimes>
</root>
```

Then add the following sub-settings for each specific target type:
- \<bronze> (Default: -1.0)
- \<silver> (Default: -1.0)
- \<gold> (Default: -1.0)
- \<platinum> (Default: -1.0)

**Example:**
```xml
	<respawnTimes>
		<bronze>10</bronze>
		<silver>20.5</silver>
	</respawnTimes>
```
