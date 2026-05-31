# Race Settings

## instantStart
### (Default: false)

Setting this to true instant starts the race after any movie cutscene, this overrides any [ttog](../MissionMaker-Global-Settings#ttog) set.

**Example:** `<instantStart>false</instantStart>`

## fakeBotLevel
### (Default: false)

This setting lets you set the vehicle level the bots will be driving, this is merely for display only and does not affect the actual driving of the bots.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/race/fake-bot-level.png" align="left" width="400" height="350" >
<br clear="left"></br>
&nbsp;

**Example:** `<fakeBotLevel>110</fakeBotLevel>`

## laps
### (Default: 1)

Setting this above 1 will make the player and bots go through multiple rounds of the race before it ends.

**Example:** `<laps>2</laps>`

## finishIn
### (Default: 1)

Setting this above 1 lets the player finish in positions other than 1st. 3 will let 2 bots finish before the player without the mission ending.

> **Fun fact**: Setting this to 0 will make no bot win and when a player crosses the finish the fail screen appears.

**Example:** `<finishIn>2</finishIn>`

## catchupArchetype
### (Default: Stays behind you for long periods, standard catchup parameters)

Using an entity, sets the behavior regarding bot's catchup mechanic.

**Example:** `<catchupArchetype>50B3940700000000</catchupArchetype>`

## startingGrid
### (Default: Default starting grid parameters)

This setting lets you set sub-settings regarding how the startingGrid will work with you and the bots.

> [!IMPORTANT]
> Some [ttog's](../MissionMaker-Global-Settings#ttog) will override some, or all settings within this element. To guarantee these settings are used, consider using ttog's which involve less camera animations and therefore less player and bot placements.


First, make a startingGrid element, then add the following sub-settings to customize it:

- \<startFirst> (Default: false): Sets the player to be at the front instead of the back.
- \<lengthSpacing> (Default: 8.0): Sets the distance between cars in front and at the back of them.
- \<widthSpacing> (Default: 10.0): Sets the distance between cars side-by-side.
- \<botWaitTime> (Default: 6.0): Sets the amount of time bots will wait to go and checkpoints to spawn. If set higher than the ttog's length, bots will be frozen while the player can move. If set less than the ttog's length, bots will move before the player is allowed to. **Most ttog's override this**.
- \<maxCarColumns> (Default: 2): Sets the maximum amount of columns that can be formed by the cars on the grid.

**Example:**
```xml
<root>
	<startingGrid>
		<startFirst>true</startFirst>
		<widthSpacing>8.5</widthSpacing>
	</startingGrid>
</root>
```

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

## policeSpawnParams
### (Default: default parameters)

This setting lets you set an entity regarding percentages on how the police cars will spawn and where along with behavior.

**Example:** `<policeSpawnParams>CE17D20300000000</policeSpawnParams>`

For more information, consider checking reference id `832B9A0300000000` within `archetypes.entities.bin` inside the game.

## arrestConditions
### (Default: Default conditions from escape missions)

This setting sets custom parameters for arrest conditions if police triggers are set.

For information on it's parameters, see the [escape mission's settings](../MissionMaker-Escape-Settings#arrestConditions).

## policeStartTrigger
### (Default: none)

This setting sets an invisible trigger that when entered and exited by a player, police will show up.

First, make a policeStartTrigger element, then add the following sub-settings to customize the trigger.

- \<position> (REQUIRED, No Default): XYZ coordinates where the trigger is.
- \<length> (Default: 10.0): Sets the trigger's size via it's length.
- \<width> (Default: 10.0): Sets the trigger's size via it's width.
- \<depth> (Default: 10.0): Sets the trigger's size via it's depth (z axis).

**Example:**
```xml
<root>
	<policeStartTrigger>
		<position>85415.016,55509.344,194.88431</position>
		<depth>4.5</depth>
	</policeStartTrigger>
</root>
```

## policeStopTrigger
### (Default: none)

This setting sets an invisible trigger that when entered and exited by a player, police will give up their chase on the player.

> [!NOTE]
> If policeStartTrigger is set, this can remain optional if you wish the police to pursue the entire mission.

First, make a policeStopTrigger element, then add the following sub-settings to customize the trigger.

- \<position> (REQUIRED, No Default): XYZ coordinates where the trigger is.
- \<length> (Default: 10.0): Sets the trigger's size via it's length.
- \<width> (Default: 10.0): Sets the trigger's size via it's width.
- \<depth> (Default: 10.0): Sets the trigger's size via it's depth (z axis).

**Example:**
```xml
<root>
	<policeStopTrigger>
		<position>85415.016,55509.344,194.88431</position>
		<depth>4.5</depth>
	</policeStopTrigger>
</root>
```

## bots
### (Default: none)

These settings dictate the bots that spawn, the cars they drive, the behavior they follow, and their names.

First, make a \<bots> element, then a \<bot> element for each bot you want. A maximum of 7 is allowed.

**Example:**
```xml
<root>
	<bots>
		<bot>
			<!--Settings go here-->
		</bot>
	</bots>
</root>
```

### car
#### (REQUIRED, no default)

This references an entity tied to a vehicle and is the car the bot will drive.

> [!NOTE]
> A list of preset car entities are provided via `PRESET - vehicles.txt` inside the Assets folder of this tool.

> [!IMPORTANT]
>  Some cars may travel at traffic speeds due to either the [missionType issue on faction races](../MissionMaker-Global-Settings#vehiclerestrict) or the car having not been equipped with AI data. AI data is possible to equip, but is far more complicated and beyond the scope of this wiki.

**Example:**
```xml
<bot>
	<car>7952840700000000</car>
</bot>
```

### behavior
#### (REQUIRED, no default)

This references an entity tied to how the bot will behave such as max speed, skill level, acceleration ratio, catchup, and more.

> [!NOTE]
> A list of preset bot behaviors are provided via `PRESET - aibehaviors.txt` inside the Assets folder of this tool.

**Example:**
```xml
<bot>
	<behavior>A4F0470700000000</behavior>
</bot>
```

### catchupValue
#### (Default: 1.0)

Unknown, it relates to catchupArchetype but information is hard to document with this setting and changes show very little to no difference.

**Example:**
```xml
<bot>
	<catchupValue>0.2</catchupValue>
</bot>
```

### name
#### (Default: BOT)

Sets the name of the bot driving.

**Example:**
```xml
<bot>
	<name>ALEX</name>
</bot>
```