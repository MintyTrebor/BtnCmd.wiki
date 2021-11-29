Edit mode is where configuration changes to the buttons and tabs are made. It can be enabled by clicking the edit mode button  
![enter image description here](https://github.com/MintyTrebor/BtnCmd/blob/main/wikires/v0.8.13_BtnCmd_EditMode_ToggleEditModeButton.png)  

In Edit mode the following additional buttons are available.  
![enter image description here](https://github.com/MintyTrebor/BtnCmd/blob/main/wikires/v0.8.13_BtnCmd_EditMode_MainButtons.png)

The buttons are (from left to right):  

 1. [Edit Current Tab Settings](https://github.com/MintyTrebor/BtnCmd/wiki/Add-Edit-Tabs)  
 2. Clone Current Tab - Make a new copy of the currently selected tab.  
 3. [Add A New Tab](https://github.com/MintyTrebor/BtnCmd/wiki/Add-Edit-Tabs)  
 4. Delete Current Tab -  (Only available if all Buttons are removed from tab)
 5. [Add a new Panel](https://github.com/MintyTrebor/BtnCmd/wiki/Add-Edit-Panel)  
 6. [Add a new Button to the Current Tab](https://github.com/MintyTrebor/BtnCmd/wiki/Add-Edit-Button)  
 7. Save Changes    
 7. Save Changes and close Edit Mode
 8. Close Edit Mode 


When in edit mode, custom button icons will change to a Cog, and now when a button is clicked it will activate the resizing frame, and allow moving the button around the window with click+drag. In addition each button has a right click context pop-up menu:  
![right click menu](https://github.com/MintyTrebor/BtnCmd/blob/main/wikires/v0.8.13_BtnCmd_EditMode_BTN_RClickMenu.png)
    
The right click pop-up menu buttons are as follows (left to right): 
1. Toggle between Auto size and Manual Size button.
2. Delete Button - Deletes Button
3. Clone button -  Makes a new copy of the current button.  
4. Bring To Front - Move button to top layer
5. [Edit Button Settings](https://github.com/MintyTrebor/BtnCmd/wiki/Add-Edit-Button) - Edit the actions and parameters of the button.  
  
General Notes On Layouts:  
BtnCmd uses absolute pixel positions to locate and fix the size of objects in layouts. This means that opening a layout on a screen with a different resolution to the original will have various impacts on the original positions of the objects -  this is especially true when opening a layout designed on a desktop on a mobile device. Dynamic scaling for different resolutions will not work for BtnCmd layouts.
  