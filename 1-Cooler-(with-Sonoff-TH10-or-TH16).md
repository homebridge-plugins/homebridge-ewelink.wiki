This simulation can be setup via the Homebridge/HOOBS UI, adding an entry in the 'Thermostat Devices' section and setting the Device ID and the 'Show As' to '1 Heater'.

Or if you prefer to edit the configuration directly, set the `deviceId` and choose the `showAs` option to `"cooler"`. For example:

```json
"thDevices": [
   {
      "deviceId": "10009553c8",
      "deviceModel": "th",
      "showAs": "cooler",
      "minTarget": 10,
      "maxTarget": 26
   }
]
```

A fully working implementation of using a TH10/16 device as a cooler is now available.

You can use the home app to choose a target temperature and the plugin will automatically turn ON the switch if the current temperature rises above this target temperature. The plugin will turn OFF the switch once the current temperature reaches the target temperature.

This can be useful if you have a cooler connected to the TH device.