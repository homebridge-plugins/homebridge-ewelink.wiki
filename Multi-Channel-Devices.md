Use the 'Multi Channel Devices' (`multiDevices[]`) configuration section to customise how your multi-channel switch, outlet and light switch devices are exposed to HomeKit.

See [[Supported Devices]] to see which devices can be customised using this section.

By default, each channel of a multi-channel device will appear in Homebridge as a single switch. You can use the Home app to change how this accessory appears:

* a switch (by default, useful for devices like the Sonoff 4CH)
* a light (useful for devices like the T1-2C/3C, TX-2C/3C)
* a fan

### All ON/OFF Accessory

An extra accessory will also be added to Homebridge which acts as an "All On/Off", similar to the functionality of the eWeLink app. Some users may know this accessory as the 'SW0' accessory. This accessory will show as

* `ON` if **any** of it's channels are on, and turning it off will turn **all** of it's channels off
* `OFF` if **all** it's channels are off, and turning it on will turn **all** of it's channels on

### Hiding Channels

It is possible to hide both the "All On/Off" accessory and any other channel accessory from Homebridge. You can do this using the `hideChannels` option. If you hide any channel using the above method then it will not be available to be used in any HomeKit automation.

### Configuration

The easiest way to customise these devices is via the Homebridge/HOOBS UI. However, if you prefer to edit your Homebridge config file manually then here is a list of the options and and examples:

<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Min</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>deviceId</code></td>
<td align="center"><code>str</code></td>
<td align="center">Yes</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>eWeLink Device ID (10 characters e.g. <code>"10000abcde"</code>.</td>
</tr>
<tr>
<td><code>deviceModel</code></td>
<td align="center"><code>str</code></td>
<td align="center">See <sup>1</sup></td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

Set the model for this device.

* `"single"` - Sonoff BASIC/MINI/RF/SV/RE5V1C
* `"t"` - Sonoff T1/T2/T3/TX-1C
* `"pow"` - Sonoff POW/R2
* `"iw"` - Sonoff IW100/IW101
* `"s"` - Sonoff S20/S26/S31/S55
* `"micro"` - Sonoff Micro
* `"slampher"` - Sonoff SLAMPHER/R2
* `"gddc5"` - Eachen GD-DC5
* `"king"` - KingArt KING-Q4
* `"zb"` - Zigbee Single Switch (BASICZBR3/ZBMINI/S31ZB)

<sup>1</sup> Required with Eachen GD-DC5 - set to `"gddc5"` to show accessory as a garage door.

</td>
</tr>
<tr>
<td><code>label</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>This setting has no effect except to help identify this device.</td>
</tr>
<tr>
<td><code>showAs</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td align="center"></td>
<td>

Expose this device as a different HomeKit accessory type.

Has no effect if `deviceModel` is `"gddc5"`.

* `"default"` - 1 Switch (Default)
* `"outlet"` - 1 Outlet
* `"purifier"` - 1 Air Purifier
* `"doorbell"` - 1 Doorbell
* `"garage"` - 1 Garage Door
* `"valve"` - 1 Irrigation Valve
* `"lock"` - 1 Lock
* `"p_button"` - 1 Programmable Button
* `"sensor"` - 1 Sensor
* `"tap"` - 1 Tap/Faucet

</td>
</tr>
<tr>
<td><code>inUsePowerThreshold</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>0</code></td>
<td align="center"><code>0</code></td>
<td>

Only has effect when `deviceModel` is `"pow"` or `"iw"` and `showAs` is `"outlet"`.

HomeKit will set the 'In Use' status of outlet devices to true when the wattage is above this number


</td>
</tr>
<tr>
<td><code>sensorType</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>"motion"</code></td>
<td align="center"></td>
<td>

The type of sensor to show in HomeKit if `showAs` is `"sensor"`.

* `"motion"` - Motion Sensor (Default)
* `"smoke"` - Smoke/Fire Sensor
* `"water"` - Water/Leak Sensor
* `"co"` - Carbon Monoxide Sensor
* `"co2"` - Carbon Dioxide Sensor
* `"occupancy"` - Occupancy Sensor
* `"contact"` - Contact Sensor

</td>
</tr>
<tr>
<td><code>operationTime</code></td>
<td align="center"><code>int</code></td>
<td align="center">See <sup>2</sup></td>
<td align="center"><code>100</code></td>
<td align="center"><code>20</code></td>
<td>

<sup>2</sup> Required if `deviceModel` is `"gddc5"` or `showAs` is `"garage"` or `"lock"`.

* Garage Door - the time to open/close the door
* Lock - the time to show as unlocked

This setting is in deciseconds - count the time in seconds and multiply by 10, for example `75` for 7.5 seconds.

</td>
</tr>
<tr>
<td><code>operationTimeDown</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>-</code></td>
<td align="center"><code>20</code></td>
<td>

Only has effect if `showAs` is `"garage"`.

If your garage door has a different operation time for up and down, use this setting to specify the operation time DOWN (in deciseconds) and the other setting to specify the operation time UP.

This setting is in deciseconds - count the time in seconds and multiply by 10, for example `75` for 7.5 seconds.

</td>
</tr>
<tr>
<td><code>sensorId</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

Only has effect if `showAs` is `"garage"`.

Enter the 10 digit eWeLink Device ID for a DW2 or Zigbee contact sensor that can be used to determine the current state of the garage door.

</td>
</tr>
<tr>
<td><code>hideSensor</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `showAs` is `"garage"`.

Hide the contact sensor (defined above in `sensorId`) from showing in HomeKit.

</td>
</tr>
<tr>
<td><code>obstructId</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"gddc5"` or `showAs` is `"garage"`.

An optional switch that will trigger the Obstruction Detected feature depending on its value.

</td>
</tr>
<tr>
<td><code>ipAddress</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

You can manually set the IP address for this device if it cannot be discovered by the plugin.

Has no effect if `deviceModel` is `"king"` or `"zb"`.

</td>
</tr>
<tr>
<td><code>overrideLogging</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td align="center"></td>
<td>

Override global logging setting for this device.

* `"default"` - follows global setting
* `"standard"` for standard logging
* `"debug"` for debug logging
* `"disable"` to disable all accessory logging

</td>
</tr>
</table>

### Examples

An example to set a custom IP and no disabling all accessory logging.

```json
"singleDevices": [
   {
      "deviceId": "10009553c8",
      "deviceModel": "t",
      "ipAddress": "192.168.1.13",
      "overrideLogging": "disable"
      
   }
]
```

An example for a POWR2 device to set the `OutletInUse` state to true only when the when power is over 5W

```json
"singleDevices": [
   {
      "deviceId": "10009553c8",
      "deviceModel": "pow",
      "inUsePowerThreshold": 5
   }
]
```

### Accessory Simulations

* [[1 Garage Door (with single channel device)]]
* [[1 Garage Door (with Eachen GDDC5)]]

#### Documentation Pending

* 1 Lock (with single or multi channel device)
* 1 Tap/Faucet (with single or multi channel device)
* 1 Irrigation Valve (with single or multi channel device)
* 1 Sensor (with single or multi channel device)
* 1 Programmable Button (with single or multi channel device)
* 1 Doorbell (with single or multi channel device)