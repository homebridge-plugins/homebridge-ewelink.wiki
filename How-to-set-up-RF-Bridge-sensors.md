The RF bridge will expose buttons as switches, and sensors as motion sensors by default. You can use the configuration to change the sensor types. The valid options are:
- `water` for a leak sensor
- `smoke` for a smoke detector
- `co` for a carbon monoxide detector
- `co2` for a carbon dioxide detector
- `contact` for a contact sensor (this can be further customised in the Home app as a door/window/garage sensor)
- `occupancy` for an occupancy sensor, or
- `motion` for a motion sensor (this is the default option).

### 1/3 - Find `RF Bridge Device ID` and `Sensor Device ID`
To enable different device types, you will need to find the `RF Bridge Device ID` and the `Sensor Device ID`. These can be found from the "Accessories" page in the Homebridge Config UI.

The `RF Bridge Device ID` can also be found in the eWeLink app and has ten characters in the format 1000######.

The `Sensor Device ID` can only be found in Homebridge and will have thirteen characters, the first ten will be identical to the `RF Bridge Device ID` with a further three characters in the format SW#. Please see example below:

![](https://user-images.githubusercontent.com/43026681/90312776-1e06a480-deff-11ea-895e-5c262747a47f.png)

### 2/3 - Update the plugin settings
Once you have obtained both the `RF Bridge Device ID` and the `Sensor Device ID`, then you can use the plugin settings page to update the device.

![](https://user-images.githubusercontent.com/43026681/90312861-d0d70280-deff-11ea-9661-3839a8361553.png)

Or if you feel confident editing the Homebridge config.json file directly, a configuration template can be seen below.

<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Default</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>bridgeSensors</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Values for `type` must be `motion`, `water`, `smoke`, `co`, `co2`, `contact`, or `occupancy`. Value for `sensorTimeLength` must be an integer and is the number of seconds that the sensor will be activated for in HomeKit.

Example:
```json
[
   {
      "deviceId": "10009553c8",
      "type": "water",
      "fullDeviceId": "10009553c8SW1",
      "sensorTimeLength": 60
   },
   {
      "deviceId": "10009553c8", 
      "type": "co2",
      "fullDeviceId": "10009553c8SW2",
      "sensorTimeLength": 10
   }
]
```

</td>
</tr>
</table>

### 3/3 - Restart Homebridge
You must restart Homebridge for the changes to take effect.

### Disclaimer
Please use these at your own risk. I do not guarantee functionality in case of emergency, nor do I take responsibility for any false alarms.