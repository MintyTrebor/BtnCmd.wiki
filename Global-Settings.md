## Global Settings

Global settings are where you can change the main configuration options for the plugin.

![Global Settings](https://github.com/MintyTrebor/BtnCmd/blob/main/wikires/v0.10.06_BtnCmd_Plugin_GlobalSettingsDialog.jpg)  

### Show Action Messages in Footer 
When selected this setting will enable action notifications in the footer of the screen. This is useful for initial configuration and testing to ensure the buttons are doing what is expected.  When a button is clicked the Action message will display relevant information about the action in the footer.  

### Enable Selections  
User preference between radio buttons and drop down selections in the various plugin settings screens.  

### Enable Events  (Not available On Mobile)
Enable the Duet Status monitoring feature. This tells the plugin to watch the status of the Duet Board and trigger user configurable events when it changes. Event Monitoring will only work if DWC remains active in the browser. If you tab off the page, navigate away from the plugin in DWC, or close the browser tab/window, event monitoring may/will cease. This is a limitation of the browser and cannot be changed. See [Event Monitoring](https://github.com/MintyTrebor/BtnCmd/wiki/Events) for more information on how to use this feature.  
  
### Enable Top Panel show/hide button  
Adds a button in the bottom bar to toggle the top DWC panel on/off. If enabled you may also choose to hide the panel by default.

### Enable AutoBackup  
BtnCmd will save your config to the filename specified on every configuration change made. Its recommended to only enable this option once you have completed your initial setup, to avoid multiple file writes to the SD card. This feature does not alter the behaviour of the standard backup and restore functions. To restore the automated backup use the standard restore function.  
  
### Enable SBCC (Only Available if running in DSF (SBC + Control Board) configuration)   
This enables the SBC Command feature which uses a small python service running on the SBC to execute pre-defined commands from a button click. Please review the readme in the [SBCC Folder](https://github.com/MintyTrebor/BtnCmd/tree/main/SBCC) for more information on how to enable the python service. More information about using the SBCC feature in BtnCmd can be found [here](https://github.com/MintyTrebor/BtnCmd/wiki/SBCC).

### Enable MQTT
If you operate an MQTT Broker service on your LAN, which is configured to use web-sockets, then BtnCmd can send MQTT messages either on Button clicks, or events, to the broker. This is useful to talk to home automation systems (eg. node-red, Home Assistant, OpenHab etc) and IOT devices (eg. smart plugs, bulbs, LED's). Once enabled you will be required to enter your MQTT Brokers web-socket address (eg. `mqtt://ipaddr:port`), and a Client ID. You may also enter a username and password if your broker requires it. 
**NOTE:** MQTT is limited to MQTT over web-sockets due to it running in the browser, this behaviour cannot be changed.

### Show / Hide Default DWC top section (Not Available on Mobile)
Enable a button to allow the user to toggle the top section of the DWC interface. You can also choose to enable this feature by default.
