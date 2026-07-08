# Checkpoint Settings
Checkpoints are used in every mission type but collect, escape and drift trials.

Most settings will be located inside a \<checkpoint> element. Each checkpoint is inside a \<checkpoints> element, and the order you put the checkpoints in is the order they will appear in-game.

**Example:**
```xml
<root>
	<offroadRacingLine>true</offroadRacingLine>
	<hideRacingLine>false</hideRacingLine>
	<respectWay>true</respectWay>
	<useDirtRoad>false</useDirtRoad>
	<useShortcut>true</useShortcut>
	<checkpoints>
		<checkpoint>
			<!-- settings will go here -->
			<position>0,0,0</position>
			<yaw>270</yaw>
		</checkpoint>
	</checkpoints>
</root>
```

Each checkpoint also reads a \<position>, \<yaw>, \<pitch>, and \<roll> setting. It is recommended to keep pitch and roll 0. For more information on these, read the [movie setting](./MissionMaker-Global-Settings#movie).

## Notes

Here are some important notes regarding checkpoint placement which may be useful to know for your mission.

- When making lapped races, put the finish line as the first checkpoint. This is because the game hides the first checkpoint until you complete one lap and treats the 2nd checkpoint as the first one.
- When setting the finish line, make sure it is either ahead or before the starting grid to avoid bots from getting confused on spawn.
- When making time trials, consider putting an invisible checkpoint right at the beginning to get the game to compute the distance as it only start computing when you approach a checkpoint.
- If you find bots teleporting when attempting to enter a tunnel in New York, place at least 1 checkpoint inside the tunnel using a negative yaw. `306 -> -306`
- Some jumps may have the bots freak out.
- Certain sections of the map the bot will see as a wall rather than a straight forward path such as a bridge in Redwood park and hollowed out trees in the West Coast.
- The ski jump is not a valid path for bots.
- Checkpoints can be placed in A to B missions, but will have the GPS only route to the next checkpoint rather than route ahead.
- Some bridges may have the checkpoints go through them such as the small ones down in the swampy regions. Consider putting checkpoints before and after the bridges.

## offroadRacingLine
### (Default: false)

There is four options regarding this setting.

- `false` - Has the racing line favor roads.
- `true` - Will have the racing line (and bots) pick the shortest distances between checkpoints.
- `aggressive` - Will have the racing line pick the absolute shortest distances even if it has you barrelling down a mountain the wrong way.
- `partial` - Will occasionally have the racing line suggest cutting across the road.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/checkpoint/racing-line.png" align="left" width="500" >
<br clear="left"></br>

> Left side shows racing line set to false, right side shows true, notice it aims for the invisible checkpoint instead of the next checkpoint.

**Example:** `<offroadRacingLine>false</offroadRacingLine>`

## hideRacingLine
### (Default: false)

Setting this to true will hide the racing line and/or 3d ribbon visually, but will still have any changes made to it via `offroadRacingLine` or the settings below it apply.

**Example:** `<hideRacingLine>true</hideRacingLine>`

## respectWay
### (Default: true)

Setting this to false will have the GPS attempt to form a path via any road it can. Keeping this true will have the GPS respect the rules of the road such as suggesting the player to take the proper on ramp onto a highway.

**Example:** `<respectWay>true</respectWay>`

## useDirtRoad
### (Default: true)

Setting this to false will have the GPS prefer asphalt to get to the next checkpoint unless the only way getting to the next checkpoint is by going on a dirt road. True will have the GPS use dirt roads to find the fastest way to the next checkpoint.

**Example:** `<useDirtRoad>true</useDirtRoad>`

## useShortcut
### (Default: true)

Setting this to false will have the GPS ignore any road shortcuts to get to the next checkpoint unless the only way getting to the next checkpoint is by going on it. True will have the GPS use shortcuts to find the fastest way to the next checkpoint.

**Example:** `<useShortcut>true</useShortcut>`

## useJump
### (Default: true)

Setting this to false will have the GPS ignore any road jumps to get to the next checkpoint unless the only way getting to the next checkpoint is through them. True will have the GPS use jumps in the road to find the fastest way to the next checkpoint.

**Example:** `<useJump>true</useJump>`

## unlock
### (Default: The next checkpoint)

This lets you set what checkpoints unlock upon clearing the checkpoint this setting is applied in.

Using numbers separated with commas, you can set specifically what checkpoints in the checkpoint list will unlock.

You can also set multiple checkpoints that will unlock. Bots will choose whichever one in the unlock list comes first. 4,2 means bots will choose the 4th checkpoint in the list to go for.

If set to `none`, the checkpoint pathing will end on the checkpoint this is set, making it act as a finish line. Multiple finish lines are allowed.

> [!IMPORTANT]
> When using this setting in races with bots, all paths must have an equal amount of checkpoints. If one path has less than the other the finish line will not work if it detects the bots with a higher cleared checkpoint count.

**Example:**
```xml
<checkpoint>
	<unlock>2,4</unlock>
	<!--Unlocks the 2nd and 4th checkpoint in the list-->
</checkpoint>
```

> [!NOTE]
> Every setting after this should be setup for you with the position grabber.<br>It is still highly recommend you read the rest of the page as it has very useful info.

## snap
### (Default: true)

Setting this to true will attempt to snap the checkpoint to the ground. It's range is short so putting a checkpoint high in the sky most likely will not snap it back to the ground.

**Example:**
```xml
<checkpoint>
	<snap>true</snap>
</checkpoint>
```

## invisible
### (Default: false)

Invisible checkpoints are by far **the most important aspect** to races and to a lesser extent time trials.

### Races
In races, these serve as the checkpoints you don't see or have to clear, but guides your racing line and more importantly, guides the bots.

By neglecting to put checkpoints relatively close to each other, you may find bots simply teleporting to the next non-invisible checkpoint. 

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/github-wiki/mission-maker/checkpoint/teleport.png" align="left" width="650" >
<br clear="left"></br>

> Mission just started and the bots immediately teleported.

This is not an issue if you put regular checkpoints very close to each other, but if you wish to space out your checkpoints, putting invisible checkpoints in-between will guide the racing line exactly how you wish the race to go.

The game will normally pick the shortest path to the next checkpoint, so you may encounter cases where the racing line encourages you and the bots to go in a completely different direction you hoped it would go if no invisible checkpoints are placed.

Invisible checkpoints are also useful for when the player (and bots) use back-on-track. Without invisible checkpoints, the game may put you back at a previous checkpoint you cleared which could be kilometers away. With invisible ones set it'll choose those checkpoints instead.

They also are used to calculate positioning in races. If you choose to have checkpoints very spaced out, you may find the racer list not updating your positions correctly as they only calculate when racers are in distance of any kind of checkpoint.

### Time Trials
In time trials, invisible checkpoints have the same benefit as back on tracks and racing lines, but they can also be useful as replacements to regular checkpoints.

Say you wish to have particular timing on a mission, and you find you cannot clear the time between
two certain checkpoints. Rather than having to reset the timings of the mission (especially problematic when 3/4'ths of your mission already work with the current timing set), you can simply make the checkpoint you cannot clear invisible and the invisible one visible.

This moves the checkpoint without having to go in and grab a brand new position, so having plenty of invisible checkpoints is a great way to have backups if some do not work as intended.

> [!IMPORTANT]
> Do not set them to invisible for takedown events, all checkpoints will already be invisible to the player.

**Example:**
```xml
<checkpoint>
	<invisible>true</invisible>
</checkpoint>
```

## width
### (Default: 10.0)

Using a float, sets the width of the checkpoint.

**Example:**
```xml
<checkpoint>
	<width>10</width>
</checkpoint>
```

## height
### (Default: 10.0)

Using a float, sets the invisible bounding box height of the checkpoint.

**Example:**
```xml
<checkpoint>
	<height>10</height>
</checkpoint>
```
