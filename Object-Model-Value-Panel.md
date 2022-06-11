The Object Model Value panel allows the display of any available value from the machine model.  

![Machine Model Panel](https://github.com/MintyTrebor/BtnCmd/blob/main/wikires/v0.8.16_BtnCmd_Panel_MachineModel.png)

The panel has two required parameters :  

 - Model Value Prefix - Set static text to describe the value in your layout.
 - Model Path - the full json path of the object model value.  

In addition you can hide the panel boarder, select the text orientation, and set the panels background, prefix, and value text colours.  
 
 ![Panel Settings](https://github.com/MintyTrebor/BtnCmd/blob/main/wikires/v0.8.18_BtnCmd_BtnCmd_Model_Panel_Settings.png)

To get the required Model Path use the built in plugin **Object Model Browser**, navigate the model and select the value to display. In the top right of the screen will be displayed **Selected Node**, which shows the json model path required (highlighted in blue in the screen shot below).   

![Object Model Browser](https://github.com/MintyTrebor/BtnCmd/blob/main/wikires/v0.8.16_BtnCmd_EditMode_Panel_ObjectModelBrowser.png)

Copy the Selected Node path text and paste it into the Model Path setting.  

*Note : Not all model values are available all the time. If you input a bad path or the path is not currently found in the model you will see ### instead of the value. Model paths that follow a format of xxxxxx[#].xxxxxx eg heat.heaters[0].current, may have to be altered to xxxxxx.#.xxxxxx eg heat.heaters.0.current to display correctly*
