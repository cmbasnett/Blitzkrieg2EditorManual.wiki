# Creating a mission

Creating a mission – is the process of filling the previously created map with the objects and events, setting up the parameters and objectives, creating the map name, description etc.

In case of single player mission, an important part of the process is setting up the computer opponent (AI General) and scripting the mission.

The experienced users and enthusiasts can link the self-made music play lists to the map for the custom soundtrack. Creating in-game engine movies is also possible.

# Player’s parameters

[[/images/image-103.png]]

The group of parameters Players is responsible for all settings of the playing sides. Further we will consider in details only those parameters, which are not described in the special sections.

Property | Description
---------|------------
`Camera` | Setting the start camera (For details see Chapter 5-03-1 Setting  Start Cameras)
`General` | Setting  AI General   (For details see Chapter 5-08 – AI General)
`PartyInfo` | Choosing the side of the player in the single player game. Also chosen when creating a new map.
`ReinforcementsPoints` | Reinforcements points (For details see Chapter 5-05 Reinforcements)
`ReinforcementsTypes` | The types of reinforcements available in the mission (For details see Chapter 5-05 Reinforcements)
`DefaultRank` | The military rank given to AI General in the single player game or to the player in the multiplayer game.
`DiplomacySide` | Choosing the side of the player. You can between 0,1,2. Teams (and players), assigned as 0 and 1 – are always enemies. At that 0 is always assigned to the user (the side, for which the user will play in the single player game). Accordingly, in the multiplayer game the players who have the same value (0 or 1) will play in one team. “2” is always used to specify the neutral side.
`RecycleTimeCoefficient` | assigns the coefficient of reinforcements recycle time. For example, the standard alert of the reinforcements for call, after calling medium tanks, is 30 seconds. If the coefficient preset is, for example, 0.8, the player’s alert for calling these reinforcements, after calling medium tanks, will be 24 seconds
`ReinforcementCalls` | the number of the reinforcements calls available to the player (For details see Chapter 5-05 Reinforcements)
`LocalizedPlayerNameFileRef` | used for identifying the side as, for example, a historic personality, the user or AI General can play for.
`MPStartPos` | used to mark flags coordinates on the mini-map in the multi-player game (For details see Chapter 5-03-2 Setting  Multiplayer Start Position)
`ScriptReinforcements` | not used
`ScriptReinforcementsTextID` | used to give a name to the units, which can be called by this name in the script afterwards.
`SuperWeapon` | using this parameter you can make the call of the ultimate unit as reinforcement available to the certain side (For details see Chapter 5-05 Reinforcements)

Also, the item `PlayerBonusObject` refers to the player’s parameters, its functions and settings are described in Chapter 00-00 Reinforcements.

# Start Cameras & Multiplayer Start Position

When creating any map, for a single or multiplayer game, you should appoint positions of the start camera for the players.

The start camera defines the position, where the player starts a game, and is set for every player separately.

For the single player game it is reasonable to set the start camera only for Player 0 and in the multiplayer game – for all players, whose positions are specified in the editor.

> At the beginning of the multiplayer game the start positions of one side are distributed randomly between the players of this team.

## Setting Start Cameras

[[/images/image-104.png]]

To set the position of the start camera, choose the tab Start Cameras in the section Gameplay of the toolbar. 

Choose the player, for whom you set the position of the start camera. 

After that orient the view of the map so that you want the player to see it at the beginning of the game. 

Then  press the button Set. The marker, which identifies the position of the start camera for the player, will be displayed on the map in the centre of the visible space. 
 
In the same tab you can choose one of the two variants:

**Set Only Position for Camera** – when setting the start camera only the camera coordinates are saved. Accordingly – the user will start the game in these coordinates with the standard height of the camera. 
**Set All Params For Camera** – when setting the start camera the coordinates and the height of the camera above the map are set.

> All parameters of the start cameras are also displayed in the field Players\Camera in the table of the map properties. Vary them only if you are an experienced user.

## Setting Multiplayer Start Position

In the multiplayer maps properties you should specify the coordinates of the flag, highlighting the start position of the player of the team, if he participates in the game.
 
You can do it varying the value of `MPStartPos` parameter in the parameters group of the player present on the map.

The parameter MPStartPos has only two values – coordinates x and y – it is enough for displaying the flag on the minimap. 

Enter the values of the coordinates of the main (start) reinforcements points or key buildings, belonging to the player, in round figures.

# Final Positions

When creating singleplayer missions it is recommended to show the player, what was the reason for the victory or defeat. I.e. to show the spot on the map or the object, which the player captured / destroyed or, on the contrary, did not defend. Otherwise, after completing the missions the automatic camera shows the spot of the map, which the player saw, when he was completing the mission.

[[/images/image-105.png]]

To do it use the special parameter `Final Positions` in map properties.

> Final Positions – points, which will be automatically displayed in the view of the script movie when the player is winning or losing in the mission.

# Reinforcements

In the mission the Player (or the other participating side) can get the extra mechunits and forces for command. 
 
There are two main ways of transferring units for one side’s control – calling units from the reinforcements pool with reinforcements call interface or transferring units for one side’s control with the script.

Further we will name the units, called by the player from the reinforcements pool, reinforcements, and the units, transferred for the player’s command with the script – bonus units.

The number of the calls and reinforcements types available for every mission cannot be changed during the mission.

[[/images/image-106.png]]

To allow the player to call reinforcements in the game – for every map (mission) reinforcements types and staff, available in this mission, their number and reinforcements respawn points must be indicated.

Also the recycle time coefficient for reinforcements can be given.

Choosing reinforcements types from those available

[[/images/image-107.jpg]]

To choose the reinforcement’s type and staff switch to map properties and find the players’ (sides’) settings present on the map.

Choose the player, whose list of available reinforcements will be edited.

[[/images/image-108.png]]

Choose the line `ReinforcementsTypes`

[[/images/image-109.png]]

Add as many reinforcements as needed – every reinforcement added specifies the type and the staff of the reinforcements group, which can be called. 
 
Left-click in the column Value for the reinforcement needed to specify the type and staff of this reinforcement. 

Press the button with the ellipsis to choose the type of reinforcements from those available or the button new to create a new type of reinforcements. 
 
In case the new type of reinforcements is being created you need to enter its name. For the further setting the reinforcements of this type it is necessary to press the button with the ellipsis (For details of creating the new type of reinforcements see below).

[[/images/image-110.png]]

In the window opened the list of all reinforcements as the tree is displayed. 
 
As qualitative and quantitative units staff has been changed significantly during WW2 all 
reinforcements types in this list are in the folders of missions, chapters and campaigns of the 
corresponding historic periods. 

> Important note: Be careful when using reinforcements assigned for B2 missions! If you change the reinforcement attached to the mission, it will affect the gameplay. So, if you want to change the reinforcements type – first copy it to the other file and only then edit it. 

## Creating your own reinforcements type
Besides reinforcements, created by B2 designers, you can create you own reinforcements types.

[[/images/image-111.png]]

Information on reinforcements and their parameters to be set consist of the following (the 
information given further concerns only the parameters, changing and setting which is 
reasonable):

### Type
In B2 game all units store the experience. After completing the mission the experience, stored by different units is accounted to that TYPE which these units were assigned to. 

For example, if you create a reinforcement and specified its type as LIGHT TANKS, but included assault infantry squads, all experience got by this infantry will be accounted to the type light tanks. As this method is not correct, it is recommended to set up correspondence between the reinforcement’s type and their staff.

> If the unit is on the map initially, the experience saved will also be given to the corresponding reinforcements type. The correspondence table is available in `AIGameConsts`.