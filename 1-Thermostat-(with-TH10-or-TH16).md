A fully working implementation of using a TH10/16 device as a thermostat is now available.

You can use the home app to choose a target temperature and the plugin will automatically turn ON the switch if the current temperature falls below this target temperature. The plugin will turn OFF the switch once the current temperature reaches the target temperature.

The plugin will use and setup the 'Auto' mode of the eWeLink app to do the above.

This can be useful if you have a heater connected to the TH device.

A simple configuration example:

```
[
   {
      "deviceId": "10009553c8",
      "type": "thermostat"
   }
]
```