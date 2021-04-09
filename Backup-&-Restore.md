## Backup & Restore Settings  

Clicking the Backup & Restore button will display the following additional buttons:  
![enter image description here](https://github.com/MintyTrebor/BtnCmd/blob/main/wikires/BtnCmd_EditMode_MainBtns_BackupRestore_0.8.8.png)  

Button Actions (Left to Right):  

**Restore Config:** Loads the `BtnCmdSettings.json` from the DWC system folder. This will override any current settings.  

**Backup Config:** Saves your current configuration to a file in the DWC system folder (`BtnCmdSettings.json`). This is useful for transferring plugin settings between different browsers, or after you have cleared your browsers cache.  

**Reset Configuration:** Clears your current config and resets the configuration to default. This will remove all buttons, tabs, events, and clear any other settings back to default. Essentially this is a total reset back to factory settings.  


**Hide Backup & Restore Settings:** Closes the Backup & Restore settings in the footer.  

# Important
### By default BtnCmd saves its settings in the browsers local cache, this means if you clear your cache or history all of your settings and layouts will be lost. You should use the Backup Config feature to avoid any loss of your configuration options.