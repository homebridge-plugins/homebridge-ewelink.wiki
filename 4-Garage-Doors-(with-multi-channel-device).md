This simulation can be setup via the Homebridge/HOOBS UI, adding an entry in the 'Multi Channel Devices' section and setting the Device ID and the 'Show As' to '4 Garage Doors'.

Or if you prefer to edit the configuration directly, set the `deviceId` and choose the `showAs` option to `"garage_four"`. For example:

```json
"multiDevices": [
   {
      "deviceId": "10009553c8",
      "deviceModel": "4ch",
      "showAs": "garage_four",
      "operationTime": 100
   }
]
```

⚠️ It is important to have all four device channels 'inched' via the eWeLink app (I would recommend 0.5 seconds).

The plugin sends one pulse (the switch turns ON, then the eWeLink 'inching' setting turns it OFF) to start the garage door moving. Each door must stop by itself when fully open or closed. After the `operationTime`, the plugin shows the garage door as open or closed in HomeKit - it does not send a second pulse.

The `operationTime` is defined in deciseconds so time how long it takes to open/close the garages and multiply this by ten. If the garage door has a different UP and DOWN time then you can set `operationTime` for the time UP and `operationTimeDown` for the time DOWN.

Since it is impossible for the switch to report the correct position of the garage doors to Homebridge, the plugin relies on a cached state which changes each time the garage doors are opened/closed. There may be times when this becomes out of sync. If this happens, please make sure **all** the garage doors are fully closed, then remove the accessory from the Homebridge cache. The accessory will be added again with a CLOSED status which will match the garage doors.
