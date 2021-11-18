# Hyper Screenshot

[[/images/image-155.jpg]]

Every mission always starts with loading a hyper screenshot, which displays the entire map without any units. It allows to use the idle time while the map data are being loaded.

## Creating a hyper screenshot

To create a hyper screenshot you should fulfill the following actions in order (preferably on the ready map):

1. Run the _Blitzkrieg 2_ game. 
2. In the main menu, open the console with the key tilde (<kbd>~</kbd>). 
3. In the console displayed type the command `map` in the command line and the path to your map, beginning with the folder, which is the first after the folder `Data`. You will get something like `map CustomMissions\MyTestMap-003\mapinfo.xdb`. The full way to this map is as follows: `C:\b2\data\CustomMissions\MyTestMap-003\mapinfo.xdb`. 
4. Press <kbd>Enter</kbd> and your map will be loaded. If you have not made your own hyper screenshot for your mnap, the map will be loaded with the standard hyper screenshot. 
5. After loading the map (it is loaded as any other mission in the game), call up the console again.
6. In the command line type `pwl_prepare 90` – this command will automatically display the map and set the camera in the coordinates needed to start creating a hyper screenshot. Note: You can set any angle, but 0, 90, 180, 270 are recommended. After that you should not move the mouse, rotate the map or move the camera over the map – it will break the camera setting for creating a hyper screenshot. _Hypershot is created with taking a screenshots of the entire map. Usually it takes from several seconds to several minutes (depending on the size of the map and you computer’s processing speed)_. 
7. Hide the console, pressing the key tilde (<kbd>~</kbd>). 
8. Press the keys <kbd>Left Shift</kbd> + <kbd>Left Control</kbd> + <kbd>Print Screen</kbd> to start the process of creating a hyper screenshot. 
9. The result will be saved in the folder `<Blitzkrieg2>\Data\ScreenShots` as `mapshot-2005.05.24-13.48.42.tga` – i.e. the name of the screenshot, and the time and date of its creation.

## Processing and adjusting the hyper screenshot

To integrate you hyper screenshot in your map successfully you should accomplish several operations on the image in the raster editor (for example, Adobe Photoshop®).

1. Run the raster editor and open the file of the hyper screenshot you created. _Note – the hyper screenshot created has very large measurements 
and takes much space. For normal integration in the map it must be made smaller and adjusted to the certain parameters._
2. Create two templates (new files) in the raster editor: one with the measurements `1024` x `768` pixels and the other `1024`x`1024` pixels. _The texture of the hyperscreenshot must be `1024`x`1024` and Blitzkrieg 2 game interface is `1024`x`768` pixels. (i.e., the part of the screenshot to be seen is `1024`x`768` pixels._

[[/images/image-156.jpg]]

3. To display your screenshot correctly in the game you should adjust the hyper screenshot to the measurements `1024`x`768`, having placed it on the texture of `1024`x`1024` pixels.

[[/images/image-157.jpg]]

4. Having decreased the measurements and adjusted the screenshot to the template, save it in TGA format as, for example, `Gipershot-MyTestMap-003.tga` in the folder with your map or the folder `data\UI\LoadingPictures\`.

## Integration of the hyper screenshot in the map

Thus, the hyper screenshot for your map has been created. Now you should integrate it in the map. 
 
Take the following steps to do it:

1. Run Blitzkrieg 2 map editor, switch to the map.

[[/images/image-158.png]]

2. Find the line `LoadingPicture` in the map properties.
3. Click in the column `Value` to display the field for choosing the file. As we are creating a new map – you should create an XDB file, in which the texture with the hyper screenshot for your map will be saved.

[[/images/image-159.png]]

4. Create a new file for the hyper screenshot.
5. In the window displayed enter the file name (for example, `MyMissionPwl`) and press **OK**. If you press the button **Add Type**, the file type will be added automatically to your file name (in this case it is **Texture**). _Note: `pwl` stands for "Please Wait, Loading".

[[/images/image-160.png]]

Now the path to the file in your map folder is displayed in the window of choosing the file with hyper screenshot texture. We need to export the texture (hyper screenshot), created before, to this file. 

6. Press the button with the ellipsis located after the path to the file with the hyper screenshot to do it.

[[/images/image-161.png]]

In the window displayed you will see the path to the file with the texture (the field `SrcName`) and the list of parameters (their setting will be described below).

> The hyper screenshot is the certain type of textures, which requires the number of parameters, so do not forget to set them correctly. 

[[/images/image-162.png]]

7. Choose the path to the file with the texture. 

[[/images/image-163.png]]

8. Set the parameters according to the pointed template (these parameters are needed to display this textures type correctly).

[[/images/image-164.png]]

9. Now, _WITHOUT CLOSING_ the window with parameters of hyper screenshot textures, choose the file name, where the hyper screenshot is saved and call up the commands list with right-click.

[[/images/image-165.png]]

10. Choose the item Export.
11. If everything has been done correctly, you will see the notice in the Log window that the texture has been successfully exported, otherwise you will have to make sure that everything is correct and repeat the hyper screenshot integration.

## Testing hyper screenshot
If everything has been done correctly, you will see the hyper screenshot when loading your map.