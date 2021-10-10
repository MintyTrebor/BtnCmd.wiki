## Global Settings

Global settings are where you can change the main configuration options for the plugin.

![enter image description here](https://github.com/MintyTrebor/BtnCmd/blob/main/wikires/v0.8.13_BtnCmd_Plugin_GlobalSettingsDialog.png)  

### Show Action Messages in Footer 
When selected this setting will enable action notifications in the footer of the screen. This is useful for initial configuration and testing to ensure the buttons are doing what is expected.  When a button is clicked the Action message will display relevant information about the action in the footer.  

### Enable Selections  
User preference between radio buttons and drop down selections in the various plugin settings screens.  

### Enable Events  (Not available On Mobile)
Enable the Duet Status monitoring feature. This tells the plugin to watch the status of the Duet Board and trigger user configurable events when it changes. Event Monitoring will only work if DWC remains active in the browser. If you tab off the page, navigate away from the plugin in DWC, or close the browser tab/window, event monitoring may/will cease. This is a limitation of the browser and cannot be changed. See [Event Monitoring](https://github.com/MintyTrebor/BtnCmd/wiki/Events) for more information on how to use this feature.  

### % Height Mod  
Allows altering the available space for layouts, useful for browsers with custom scaling and mobile clients where the height can be variable.

### Enable MQTT
If you operate an MQTT Broker service on your LAN, which is configured to use web-sockets, then BtnCmd can send MQTT messages either on Button clicks, or events, to the broker. This is useful to talk to home automation systems (eg. node-red, Home Assistant, OpenHab etc) and IOT devices (eg. smart plugs, bulbs, LED's). Once enabled you will be required to enter your MQTT Brokers web-socket address (eg. `mqtt://ipaddr:port`), and a Client ID. You may also enter a username and password if your broker requires it. 
**NOTE:** MQTT is limited to MQTT over web-sockets due to it running in the browser, this behaviour cannot be changed.

### Show / Hide Default DWC top section (Not Available on Mobile)
Enable a button to allow the user to toggle the top section of the DWC interface. You can also choose to enable this feature by default.
