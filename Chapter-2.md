# General Information
The map editor is used for creating and editing maps for the game “Blitzkrieg 2”. However, maps from the game “Blitzkrieg” (published in 2003) cannot be opened and edited with the map editor. 
 
Every map for the game “Blitzkrieg 2” is the set of files, kept in one folder (as a rule, the name of the folder is the name of the map/mission, given when creating the map). Generally, these files contain information in XML format, but there are some binary ones (for example, a minimap), too. 
 
The key file, containing the main information about the map and used when loading as in the editor and also in the game, is “mapinfo.xdb”. 
 
The folder with the files ought to be located in `<Blitzkrieg 2_Game>\Data\Custom\Mission\<Your_Map_folder>` so that the editor and the game can find it and load maps for editing. 

[[/images/image-002.png]]

Yet, the editor will not see the map if is not indexed (all the maps, you are creating on your computer, are indexed automatically and are available in your editor). Maps, created on your computer or indexed, are available in the table Mapinfo and can be opened in the editor.

> You can open all the maps of the chapters and campaigns of the game “Blitzkrieg 2” in the editor – they have already been indexed. However, you can edit these maps only if you have data.pak unpacked.

See Chapter 2-10 “Indexing a map” for more information on indexing and opening a map, created by the other user, in the editor.

# Working with the map editor
In the Blitzkrieg 2 editor there are three main ways to work with the data: using different menus, toolbars or context menus. 
 
[[/images/image-003.png]]

All these methods almost entirely duplicate each other. But some commands appear only in the certain map editors working modes – for example, when working with terrains, objects on the map (units, building etc.), in properties tables etc.

Besides, there are some info windows and Tools Window, including the main tools for working with the map.

# Interface
The map editor interface for the game “Blitzkrieg 2” consists of:

[[/images/image-004.png]]

No. | Name | Description
---|---|---
1 | Different Menus | Several menus contain all the necessary commands for working with the map editor. 
2 | Toolbars | Toolbars display icons of the commands, duplicating commands in different menus. You can hide or show toolbars choosing the options in the menu View. 
3 | Selection Property Window | This window displays properties of the selected or chosen object. As a rule, these are properties of the map and units / buildings. You can hide or show windows choosing the options in the menu View.
4 | Game Database Window | This window displays the list of the objects in the current game’s data table. As for the map editor – it displays the list of maps, indexed by the editor.
5 | Minimap Window | The window with the minimap. It displays the sketchy view of the terrain’s peculiarities in the current map.
6 | Tools Window | The window with the main tools, used when creating and setting the map. It contains tools Terrain, Objects, Gameplay and Script (for details see Chapter 2-05 “Tools”).
7 | Log Window | The window with the editor’s work log. It records the operations, such as opening and saving a map, creating a minimap and a hyper screenshot, and also about all the errors occurred in the editor’s work.
8 | Coordinates | The current cursor coordinates are displayed here (both in pixels and tiles).

#  Map editor’s commands
Before you start working with the Blitzkrieg 2 map editor, you should get to know the structure and functions of the Blitzkrieg 2’s main commands and tools.

> Important Note: This manual describes only the commands used for creating maps and missions.

## Menu File Commands
[[/images/image-005.jpg]]
Name | Description
---|---
New | create a new Blitzkrieg 2 map
Open | open a Blitzkrieg 2 map 
Close | close a current map (if the map has changes, which were not saved, the dialogue window will appear suggesting that you should save the changes) 
Save All | Save all the data (a map, object’s properties etc.)
Recent Maps | the list of the links to the maps created/edited earlier 
Recent Resources | the list of the links to the resources created/edited earlier  (set for MOD’s creators) 
Exit | exit the editor (if the map has changes, which were not saved, the dialogue window will appear suggesting that you should save the changes) 

## Menu Edit Commands
[[/images/image-006.png]]
Name | Description
---|---
Undo | Undo the last action. This command works only with the objects and when changing the terrain
Redo |  Repeat the last action (works in the same cases as Undo)
Cut | Cut (copy and delete) the resource / object / value
Copy | Copy the resource / object / value
Paste | Paste the copied resource / object / value
Delete |  Delete the resource / object / value
Rename |  Rename the resource / object / value 

## Menu Object Commands
[[/images/image-007.png]]
Name | Description
---|---
Edit Selection |  Open for editing (edit) the object / resource 
New Folder | Create a new folder
New Object |  Create a new object / resource 
Export | Export the texture into the data file (used when creating the screenshot) 
Properties | Open the properties of the current map (in Selection Property Window)

## Menu View Commands
[[/images/image-008.png]]
Name | Description
---|---
Main Toolbar | Show / hide the main toolbar
Undo / Redo Toolbar | Show / hide the Undo / Redo toolbar
Edit Toolbar | Show / hide the Edit toolbar
Object Toolbar | Show / hide the Object Toolbar
Property Control Toolbar | Show / hide the Property Control Toolbar View
Toolbar | Show / hide the View Toolbar
Game Database | Open / close Game Database Window
Selection Property Window | Open / close Selection Property Window
Log window | Open / close Log window
Additional View Toolbar | Show / hide Additional View Toolbar 
Tools toolbar | Show / hide Tools toolbar 
Minimap window | Open / close Minimap window
Tools Window | Open / close Tools Window 

## Menu Map commands
[[/images/image-009.png]]
Name | Description
---|---
Reset Camera | Return the camera (the angle, height and orientation) to the standard position over the map. Update Roads, Cliffs, Rivers – Allows to solve the problem of showing the vector objects on the map with compulsory re-render. 
Fit to AI Grid | When placing Map objects (except units), “stick” to the mesh point (Grid) in the mode AI Tile. This option is necessary when placing buildings and other objects on the map, which can be obstacles for the units on their way. If this option is off – the objects can be moved on the map by pixel.
Rotate Multiple To 90 Degree | When orienting the map objects (except units) they rotate by 90 degrees.
Draw shoot areas | Show unit’s fire range and area
Draw AI Map | Show units’ borders as they are recognized by AI. As the complicated geometry of the objects in the game, AI recognizes them not by the form of the object, but by the special form, shown especially for AI.
Draw Passability | show the parts of the terrain impassable for the ground units
Show Grid | Show grid (the grid tile modes can be set)  
View filter | Open the filters’ setting window


## Menu Tools commands
[[/images/image-010.png]]
Name | Description
---|---
Regenerate Terrain | Allows to solve the problem of showing the heights on the map with compulsory re-render.
Customize | Customize toolbars.

## Objects Properties
The command “Show the selected object properties” (equivalent to pressing the key Enter) is available only in the toolbar and marked with the icon shown. 

[[/images/image-011.png]]