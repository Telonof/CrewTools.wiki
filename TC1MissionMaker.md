# TC1MissionMaker

Welcome to the mission maker wiki! Here contains every setting along with information about what they do and their importance.

## Before you Begin

### Elements
This wiki is under the assumption you know the basics of an XML file, specifically XML structure and elements. If not, consider searching it up as they are the data method used to create missions. Some helpful links regarding XML structure can be found [here](https://www.w3schools.com/xml/xml_tree.asp) and [here](https://www.w3schools.com/xml/xml_elements.asp).

### Defaults
If any setting has a `Default:` associated with it means you do not have to put the setting at all if the default is what you want.

If you see a .0 associated with a default, it means that setting accepts numbers with decimal places. Example being `10.2`.

If no .0 or .\<any number> is present, the setting does not accept numbers with a decimal place.

### Coordinates
XYZ means the setting takes 3 float values separated by commas as xyz (x is the width on the 2d map view, y is the length on the 2d map view, z is the height, goes up and down).

**Example:** `<coords>5.5,1024.3,164.49261</coords>`

### Entities
Entities are references to data elsewhere. They will look like this when you are working with them: `BE0C020000000000`

They are always 16 in length, and when working with them an invalid entity may produce errors, so ensure they are of a hexadecimal string with a length of 16.

### Race Types
The mission maker offers the following types of missions for creation:
- Race (Lapped or unlapped races going through specified checkpoints against bots of your choosing or by yourself).
- Time Trial (A solo race against a fixed timer with optional increments to the timer by passing through checkpoints).
- A to B (One checkpoint only at the finish, it is up to the player to get there however they want to. Can be offered with a fixed timer, a health bar tied to the car discouraging reckless driving, both or none).
- Time Attack (A stop watched race between checkpoints. The only goal is to set personal records. Offered with a car selection screen before the mission begins).
- Escape (A simple run from the police or enemies. Can be set with the amount of wanted stars the mission will start with, how many police show up when the mission begins, and specific parameters for how the police try to arrest the player).
- Collect (A mission designed to get the player to hit a set amount of crates scattered across the mission with a fixed timer).
- Takedown (Player must take down a car following an invisible checkpoint path before the timer runs out).
- Drift Trial (Within a set amount of time, players have to rack up points by drifting, multipliers are given the longer they can hold a drift).
- Drag Trial (With a set amount of attempts, players have to get the fastest time possible through the means of gear shifting properly).
- Stunt Race (Either lapped or unlapped, the player must get through the checkpoints while performing jumps and/or wheelies to score the highest they can).
- Monster (The player has to attempt to get the highest amount of points possible by smashing into various point boards, points are also awarded for jumps and tricks).

## Setup

One important thing before deciding to go into making missions is **knowing what to make**. The position grabber offered is rudimentary and it can be cumbersome to have to go re-do checkpoints or position gathering over and over.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/mws-wiki/mission-maker/spawnlocation.png" width="1000px" >
<br clear="left"></br>

> You will learn how to use the tool inside [Position Grabber Info](./MissionMaker-Position-Grabber-Info) but the point is having to switch between the command line and game constantly can get tiring especially if you go in without a plan.

By knowing exactly what missions you wish to make, the paths these missions will take, the bots associated with races, the rough time estimates given for time trials/a to b's/takedown's/collect's, the locations of crates, the placement of props, etc. You will save a lot time going back and forth between tools.

**Take some time now and plan out your missions**, layout all the ones you wish to make by checking the game map and marking down points in your head or in screenshots along with the types of missions you wish to make.

### Folder Setup

1. Download the tools [here](../releases) and unzip them. You should see two executables along with an Assets folder.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/mws-wiki/mission-maker/tools.png" align="left" width="500" >
<br clear="left"></br>
&nbsp;

2. Make a folder anywhere. The folder name's will be your mod's internal name. Your mod's internal name should as unique as possible from every other mod. Consider prepending your username before the mod name.
> Remember this is an internal name, not the name people will see on the front of the mod.

<img src="https://github.com/Telonof/CrewTools/blob/main/static/images/mws-wiki/mission-maker/tools2.png" align="left" width="500" >
<br clear="left"></br>
&nbsp;

Now inside the folder you can structure how you want the missions however you wish, the tool will read every .xml file inside any folder. So feel free to make sub-folders, .txt files for notes, etc.

&nbsp;

3. For every mission you wish to make, make an .xml file named whatever and inside it add a \<root> element.
Every setting (element) will be located inside the root element like so unless specified in the examples:

```xml
<root>
	<!--Information will go in here-->
</root>
```

4. Head over to [Position Grabber Info](./MissionMaker-Position-Grabber-Info) to capture positional data, then after head to global settings and any mission specific settings to create your mission. Use the navigation sidebar on the right of this wiki to head to these settings pages. It is recommend you start with [Global Settings](./MissionMaker-Global-Settings).

5. Once all your missions are complete, drag and drop the main folder onto the `TC1MissionMaker` executable. Alternatively open up a terminal and manually put the folder as a argument for the executable. If you are in the terminal and wish to automatically add optional xml's to the mod (such as custom bot configurations), add an additional argument pointing to a folder with those files.

6. Load the generated zip file into [PitCrew](https://modworkshop.net/mod/52455) and press compile. If no zip file is found, check the logs found within `log.txt`
