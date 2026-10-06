# Takedown Settings

## time
### (Default: 0.0, timer disabled)

Sets the amount of time a player has to complete the mission.

**Example:** `<time>180</time>`

## playerSpawnSpeed
### (Default: 0.0)

Sets the speed of the player's car in kilometers when beginning the mission. (Allows you to have them start the mission already at speed chasing the vehicle.)

**Example:** `<playerSpawnSpeed>60</playerSpawnSpeed>`

## catchupArchetype
### (Default: Attempts to stay in front of you for long durations.)

Using an entity, sets the behavior regarding bot's catchup mechanic.

> [!NOTE]
> A handful of catchup entities are provided via `PRESET - catchups.txt` found within the Assets folder of this tool.

**Example:** `<catchupArchetype>50B3940700000000</catchupArchetype>`

## forceAsphaltForBot
### (Default: false)

Setting this to true will have the bot treat dirt and icy roads as regular asphalt which could help it keep pace.

**Example:** `<forceAsphaltForBot>false</forceAsphaltForBot>`

## botInfo
### (No default)

botInfo is an element containing all information about the vehicle the player has to take down.

First, make a \<botInfo> element inside the \<root> element.

```xml
<root>
	<botInfo>
		<!-- Settings go here -->
	</botInfo>
</root>
```

### car
#### (REQUIRED, no default)

This references an entity tied to a vehicle and is the car the bot will drive.

> [!NOTE]
> A list of preset car entities are provided via `PRESET - vehicles.txt` within the Assets folder of this tool.

> [!IMPORTANT]
> Some cars may travel at traffic speeds due to the car having not been equipped with AI data.
AI data is possible to equip, but is far more complicated and beyond the scope of this wiki.<br>
To see the list of cars in the base game with ai data, check `INFO - ai data.txt` inside the Assets folder of this tool.<br>
To expand the roster of vehicles bots can drive, consider installing the [Bots-a-Plenty](https://modworkshop.net/mod/59385) mod by crewm8.

**Example:**
```xml
<botInfo>
	<car>7952840700000000</car>
</botInfo>
```

### behavior
#### (REQUIRED, no default)

This references an entity tied to how the vehicle will behave such as max speed, skill level, acceleration ratio, and more.

> [!NOTE] 
A list of preset bot behaviors are provided via `PRESET - aibehaviors.txt` within the Assets folder of this tool.

**Example:**
```xml
<botInfo>
	<behavior>A4F0470700000000</behavior>
</botInfo>
```

### health
#### (Default: 1.0)

Sets the health of the vehicle displayed on top of it.

**Example:**
```xml
<botInfo>
	<health>50</health>
</botInfo>
```

### spawnSpeed
#### (Default: 0.0)

Sets the spawn speed of the vehicle in kilometers.

**Example:**
```xml
<botInfo>
	<spawnSpeed>60</spawnSpeed>
</botInfo>
```

botInfo also requires a \<position> setting, and optional \<yaw>, \<pitch>, \<roll>.
For more information on setting these elements, read the description found in the [movie setting](./MissionMaker-Global-Settings#movie).

**Example:**
```xml
<botInfo>
	<position>0,0,0</position>
	<yaw>270</yaw>
</botInfo>
```