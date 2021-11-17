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

# Tools
The main tools necessary for creating maps and missions are in Tools Window. If you cannot find Tools Window after running the map editor – try to run it with the help of the menu View or the icon on Toolbar. 

[[/images/image-012.png]]

Tools Window includes several main sections with the tools grouped as: 

## Terrain
The tools section for working with the terrain. 

[[/images/image-013.png]]

The tab **Terrain** includes tools changing heights on the map and patterning certain textures types on the surface parts (for details see Chapter 4-05-2 Preparing the terrain of the map ).

[[/images/image-014.png]]

The tab **Fields** allows to create a lot of different automatically generated fields with the patterns available (for details see Chapter 4-05-5 Fields ).

## Objects
The tools section for placing common objects or units and terrain objects (VSO) on the map. 

[[/images/image-015.png]]

The tab **Objects** allows to place all map objects, which do not require additional setting of the shape and etc., on the map – i.e. all unites types, buildings, fortifications, bridges, simple objects, flora etc. (for details see Chapter 4-10 Placing objects on the map ). Within this manual, they are called map objects for convenience. 

[[/images/image-016.png]]

Terrain objects tab allow to place Terrain objects – the main landscape modifiers in Blitzkrieg 2. Terrain objects are also called Vector Stripe Objects or VSO - i.e. objects, whose shape and some parameters require additional configuration, when being placed on the map: rivers, roads, lakes, cliffs  and a coast (for details see Chapter 4-07 Placing terrain objects). 

## Gameplay
The tools section for setting Reinforcement Points, Start Cameras, AI General and Unit Start Commands.

[[/images/image-017.png]]

The tab **Reinforcement Points** allows to place and set the reinforcements points  (for details see Chapter 5-05-5 Reinforcement points ).

[[/images/image-018.png]]

The tab **Start Cameras** is necessary for placing start cameras on the map – coordinates and positions, in which players of the different sides (teams) will start the game  (for details see Chapter 5-03-1 Setting  Start Cameras ).

[[/images/image-019.png]]

The tab **AI General** allows to set the computer opponents’ (called AI General) actions and attention zones (used for designing singleplayer missions)  (for details see Chapter 5-08 – AI General ). 

[[/images/image-020.png]]

The tab **Unit Start Commands** allows to assign the starting commands to the units on the map – i.e. commands, which will be executed by these units immediately after starting the mission (used, mainly, when designing singleplayer missions)  (for details see Chapter 5-07 - Unit Start Commands ).

## Script
The tools section for placing and setting Script Areas and Script Movies on the game’s engine.

[[/images/image-021.png]]

The tab **Script Areas** allows to place the certain areas on the map, which will be used afterwards when scripting missions (used, mainly, when designing singleplayer missions)  (for details see Chapter 5-14 Script Areas ).

[[/images/image-022.png]]

The tab Script Movies allows to create a script movie on the game's engine. Switching to this tab opens the special keyframes editor and camera’s positions, where the user can set the keyframe sequence and set the position and orientation of the camera in every keyframe  (for details see Chapter 6-06 Script Movie ). 

# Setting Interface
What is comfortable when working with a program is individual for every user. So, in Blitzkrieg 2 map editor every user can set the view, the size and position of all main windows (Selection Property, Game Database, Minimap, Tools and Log) according to his preferences.

To change the position of the window – point the cursor at the two stripes at the top. 

[[/images/image-023.png]]

Pressing and holding LMB drag the window to any convenient place of the editor workspace. When approaching the borders of the workspace the window will stick to it taking the optimal form. 

[[/images/image-024.png]]

And when moving away from the borders of the workspace there will be the separate window. 
 
To change the sizes of the window pull one of the borders to any direction. 
 
Besides, you can maximize / minimize or close the window with the buttons in the top right corner of every window. 

[[/images/image-025.png]]

All windows are shown / hidden also with the help of the menu. 

# Main operations and terms

When you are working in the map editor you will often have to fulfill the same operations. 

## Create a new object (file) for a parameter 

[[/images/image-026.png]]

To create a new object (file) for a parameter choose the line with this parameter... 

[[/images/image-027.png]]

... and left-click in the column Value. Two buttons will be displayed – the ellipsis and New. To create a new object / file press the button New. 

[[/images/image-028.png]]

The new window will be displayed, in which you should enter the name of the new object (file name).

[[/images/image-029.png]]

If you press the button Add Type, the type of the object (file) will be added to the name automatically.

[[/images/image-030.png]]

In some cases the third button “Edit” is added. It means that this file can be edited with the internal text or script editor.

##  Select the path to the object (file) for a parameter 

If you do not want to create a new object (file) and just want to choose the object (file), which already exists, choose the line with this parameter and left-click in the column value. Two buttons will be displayed – the ellipsis and New.

[[/images/image-031.png]]

To open the window with the list of the objects (files) of this class available press the ellipsis.

[[/images/image-032.png]]

In the left part there is the tree with the list of the objects (files) of this class. Choose the one you want and press OK.

##  Editing the value of the object (file) parameter 

If you want to change properties of the object (file) for some parameter, it must be opened for editing. The steps are the same as indicating the path to the object (file). (see above) 

[[/images/image-033.png]]

In the window of choosing objects (files) displayed the window of the object (file) properties is on the right. 
 
Sometimes when setting and editing parameters of the object (file) you may need to open the subordinate objects (files) for editing. (For example – see Chapter 6-03 Music)

## Using context menu
[[/images/image-034.png]]

When working with the map and objects properties you often have to add / delete parameters and objects and also to minimize (Collapse) and maximize (Expand) their lists. Use the context menu to do it. To call up the context menu choose the field with the parameter you need and right-click on it. In the menu displayed choose the operation you need.

## Choosing or entering the parameter
Also, when working with different properties and parameters of the map or objects you often need to enter or choose the value of these parameters in letters / numbers. 

[[/images/image-035.png]]

You can do it with the jump-menu, type the value or choose it with a slider. 
 
Choose the parameter you need and left-click in the column Value of the corresponding line. After that choose the value in the jump-menu or with the slider. Or just type it.

# Creating and saving a map
For creating a new map choose the item **New** in the File menu or press the keys <kbd>Ctrl</kbd>+<kbd>N</kbd>. 
 
To save the current map and all changes that have been done choose the item **Save all** in the File menu or press the keys <kbd>Ctrl</kbd>+<kbd>S</kbd>.

# Opening the map for editing
To open the map already created for editing – it must be in the maps and missions list (Game Database Window). 
 
If the map you need is in the list – just double left-click on it. Also, you can open the map through the item **Open** in the menu File or with the keys combination <kbd>Ctrl</kbd>+<kbd>O</kbd>.  When opening the map with the help of the menu or keys combination – the window with the list of all maps known to the editor will open.
 
If in the maps list, known to the editor there is no map you need, it means that it has not been indexed and put in the files list, used by the editor. How to index the map, see the next chapter – Indexing maps.
 
If at the moment you are opening the map you have already the other map opened – you will be offered to save all the changes made on the current map.

# Indexing Maps
You can index the map in two different ways.

## Variant 1
Put the map folder into the `Data` folder of Blitzkrieg 2 game so that the path looks as follows: `<Blitzkrieg 2_Game>\Data\<Your_Map_folder>`.

Make sure the map folder contains the file `mapinfo.xdb`. 
 
Open the map editor and Windows Explorer.
 
Drag the file `mapinfo.xdb` from Windows Explorer to the map editor workspace. Save the map. After that the new map will be automatically indexed and afterwards it will be available in the list of the maps indexed.

## Variant 2
Put the map folder into the Data folder of Blitzkrieg 2 game so that the path looks as follows: `<Blitzkrieg 2_Game>\Data\<Your_Map_folder>`. 
 
Make sure the map folder contains the file `mapinfo.xdb`. 
 
Find the file `dbindex.bat` in the folder `<Blitzkrieg 2_Game>\Data\` and run it. After that all files in the folder `<Blitzkrieg 2_Game>\Data\` will be indexed again and all new maps will be available in the map editor for editing. 

# Exiting the editor
To exit the editor – choose the item **Exit** in the menu File or use the keys combination <kbd>Alt</kbd>+<kbd>F4</kbd>. 
 
When exiting the editor you will be offered to save all the changes made on the current map. 

# Links history
When working with files the map editor saves all links history of the maps opened before. You can load any of the maps opened earlier, choosing them from the list (the item **Recent Maps**) in the menu **File **on the condition that the map opened was not renamed or removed. 

# Running the new map in the game
To run the map created before is possible in two different ways: 

## Variant 1
If the map created in the editor or the map folder are in `<Blitzkrieg 2_Game>\Data\Custom\Missions\<Path_to_Your_Map_folder>`, it can be run with the help of the menu item **Custom Missions**, available from the main game menu. 

[[/images/image-036.jpg]]

When choosing the item **Custom Missions** in the main game menu the window of choosing users maps is opened. Choose the map and run it, pressing **OK**.

## Variant 2
To run the mission in “Blitzkrieg 2” game created in the map editor before do the following (the map folder must be in the folder `<Blitzkrieg 2_Game>\Data\Custom\Missions\<Path_to_Your_Map_folder>`): 

1. Run “Blitzkrieg 2” game 
2. In the main menu open the console with the help of the key tilde (<kbd>~</kbd>)
3. In the console displayed type the command `map` (in lower-case) and the path to your map, beginning with the folder which is the first after the folder `Data`. You will get something like this: `map Custom\Missions\MyTestMap-003\mapinfo.xdb`. The full path to this map will be as follows: `C:\Blitzkrieg 2\data\Custom\Missions\MyTestMap003\mapinfo.xdb`
4. After pressing the key <kbd>Enter</kbd> the map will be loaded. If you have not done the hyper screenshot for your map yet– the map will be loaded with the standard hyper screenshot.

# Share and transfer custom maps
If you want to share a map you’ve created with your friends or publish it on an Internet resource, dedicated to Blitzkrieg 2, you must pack the whole folder with your map (or mission) 
 
For example, if you’ve created the map that is located in `C:\Blitzkrieg 2\data\Custom\Missions\MyTestMap-003\` folder, you must pack the whole contents of the folder. Make sure, that no files are missed, especially `mapinfo.xdb`.
 
You can send the archive that you’ve made to your friends or publish it in the Internet.

# Hot Keys
When working with the map editor some actions are easier to fulfill with the help of hot keys. Here are the keys combinations, which will be useful when creating maps.

Key | Description
----|------------
<kbd>Ctrl</kbd>+<kbd>N</kbd> | create a new map 
<kbd>Ctrl</kbd>+<kbd>O</kbd> | open the map created and indexed before 
<kbd>Ctrl</kbd>+<kbd>S</kbd> | save all the changes on the map 
<kbd>Alt</kbd>+<kbd>F4</kbd> | save all the changes on the map and exit the editor 
<kbd>Insert</kbd> | insert an object, value (file name), control point 
<kbd>Delete</kbd> | delete an object, value (file name), control point 
<kbd>Home</kbd> | unlink objects 
<kbd>Enter</kbd> | open object properties (unit / building etc.) in the Selection Property Window / Complete creating VSO or Field  
<kbd>Ctrl</kbd>+<kbd>C</kbd> | copy the value (file name) 
<kbd>Ctrl</kbd>+<kbd>V</kbd> | insert the value (file name) 
<kbd>Ctrl</kbd>+<kbd>Z</kbd> | undo the last change (only when working with objects and the terrain) 
<kbd>Ctrl</kbd>+<kbd>Y</kbd> | redo the last change if it has not been cancelled before (only when working with objects and the terrain) 
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd> | show / hide Selection Property Window 
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> | show / hide Game Database Window 
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> | show / hide Log Window

When working on the map you can use the left key <kbd>Alt</kbd> and the mouse cursor for rotating the map. 
 
Moving the mouse when pressing RMB you can zoom in and out. 
 
The unit and the object will be linked if you drag the unit on the object (or the vehicle) when pressing the key <kbd>Shift</kbd>. 

# Tables and filters
The experienced users can use the opportunity to set the filters and additional database tables. 

## Game Database Tables
**Game Database Tables** – all the game data are sorted out in types. For example, when you are editing the map, you automatically work with the table `MapInfo`. You can work with many other objects and data types of “Blitzkrieg 2” game in the same way.

> Important Note: We recommend only experienced users to work directly with the tables, as in the working process the game data can be changed, what can lead to the incorrect game’s or users map’s functioning

As it is recommended only to the experienced users to work with the data through Game Database Tables, this manual does not contain the descriptions of the tables and data types. You can change them at your own risk. 

[[/images/image-037.jpg]]

To call up the Game Database Tables of Blitzkrieg 2 press the key combination <kbd>Ctrl</kbd>+<kbd>T</kbd>, alternatively, use the command **Select Tables** in the menu **File** or its analogue on the toolbar. 

## Filters
When creating and editing maps you can use the opportunity to work with objects filters and map’s properties. Also you can turn on and set the Grid according to your needs – when working with the terrain and placing objects on the map. 
 
To call up the window of filters setting choose the line View Filter in the menu tools or use the button on the toolbar.

[[/images/image-038.jpg]]

In the window displayed you can turn on the filters of the objects visible on the map:

Object Type | Description
------------|------------
Object |  turn on / off all the simple objects, including Flora. 
MechUnit | turn on / off all the vehicles
Building | all the buildings
Fences | all the fences
Entrenchments | the entrenchments
Squad | the personnel
Bridge | the bridges
Terra | the spots of the terrain
Mine | the mines and mine fields

Besides filters, you can turn on or off the Grid for different objects and switch it to on the Tiles menu – **Visual tile** or **AI tile**. It is convenient, for working with the terrain and when placing objects.

# Tips when working with the editor 

* Often save your map. 
* Check passability on the map. 
* When placing objects on the map do not forget to optimize your map. For example, you should not cover the map 14 by 14 with a thick layer of grass even it is the jungle. The grass will not be seen under the trees. 
* A great number of the forces densely deployed on the map will not guarantee that the mission will be interesting, but it will be complicated and slow. 
* Before placing cliffs it is more reasonable to make a hill first and then to surround it with the cliffs. 
* If at the start of the mission the air force must be on the map, you can just place aircraft on the map and set start command for them. For example, it is suitable for placing the recon aircraft. 
* If the game hangs right after the loading the mission, the most probably it is because of the script. Unfortunately, despite the syntax check, the editor cannot reveal errors. 