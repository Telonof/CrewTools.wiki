# Time Trial Settings

> [!IMPORTANT]
> This is considered a police mission. As such, every setting **aside from** `superFast` in `policeCars` can be applied from [Escape Settings](./MissionMaker-Escape-Settings).<br>Do read that page for more settings regarding police customization inside time trial missions.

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

## carPassenger
### (Default: none)

Lets you set any prop entity as a passenger in the car.

> [!NOTE]
> For examples of valid props, head into `PRESET - props.txt` found inside the Assets folder of this tool which contains a handful of props, including passenger NPC's.

**Example:** `<carPassenger>36AA8D0700000000</carPassenger>`

## lappedDistanceCalculation
### (Default: false)

When set to true, the distance calculation at the top left corner of the screen will be more accurate when doing laps on closed circuit tracks.

It is recommended to keep it false when not on lapped tracks as the distance may be inaccurate.

**Example:** `<lappedDistanceCalculation>true</lappedDistanceCalculation>`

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