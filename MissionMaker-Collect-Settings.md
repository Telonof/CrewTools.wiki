# Collect Settings

## time
### (Default: 60.0)

Sets the amount of time a player has to complete the mission in seconds.

**Example:** `<time>180</time>`

## cratesRequired
### (Default: The amount of crates placed down)

This sets how many crates are required by the player to break in order to finish the mission.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/collect/crates-required.png" align="left" width="820" height="500" >
<br clear="left"></br>
&nbsp;

**Example:** `<cratesRequired>5</cratesRequired>`

## crates
### (Default: no crates)

These are the crates players will destroy during the mission.

> [!NOTE]
> Crate positions can be obtained by setting down generic points with the position grabber and using their location data.

> [!IMPORTANT]
> Crates will not function if placed extremely close to the spawnpoint (The crate in the image above in front of the car is considered invalid.)

Start by making a \<crates> element, then a \<crate> element for each crate you want placed down.

**Example:**
```xml
<root>
	<crates>
		<crate>
			<!-- Position data goes here -->
		</crate>
	</crates>
</root>
```

Each crate requires a \<position> setting with xyz coordinates, and optional \<yaw>, \<roll>, \<pitch> settings.
For more information, read the [movie setting](./MissionMaker-Global-Settings#movie).

**Example:**
```xml
	<crate>
		<yaw>27</yaw>
		<position>9804.056,50948.78,294.63354</position>
	</crate>
```