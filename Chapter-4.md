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

[[/images/image-046.png]]

To switch to the map’s properties choose file `mapinfo.xdb` in the folder with your map’s name in the `MapInfo` table. 

[[/images/image-047.png]]

Or use the command Properties in the Object menu and the appropriate toolbar. 

In the Selection Property Window you will see the information on the map’s properties. 

[[/images/image-048.png]]

Further some parameters which draw attention when creating a new map will be explained. 

The other map’s properties parameters are either default, i.e. do not require to be changed when creating a new map, or informational.

# Setting the weather

The weather on the map (in particular atmospheric precipitates), besides visual design of the map and giving the natural atmosphere to the game, influences the air forces and ground units’ field of vision. For example, if it is raining or snowing on the map, you cannot call air forces as the support, and the aircraft, which are already on the map, when it starts raining, immediately leave the map.

All the types of the weather are set in the **Weather** parameters group. 

[[/images/image-049.png]]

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

# The terrain on the map

Designing the terrain on the map consists of cyclic changing of heights on the map, patterning textures, placing VSO and map objects etc. 

This process is recommended to be divided into several stages, which allow to estimate the scale of the changes made and their mutual correspondence. For example:  

First, you should start with **Marking the map**, using the patterning textures tool and mark the places where the future main peculiarities of terrain will be located – heights, roads, rivers, settlements and flora. 

After that you can proceed to **Working out in details** on the map.

## Landscape of the Map
When creating any kind of a map, the most important indicator of its excitement and equilibrium is the well prepared landscape.

> Landscape is the integration of nature elements, such as terrain, fields, forests and lakes and man-made objects (roads, buildings, bridges, fortifications, etc.)

The landscape of the map in “Blitzkrieg 2” can be divided into several parts:

* Terrain (height differences and cliffs)
* Lakes
* Forests and flora
* Man-made objects (roads, buildings and settlements, fortifications, units placed on the map, etc.)

Changing the map terrain, patterning textures and designing regions with the given type of flora (rapid designing forests and fields) are described further.

## Preparing the terrain of the map
To start working with terrain proceed to the section Terrain in the Tools Window. Choose the tab **Terrain**.

[[/images/image-050.png]]

There are the main tools for designing terrain and patterning textures of the surfaces:

1. Choosing the brush type: Patterning textures (Fill Terrain); Raising heights (Up Terrain Height); Lowing heights (Low Terrain Height); Smoothing terrain (Low Terrain Height); Aligning terrain (Make Plato).
2. Choosing the size of the effect area: Very small (Very Small Brush); Small (Small Brush); Medium (Medium Brush); Large (Large Brush) and Very Large (Very Large Brush). 
3. Choosing the shape of the effect area: Circle (Circle Brush) or Square (Square Brush)
4. Switched off parameter: Refresh terrain (Fix Cliffs) 
5. Choosing the type of texture for patterning on the surface from the list Terrain Tile (for the tool Fill Terrain only)

The process of designing terrain is iterative, i.e. divided into repeating cycles. First, rough patterning with the textures is recommended for scheme marking the future map, then – designing the terrain, after that – basic patterning the terrain and in the end – completing patterning the terrain.

## Designing the Terrain
For designing the terrain choose brush, the size and the shape of the effect area, according to your goals.

### Heights
For changing heights choose the brush type Raising heights (_Up Terrain Height_) or Lowing heights (_Low Terrain Height_). These two tools work similarly. The only difference between them – assigning the mouse buttons. 

When using the tool Raising heights (_Up Terrain Height_) and pressing the left mouse button, the processed spot of the map rises up, when pressing the right mouse button – the spot of the map goes down. 

When using the tool Lowing heights (_Low Terrain Height_) the functions of the mouse button switch - when pressing the left mouse button, the processed spot of the map goes down, when pressing the right mouse button – the spot of the map rises up.

### Smoothing the terrain
Smoothing the terrain 
When using tools for changing heights it is difficult to achieve the smooth terrain when it is necessary for some purposes. 

If you use the tool _Smoothing terrain_, the desired result can be achieved. 

This tool functions as follows: the average height of the processed area is calculated, and all the heights in the processed borders are gradually (according to the number of uses) aligned up to this parameter.

### Aligning the Terrain
This tool appears to be convenient when you have to design a flat ground on the certain height for a building, settlement, etc. 
 
When using this tool, a flat ground is created according to the parameters of the point chosen as a standard. On this processed surface all points, regardless of their own height are aligned up to the height required. 

To create a flat ground on the height given, first, you should choose the point, whose parameters will be used afterwards for aligning the terrain. To do it, right-click on the point desired. The height of this point will be used for aligning the terrain. 

For aligning the terrain left-click on the point desired (under the condition that the parameters of the standard point, which will be used for aligning the terrain, have been saved). 

## Patterning textures

Any terrain ought to be filled with special textures, which represent hills, mountains, forests, settlements, etc.

The process of patterning textures often take turns with changing the terrain. 

Moreover, before starting to create the terrain and to place objects, it is recommended to mark the map with the texture tools. It simplifies the further work on the map. 

For patterning textures the tool Fill Terrain and the list of textures available (_Terrain Tile_) are used. Choose the desired texture type, the tool _Fill Terrain_ will be used automatically, and “fill” the spot of the map surface, you want to. 

Use  the texture types according to your goals – for example, to place the region of the future forest – choose the type _Forest_ from the textures list and for the farmer’s field – choose _LightField_.

## Fields
For automatic creating and filling chosen regions with textures and objects use the tool of creating Fields – the tab Fields in the section Terrain.

The function of this tool is automation of the textures patterning process (patterning tiles on the surface), placing the flora and changing the terrain in the certain region, chosen by the user. 

Also, the user can perform the same actions separately, using the tools of the sections Terrain and Objects, and the tool Fields is used for saving time and designing a great variety owing to random placing the objects and tiles. 

[[/images/image-051.png]]

For working with Fields open the tab in the section Terrain.