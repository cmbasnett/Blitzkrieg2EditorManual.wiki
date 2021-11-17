# Creating a new map
You can create a new map in two different ways: 

1. Using the command **New** in the **File** Menu (recommended for beginners).

[[/images/image-039.png]]

In this case a new map is created automatically in `Custom/Mission` of `MapInfo` table.

[[/images/image-040.png]]

2. Using the commands list calling by right-click in `MapInfo` table (recommended for experienced users only).

[[/images/image-041.png]]

In the commands list choose **New Object** for creating a new map. 

In both cases when creating a new map a window with the main parameters opens.

[[/images/image-042.png]]

Property | Description
---------|------------
Name | enter the name for the new map 
Size X, Size Y | these parameters define the relative sizes of the map. For changing these values left-click in the column Value of the corresponding row. Choose the value in the jump-menu. 
Season | choosing the season for the map or the scene. This parameter defines the set of textures for terrain, flora and other objects, characterizing the scenery. For changing this value left-click in the column Value of the corresponding row. Choose the value in the jump-menu. 
Daytime | choosing the time of day for the map. This parameter defines the characteristics of the light. For changing this value left-click in the column Value of the corresponding row. Choose the value in the jump-menu.  
Players | defines the number of the players and sides they play for.

## THE RULES OF CHOOSING THE PLAYERS

You can add or remove players from the list, always following the two rules:

1. The user always plays for the zero player (in single player missions) 
2. The neutral side always plays for the player last in the list 

[[/images/image-043.png]]

> Important note: if these rules are not kept when choosing the players for the map created – such map will function incorrectly.

For every player in the list the side he plays for should be defined. For that left-click in the column Value of the corresponding row and press ellipsis to choose the side.

You will see the list of sides available to be chosen 

[[/images/image-044.png]]

Choose the side required and press OK. 

> The neutral side is needed for placing such objects, which, according to the designer’s conception, must not belong to any side (for example, the cannon on the map that can be captured) or must be invisible for all players.

If you do not choose the side for one of the players, in the status line you will see the reminder, that the field defining the side for the player should be filled.  

[[/images/image-045.png]]

If you are creating a map for a multiplayer game, there is no difference, which side is assigned for the player, as at the beginning of the multiplayer game the players choose the side they play for by themselves. However, do not forget to put the neutral player even when creating a multiplayer map. 

For completing the creation of the new map – press **OK**.

# MapInfo

## Setting the main parameters of the map
Every map has a number of parameters, set by the map’s properties (besides of doubling the other setting means). In this section the map’s parameters are considered. Setting the player’s parameters is considered in Chapter 00-00 The parameters of the player. 

[[/images/image-045.png]]

To switch to the map’s properties choose file `mapinfo.xdb` in the folder with your map’s name in the `MapInfo` table. 

[[/images/image-046.png]]

Or use the command Properties in the Object menu and the appropriate toolbar. 

In the Selection Property Window you will see the information on the map’s properties. 

[[/images/image-047.png]]

Further some parameters which draw attention when creating a new map will be explained. 

The other map’s properties parameters are either default, i.e. do not require to be changed when creating a new map, or informational.

# Setting the weather

The weather on the map (in particular atmospheric precipitates), besides visual design of the map and giving the natural atmosphere to the game, influences the air forces and ground units’ field of vision. For example, if it is raining or snowing on the map, you cannot call air forces as the support, and the aircraft, which are already on the map, when it starts raining, immediately leave the map.

All the types of the weather are set in the **Weather** parameters group. 

[[/images/image-048.png]]

## `WindDirection`
Defines the wind direction in degrees from Y datum line. This parameter influences the behaviour of the trees and the direction the white surfs are coming from on the sea surface (in case there is a coastline on the map).
## `WindForce`
Defines the strength of wind. If it is equal to 0 – there is no wind.
## `WeatherPeriod`
Defines, how often the weather on the map changes from fine (by default) to nasty. When the weather is changing the effect chosen with the help of Visuals is shown (see below). Specified in seconds.

If the value=0 is set, the weather does not change and remains fine all the time.

> Important Note: If the value is nonzero, but at the same time the nasty effects are not set in Visuals, anyway, the game will count the periods of changing the weather, and at the moment when the weather will be considered nasty, units will react at it in an appropriate manner (the air force will not fly to the call etc.), even though there are no visual effects shown.

## `WeatherPeriodRandom`
Defines what number of seconds, selected randomly from the set range, is added to the period, set in `WeatherPeriod`. It is done to make the weather changing periods uneven. Specified in seconds. 

## `Visuals`
This parameter defines the weather on the map. If this parameter has not been valued (the field Value is left empty), there will be no visual effects of the nasty weather shown, even though the weather changes. 

You can choose  rainy weather with thunderstorms or without it, a snowstorm or a sand-storm (depending on the map’s setting).

# The parameters of the map
## `MapDesignerFileRef`
If you are planning to spread your map among your friends or in the Internet, do not forget to indicate your personal information. For that use the parameter MapDesignerFileRef in the map’s properties.
## `Season`
The season influences the choice of textures for terrain, different objects (including units), flora etc. Also, the season chosen or the scene of action (in case it is Asia or Africa) influences some available patterns of automatic generating the surface in the tab Fields of Terrain Section.
## `DayTime`
The daytime has a certain influence on gameplay – for example, when `DAY_NIGHT` is chosen – the ground units’ field of vision is restricted. 
 
Also, depending on daytime, the state of headlights and lamps changes (on/off). 

The same parameter can be set when creating a new map.

## `LocalizedNameFileRef`
the name for your map. 

## `LocalizedDescriptionFileRef`
the short description of the map. 

## `LoadingDescriptionFileRef`
the more detailed description of the map, displayed when loading pwl file.   

## `LoadingPicture`
the hyper screenshot, displayed when loading the level. (for details see Chapter 6-01 Hyper screenshot) 

## `ScriptMovies`
the parameters and settings of the movies on the game’s engine. (for details see Chapter 6-06 Script Movie) 

## `FinalPositions`
the points, which will be automatically shown when winning or losing. (for details see Chapter 5-04  Final Positions) If the parameters FinalPosition are not defined – at the end of the mission the point, where the player completed the mission, will be displayed.

## `Objectives`
the list of objectives and their main parameters. (for details see Chapter 5-15 – Objectives)
 
## `Music`
specifies playlists for performing during the mission. (for details see Chapter 6-03 Music) 

## `ScriptEffects`
is not used