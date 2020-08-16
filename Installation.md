> Please note you will need to uninstall any previous homebridge-ewelink plugins before installing this version. I would also recommend clearing the accessory cache if you had a previous homebridge-ewelink plugin installed.
### 1. Install
#### - Using Homebridge Config UI X
Simply go to the "Plugins" page, search `homebridge-ewelink-sonoff` and click "Install".
#### - Manually
```bash
$ sudo npm i homebridge-ewelink-sonoff -g
```
### 2. Configure
If you use Homebridge Config UI X then a configuration screen will appear after installing the plugin where you can enter your eWeLink credentials.

Please see the '[[Configuration]]' page for JSON configuration templates and other optional settings.
### 3. Restart Homebridge
And voila your eWeLink devices *should* be added to your Homebridge instance.