# A To B Settings

> [!IMPORTANT]
> This is considered a police mission. As such, every setting **aside from** `policeBehavior`, `policeSpawnParams`, and `superFast` in `policeCars` can be applied from [Escape Settings](./MissionMaker-Escape-Settings).<br>Do read that page for more settings regarding police customization inside A to B missions.

## time 
### (Default: 0.0, no timer)

Sets the amount of time a player has to finish the mission in seconds.

**Example:** `<time>180</time>`

## health 
### (Default: false)

Setting this to true will visually show the health bar and fail the mission if the player hits 0.

> [!NOTE]
> To set custom damage, read on the [damageRatio](./MissionMaker-Global-Settings#damageratio) setting.

**Example:** `<health>true</health>`

## carPassenger
### (Default: none)

Lets you set any prop entity as a passenger in the car.

> [!NOTE]
> For examples of valid props, head into `PRESET - props.txt` found inside the Assets folder of this tool which contains a handful of props, including passenger NPC's.

**Example:** `<carPassenger>36AA8D0700000000</carPassenger>`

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
