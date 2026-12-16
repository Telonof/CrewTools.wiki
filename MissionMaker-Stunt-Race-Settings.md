# Stunt Race Settings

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

## laps
### (Default: 1)

Setting this above 1 will allow the player go through multiple rounds of the race before it ends.

**Example:** `<laps>2</laps>`

## jumpPointsPerSecond
### (Default: 150.0)

Sets how much points are awarded per second in the air.

**Example:** `<jumpPointsPerSecond>50</jumpPointsPerSecond>`

## wheeliePointsPerSecond
### (Default: 0.0)

Sets how much points are awarded per second while doing a wheelie.

**Example:** `<wheeliePointsPerSecond>50</wheeliePointsPerSecond>`

## initialTime
### (Default: 30.0)

Sets the amount of time given at the start of the mission in seconds.

**Example:** `<initialTime>50</initialTime>`

## setTime
### (Default: 30.0)

For each checkpoint, the mission can decide what the time should be set as. An example is shown below. When a player clears the first checkpoint, the timer will be set to 20 seconds regardless if the time before it before was lower than 20 seconds or higher.

**Example:**
```xml
<root>
	<checkpoints>
		<checkpoint>
			<invisible>false</invisible>
			<position>0,0,0</position>
			<!--Set the timer to 20 seconds once this checkpoint is cleared-->
			<setTime>20</setTime>
		</checkpoint>
	</checkpoints>
</root>
```
