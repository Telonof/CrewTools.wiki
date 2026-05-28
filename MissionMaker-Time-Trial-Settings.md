# Time Trial Settings

## instantStart
### (Default: false)

Setting this to true instant starts the race after any movie cutscene, this overrides any [ttog](./MissionMaker-Global-Settings#ttog) set.

**Example:** `<instantStart>false</instantStart>`

## initialTime
### (Default: 10.0)

Sets the initial time given for the mission in seconds.

**Example:** `<initialTime>10</initialTime>`

## timePerCheckpoint
### (Default: 10.0)

Sets the amount of seconds given after each checkpoint clear.

**Example:** `<timePerCheckpoint>5</timePerCheckpoint>`

## stars
### (Default: 1)

Sets the amount of wanted stars the player has at the start if police triggers are set.

**Example:** `<stars>3</stars>`

## initCopCount
### (Default: 1)

Sets the amount of police that spawn near the player on trigger.

> [!NOTE]
> Police will still spawn on occasion as the mission progresses no matter the number.

**Example:** `<initCopCount>4</initCopCount>`

## gang
### (Default: false)

If set to true, the cop cars that spawn on trigger and any police visuals will change that to be of enemy members.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/escape/gang.png" align="left" width="250" height="300" >
<br clear="left"></br>
&nbsp;

**Example:** `<gang>true</gang>`

## arrestConditions
### (Default: Default conditions from escape missions)

This setting sets custom parameters for arrest conditions if police triggers are set.

For information on it's parameters, see the [escape mission's settings](./MissionMaker-Escape-Settings#arrestConditions).

## policeStartTrigger
### (Default: none)

This setting sets an invisible trigger that when entered and exited by a player, police will show up.

For information on it's parameters, see the [race example of this setting](./MissionMaker-Race-Settings#policeStartTrigger).

## policeStopTrigger
### (Default: none)

This setting sets an invisible trigger that when entered and exited by a player, police will give up their chase on the player.

> [!NOTE]
> If policeStartTrigger is set, this can still remain optional if you wish the police to pursue the entire mission.

For information on it's parameters, see the [race example of this setting](./MissionMaker-Race-Settings#policeStopTrigger).

## policeSpawnParams
### (Default: default parameters)

This setting lets you set an entity regarding percentages on how police cars will spawn and where along with behavior.

**Example:** `<policeSpawnParams>CE17D20300000000</policeSpawnParams>`

For more information, consider checking reference id `832B9A0300000000` within `archetypes.entities.bin` inside the game.