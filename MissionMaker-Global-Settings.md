# Global Settings

These settings apply to every type of mission no matter the type with few exceptions.

## internalName
### (REQUIRED, no default)

The name the game will use as an identifier along with it being an identifier to other aspects of the mission maker.

Because it is not a name players will naturally see, it is advised to make this a very unique name.

> [!TIP]
> Try including your username, current date, and an index as these are good ways to make it unique.

**Example:** `<internalName>FTIW_TestMission20260508_1</internalName>`

## name
### (Default: NO_LOCA_\<internalName>)

The name of the mission people will see when playing it.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/internal-name.png" align="left" width="350">
<br clear="left"></br>

> If none is provided it uses your internal name.

**Example:** `<name>The Best Mission</name>`

## description
### (Default: "Made with FTIW's Mission Tool")

Set's a description seen on a separate tab of the mission.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/description.png" align="left" width="350" >
<br clear="left"></br>

**Example:** `<description>Take part in this quick race in Detroit.</description>`

## missionType
### (Default: race)

Sets the type of mission that will be played.

Valid options are:

- race
- time_trial
- a_to_b
- time_attack
- escape
- collect
- takedown
- drift_trial
- drag_trial
- monster
- stunt_race

**Example:** `<missionType>race</missionType>`

## missionClass
### (Default: faction)

Sets if the mission is either a story mission, faction mission, or calling all units mission. 
Valid options are:

- story

- chained_story (The only difference between this and story is the icon on the map.)

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/chained_story.png" align="left" width="90" >
<br clear="left"></br>

- faction

- fake_faction (Behaves exactly like a story mission with a faction icon on the map.)

- cau (calling all units)

**Example:** `<missionClass>story</missionClass>`

## duration
### (Default: short)

Sets the duration on the HUD for faction missions.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/duration.png" align="left" width="500" >
<br clear="left"></br>

Each option has a default [reward](#reward) associated with it, but only short, medium, long will show any difference in the HUD.

Valid options are:

- veryshort
- short
- medium
- long
- verylong

**Example:** `<duration>veryshort</duration>`

## gameplayZone
### (Default: midwest)

Sets the region the mission is based in, provides data for a default [hudLocation](#hudLocation) setting, and tells the server what region to reward faction reputation for.

Valid options are:

- midwest
- east_coast
- the_south
- mountain_states
- west_coast

**Example:** `<gameplayZone>east_coast</gameplayZone>`

## vehicleRestrict
### (Default: any)

Sets a spec restriction on what cars or bikes can be allowed in the mission, not setting it will allow any car into the mission.

> [!WARNING]
> AI will not behave as intended in races if restriction is set to any, monster, drift, drag, or fullstock in faction missions.<br>
AI's will display 0 on their level but behave as intended if set as a story mission.

Valid options are:

- any
- fullstock
- street
- dirt
- circuit
- raid
- perf
- monster
- drift
- drag

**Example:** `<vehicleRestrict>dirt</vehicleRestrict>`

## vehicleTypeRestrict
### (Default: none)

Allows you to restrict the mission to cars only, bikes only, or none (allows both types).

Valid options are:

- none
- car
- bike

**Example:** `<vehicleTypeRestrict>none</vehicleTypeRestrict>`  

## policeVehicleRestrict
### (Default: none)

Allows you to restrict the mission to police vehicles only, no police vehicles at all, or none (allows both types).

Valid options are:

- none
- nopolice
- onlypolice

**Example:** `<policeVehicleRestrict>none</policeVehicleRestrict>`  

## movie
### (Default: None, mission will go straight into [ttog](#ttog) or the mission)

> [!NOTE]
> This should be setup for you via the position grabber.

The movie is an element that shows a certain camera angle and the mission switching to the time of day set.
<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/mws-wiki/mission-maker/completemission2.png" align="left" width="650" >
<br clear="left"></br>

> [!IMPORTANT]
>  This should be set very close to your spawn position otherwise the mission may softlock when loading.

First, make a movie element. Then, inside it add the following:

\<position> (REQUIRED, no default) - The location the camera should be in. Takes an XYZ value.

\<yaw> (Default: 0) - The angle of the camera from left to right.

\<pitch> (Default: 0.0) - The angle of the camera from up to down.

\<roll> (Default: 0.0) - The rotation of the camera itself. Ex: turning your head 90 degrees on it's side.

**Example:**

```xml
<root>
	<movie>
		<position>6505.5425,56727.758,151.5016</position>
		<yaw>356</yaw>
		<pitch>50.224697</pitch>
	</movie>
</root>
```

## predefinedMovieMovement
### (Default: static cam)

Setting a path to a .bac file will let you set the motion of the movie, not putting this will have the camera static during the movie.

> Making new .bac files is beyond the scope of this wiki.

**Example:** `<predefinedMovieMovement>cinematics\02_missions\generated\dlc_ivt-wks-000091_20150408_111548_movie_missioncam.bac</predefinedMovieMovement>`

> [!NOTE]
> The .bac used in the example is already set as the default (static cam).

## missionLocation
### (Default: spawnPosition)

> [!NOTE]
> This should be setup for you via the position grabber.

Sets the location of your mission on the map.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/chained_story.png" align="left" width="90" >
<br clear="left"></br>

Takes an XYZ value.

**Example:** `<missionLocation>6505.5425,56727.758,151.5016</missionLocation>`

## spawnPosition
### (REQUIRED, no default)

> [!NOTE]
> This should be setup for you via the position grabber.

Sets the location of where you and any bots will spawn when the mission starts.

Takes an XYZ value.

**Example:** `<spawnPosition>6505.5425,56727.758,151.5016</spawnPosition>`

## spawnYaw
### (Default: 0)

> [!NOTE]
> This should be setup for you via the position grabber.

Sets the rotation of your spawn position.

**Example:** `<spawnYaw>180</spawnYaw>`

## preMissionBlurb
### (Default: blurb based on [missionType](#missionType))

This sets a custom message to show up in the top left of the movie if one is set. 

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/premissionblurb.png" align="left" width="650" >
<br clear="left"></br>

**Example:** `<preMissionBlurb>WIN THE RACE</preMissionBlurb>`

## objectiveReminder
### (Default: reminder based on [missionType](#missionType))

Sets a custom message at the top left of the screen during the mission. 

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/objective-reminder.png" align="left" width="360" >
<br clear="left"></br>

**Example:** `<objectiveReminder>REMAIN IN FIRST</objectiveReminder>`

## hudLocation
### (Default: Based on [gameplayZone](#gameplayZone) set)

Sets a custom message for the location if a movie is present.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/hud-location.png" align="left" width="650" >
<br clear="left"></br>

**Example:** `<hudLocation>NOWHERE</hudLocation>`

## medalPoints
### (Default: story mission medal points)

Set the amount of points required for each medal tier in story missions, in order with bronze, silver, gold, and platinum.

**Example:** `<medalPoints>100,200,500,1000</medalPoints>`

100 - Bronze

200 - Silver

500 - Gold

1000 - Platinum

## hidden
### (Default: false)

Hides the mission on the map if set to true. This is useful if this mission is part of a chained mission.

> [!NOTE]
> Chained missions involve the next mission playing immediately after completing previous missions and are usually hidden.

**Example:** `<hidden>false</hidden>`

## reward
### (Default: Faction reward based on [duration](#duration) set)

Let's you set a custom reward entity if you wish to specify manual multipliers for xp, money and rep given.

**Example:** `<reward>7CBE920700000000</reward>`

## missionTime
### (Default: 12:00 PM)

Sets the time of day the mission will take place on using military time.

**Example:** `<missionTime>14:00</missionTime>` for 2:00 PM

**Example:** `<missionTime>4:00</missionTime>` for 4:00 AM

## timeEvolve
### (Default: false)

Setting this to true will have the time of day progress when playing the mission. Keeping this false freezes time at the set missionTime.

**Example:** `<timeEvolve>true</timeEvolve>`

## freedriveTime
### (Default: false)

Takes the time of day in freedrive and sets it for the mission. 

> [!NOTE]
> Overrides [missionTime](#missionTime).

**Example:** `<freedriveTime>true</freedriveTime>`

## weather
### (Default: Regional weather based on location)

With an entity, sets the weather that the mission will use.

> [!WARNING]
> Setting a weather will potentially make the region the mission is in look incorrect due to the override.

> [!NOTE]
> A handful of weather entities have been provided via `PRESET - weathers.txt` found within the Assets folder of this tool.

**Example:** `<weather>6B32930700000000</weather>`

## minimumLevel
### (Default: 1)

Sets the minimum level required for the mission to unlock.

> [!WARNING]
> Due to a game bug, missions only detect if the player is up to level 50. Any minimumLevel set above that will incorrectly state the player does not meet the required level even if they do.

**Example:** `<minimumLevel>1</minimumLevel>`

## missionLevel
### (Default: 20)

Sets the level of the actual mission including vehicle number recommendations (for story missions).

**Example:** `<missionLevel>20</missionLevel>`

## oneshot
### (Default: false)

Setting this to true will make it so once the mission is finished, it will vanish from the map. Keeping it false will keep it on the map even after it's been completed.

**Example:** `<oneshot>false</oneshot>`

## missionRequirements
### (Default: none)

With this setting you can add several different missions that are a requirement for unlocking it.

> [!IMPORTANT]
>  Faction missions **cannot** be locked behind a requirement **nor** can faction missions be the ones to unlock other missions as that information is not saved. This only works between **story** missions.

Make a `missionRequirements` element along with elements inside it either named `id` or `name`.

- **id**: Let's you set an entity for missions that are not yours, such as existing story missions.

- **name**: Let's you set an internal name as a required mission for missions you created.

**Example:**
```xml
<root>
	<missionRequirements>
		<id>A37D840700000020</id>
		<name>FTIW_TestMission20260509_2</name>
	</missionRequirements>
</root>
```

## nextMission
### (Default: none)

Setting this to any mission's internal name will chain the mission, making whatever mission written here automatically start after the main mission ends.

> [!WARNING]
> This can be finicky. On testing, time attacks could not chain into collect missions, so do test this system out first to ensure every mission you wish to be chained does get chained.

**Example:** `<nextMission>FTIW_TestMission20260509_3</nextMission>`

## hudImage
### (Default: none)

Sets an optional image beside the description. 

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/hud-image.png" align="left" width="300" >
<br clear="left"></br>

To have this setup, convert a 1:1 image into a DXT5 DDS image and name it anything (example uses logo.dds).
> Tested resolutions are 128x128, 256x256. Stick with resolutions that are in the power of two such as 128x128, 512x512, etc.

Once converted into a DDS image, place it inside the root of your mission folder (do not place it into sub-folders).

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/logo-dds.png" align="left" width="550" >
<br clear="left"></br>

Then, add `<hudImage> <name of file.dds> </hudImage>` to your mission.

**Example:** `<hudImage>logo.dds</hudImage>`

## hudInfo
### (Default: defaultleft)

hudInfo let's you set the visual layout of the mission level and forced difficulty of the mission.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/hud-info-veryhard.png" align="left" width="350" >
<br clear="left"></br>

> Example of `veryhard`

> [!NOTE]
> This only affects the HUD and does not alter the actual difficulty.

Valid options are:

- **defaultleft**: (default layout)
- **easy**: (mission labelled easy and no vehicle level)
- **hard**: (mission labelled hard and no vehicle level)
- **veryhard**: (mission labelled very hard and no vehicle level)
- **emptyleft**: (removes difficulty and recommended vehicle level completely)

**Example:** `<hudInfo>veryhard</hudInfo>`

## music
### (Default: none)

> [!IMPORTANT]
> This setting applies to all **but** drag trials and monster missions.<br>Takedown faction missions may not turn off the radio properly.

By setting an entity referencing music, you can have custom music playing through the mission.

> [!NOTE]
> To add completely custom music, consider using [TuneinCrew](https://github.com/Telonof/TuneinCrew) while using the --entities option. This will produce a minimal mod to get the songs in-game along with a `<name of mod>_map.json` which provides entities along with the names associated with them.

 Example _map.json:
```json
{
"00015F53504D4600": "Test Song"
}
```
&nbsp;

**Example:** `<music>00015F53504D4600</music>`

> Entity does not exist in base game.

## Props
### (Default: none)

> [!NOTE]
> Most of this should be setup for you via the position grabber.

Props are objects that can be placed anywhere within the mission that are not baked into the world.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/prop.png" align="left" width="550" >
<br clear="left"></br>

To start: Make a \<props> element, then a \<prop> element inside it for each prop you want.

```xml
<root>
	<props>
		<prop>
			<!--prop 1-->
		</prop>
		<prop>
			<!--prop 2-->
		</prop>
	</props>
</root>
```

For each prop, there is a position setting, a yaw, pitch, and roll setting. For more information on these settings, read the [movie setting](#movie).

Finally, there is an `object` setting which contains an entity referencing the object that should spawn. 

> [!NOTE]
> For examples of valid objects, head into `PRESET - vehicles.txt` inside the Assets folder of this program, each vehicle there can be used as a prop. <br> `PRESET - props.txt` inside the Assets folder also contains a handful of props.

**Example:**

```xml
<root>
	<props>
		<prop>
			<yaw>27</yaw>
			<object>943A940700000000</object>
			<position>9804.056,50948.78,294.63354</position>
		</prop>
	</props>
</root>
```

## maxTimePoints
### (Default: Depending on missionType set, usually 20000)

Setting this will restrict the amount of points someone can earn with the base time on finish. This can be useful if you wish for the player to only get platinum by remaining first the entire way or by not damaging a car.

**Example:** `<maxTimePoints>1000</maxTimePoints>`

## minTimePoints
### (Default: Depending on missionType set, usually 1000)

Setting this will set the minimum amount of points someone can earn with the base time on finish.

**Example:** `<minTimePoints>0</minTimePoints>`

## pointScale
### (Default: 600 seconds)

Sets the maximum amount of time to register for time attacks and point scaling for other types of missions.

### Time Attack
If a player takes longer than the default or set time, it will only register on the results screen whatever is set.

### Stunt Race
If a player takes longer than the default or set time, the mission will end.

### Point Missions (Race/Time Trial/etc)
Sets the decay curve of points earned through the base time points. If player takes longer than set time, game will only award 1000 points.
Player will lose much more points the closer they are to going over the set time.

**Example:** `<pointScale>300</pointScale>`

## traffic
### (Default: true)

Setting this to false means traffic will not spawn, true means traffic will spawn.

**Example:** `<traffic>true</traffic>`

## trafficRate
### (Default: Depending on missionType set)

Setting this will set the rate of traffic with a float.

**Example:** `<trafficRate>0.2</trafficRate>` (20% rate, number can go above 100%)

## ttog
### (Known as: Three Two One Go, Default: Either none or preset by [missionType](#missionType))

> [!IMPORTANT]
> This setting applies to all **but** takedown and escape.<br>Not every ttog will work with monster missions.

Three two one go's, or what will be abbreviated as ttog's, are entities that set the cutscene you see putting the cars into position along with a countdown starting the race.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/ttog.png" align="left" width="550" >
<br clear="left"></br>

> [!NOTE]
> A handful of ttog entities have been provided via `PRESET - ttog.txt` found within the Assets folder of this tool.

**Example:** `<ttog>615E870700000000</ttog>`

## loanCar
### (Default: none)

> [!IMPORTANT]
> This setting applies to all **but** time attack and stunt race.

This setting forces the player to drive a certain car for that particular mission with an entity.

The car does not travel between chained missions unless the loan car setting is set in those ones as well.

Upgrade parts will apply to whatever car entered the mission originally.

> [!NOTE]
> A list of preset car entities are provided via `PRESET - vehicles.txt` and `PRESET - traffic vehicles.txt` found within the Assets folder of this tool.

**Example:** `<loanCar>0774870700000000</loanCar>`

## rewardMovie
### (Default: Default reward movie settings)

This setting has several sub-settings that allow you to customize the reward movie seen at the end of every mission.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/global/reward-movie.png" align="left" width="550" >
<br clear="left"></br>

First, make a \<rewardMovie> element like so:
```xml
<root>
	<rewardMovie>
	</rewardMovie>
</root>
```

If you wish to set a custom position the reward movie will show, add a \<position>, \<yaw>, \<roll>, and \<pitch> element to the setting. If none are provided, it will use the position of the last checkpoint or the spawnPosition if no checkpoints are found. For more information on positional settings, read about the [movie element](.#movie).

Then, add the following subsettings to customize it:

- \<cutscene> (Default: 5BD86A0700000000) - Sets the finishing cutscene entity played when crossing a finishing line. If set to `none` no cutscene will play.

- \<keepMultiplayerWait> (Default: false) - Setting this to true means when the cutscene entity is changed, you have the option to keep the multiplayer wait animation that plays right after, rather than defaulting to being removed.

- \<rewardView> (Default: Default reward view seen in image above) - Sets the view when xp and money is given at the end with an entity. If set to `none` the view will be of your last camera when the mission finishes.

**Example:**
```xml
<root>
	<rewardMovie>
		<position>0,0,0</position>
		<yaw>176</yaw>
		<cutscene>none</cutscene>
		<rewardView>none</rewardView>
		<keepMultiplayerWait>false</keepMultiplayerWait>
	</rewardMovie>
</root>
```

## damageRatio
### (Default: 0.5 if A to B, 0.0 otherwise)
This sets the damage multiplier each time the player hits an object. The higher the number the more damage collisions deal.

> [!NOTE]
> For non A to B missions, health will not be shown and instead is invisible. Once the health depletes to 0 the mission fails.

**Example:** `<damageRatio>0.7</damageRatio>` (can go over 1)
