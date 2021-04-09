## Add/Edit Buttons
Buttons can trigger one of 4 types of action on click.

 1. Send a gcode command to the Duet board.
 2. Run a gcode Macro from the default macro folder
 3. Send a simple http request (stateless)
 4. Send an MQTT message* (stateless)  

The add/edit Button window is detailed below:  
![enter image description here](https://github.com/MintyTrebor/BtnCmd/blob/main/wikires/BtnCmd_EditMode_EditButtonAddEditDialog_0.8.8.png)  

Buttons have the following standard settings:  

 - Button Type: gcode, Macro, http, MQTT*
 - Button Label: (optional) Text to display in button
 - Hover Text: (optional) text to display when cursor hovers over the button - useful for additional info about the button
 - Icon: (optional) icon to display in button
 - Enabled In Job: Allow button to be clicked whilst a job is running.
 - Colour: Choose a colour for your button.
  
In addition the following settings are available depending on the button type:  

gcode:
 - gcode command: (required) the gcode command to run on click of button  
 

Macro:

 - Macro Name: (required) the file name of the macro in the default macro folder. Must end in `.g` eg `Macroname.g`  

http:

 - URL: (required) the url for the request. (full url is required), further parameters will be displayed as required.

MQTT*:

 - MQTT MSG: (required) text of the message to send
 - MQTT Topic: (required) topic to send the message to  
 

*(if enabled in [Global Settings](https://github.com/MintyTrebor/BtnCmd/wiki/Global-Settings))

 
