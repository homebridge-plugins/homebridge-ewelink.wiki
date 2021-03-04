> If you are using v4.7.6 or below, please see [[Configuration (v4)]]

## Required Settings
Add the following to your configuration file in the appropriate place. These following are the basic required fields.
```json
{
   "name": "eWeLink",
   "countryCode": "your-ewelink-country-code (eg 44 for UK, 1 for USA, 55 for Brazil)",
   "username": "your-ewelink-username (either full phone (eg +8613185260282) or email address)",
   "password": "your-ewelink-password",
   "platform": "eWeLink"
}
```

⚠️ The `"platform": "eWeLink"` line **must not** be changed.

## Optional Settings

<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Default</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>mode</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>"auto"</code></td>
<td>

This setting defines how the plugin communicates with your devices. Options are:

* <code>auto</code> to use both LAN and Cloud mode
* <code>wan</code> to just use Cloud mode
* <code>lan</code> to just use LAN mode

For further guidance, please refer to [[Connection Methods]].
</td>
</tr>
<tr>
<td><code>disableDeviceLogging</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, device updates will not be added to the log.</td>
</tr>
<tr>
<td><code>debug</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, debug information will be added to the log.</td>
</tr>
<tr>
<td><code>debugFakegato</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the included Fakegato library will debug to the log.</td>
</tr>
<tr>
<td><code>disablePlugin</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the plugin will remove all accessories and not load the plugin on restart.</td>
</tr>
<tr>
<td><code>singleDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your single-channel switch, light switch and Slampher devices.
* `deviceId` - eWeLink Device ID
* `label` - This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration
* `showAsOutlet` - If <code>true</code>,  this accessory will show as an outlet in HomeKit instead of a switch
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin
* `overrideDisabledLogging` - If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Some Switch",
      "showAsOutlet": false,
      "ipAddress": "192.168.4.10",
      "overrideDisabledLogging": true
   }
]
```

</td>
</tr>
<tr>
<td><code>multiDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your multi-channel switch and light switch devices.
* `deviceId` - eWeLink Device ID
* `label` - This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration
* `hideChannels` - A comma separated list of channels to hide for this device. For example `"0"` or `"0,1,2"`
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin
* `overrideDisabledLogging` - If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Front Lights",
      "hideChannels": "2,3",
      "ipAddress": "192.168.4.10",
      "overrideDisabledLogging": true
   }
]
```

</td>
</tr>
<tr>
<td><code>outletDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your outlet devices.
* `deviceId` - eWeLink Device ID
* `label` - This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration
* `showAsSwitch` - If <code>true</code>, this accessory will show as a switch in HomeKit instead of an outlet
* `inUsePowerThreshold` - HomeKit will set the 'In Use' status of outlet devices to true when the wattage is above this number. Must be `0` or more
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin
* `overrideDisabledLogging` - If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Washing Machine Outlet",
      "showAsSwitch": false,
      "inUsePowerThreshold": 5,
      "ipAddress": "192.168.4.10",
      "overrideDisabledLogging": true
   }
]
```

</td>
</tr>
<tr>
<td><code>lightDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your dimmer, bulb and LED strip devices.
* `deviceId` - eWeLink Device ID
* `label` - This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration
* `bulbModel` - Should be `"bulbB02BA60"`, `"bulbB02FA60"` or `"bulbB02FST64"` if the device is one of these models
* `brightnessStep` - A minimum step for the brightness slider in the Home app. Must be `1` or more
* `adaptiveLightingShift` - An adjustment factor for Adaptive Lighting. The mired value for each update will be increased by this setting, making the light appear warmer. A value in the range 50-200 should be appropriate. Must be `0` or more
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin. Only applicable to the Sonoff D1
* `overrideDisabledLogging` - If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Bedroom Lamp",
      "bulbModel": "",
      "brightnessStep": 10,
      "adaptiveLightingShift": 0,
      "overrideDisabledLogging": true
   }
]
```

</td>
</tr>
<tr>
<td><code>thDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your thermostat and TH10/16 devices.
* `deviceId` - eWeLink Device ID
* `label` - This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration
* `hideSwitch` - If <code>true</code>, this accessory will hide the TH10/16 switch from HomeKit
* `offset` - You can offset the temperature that the sensor reads. An offset of 2 means 2 degrees will be added to the recorded temperature. Can be positive or negative and can include a decimal point '.'
* `overrideDisabledLogging` - If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Fish Tank Sensor",
      "hideSwitch": false,
      "offset": -2.5,
      "overrideDisabledLogging": true
   }
]
```

</td>
</tr>
<tr>
<td><code>fanDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your iFan devices.
* `deviceId` - eWeLink Device ID
* `label` - This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration
* `hideLight` - If <code>true</code>,  the light switch will be hidden from HomeKit
* `overrideDisabledLogging` - If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Kitchen Fan",
      "hideLight": true,
      "overrideDisabledLogging": true
   }
]
```

</td>
</tr>
<tr>
<td><code>sensorDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your DW2 and Zigbee sensor devices.
* `deviceId` - eWeLink Device ID
* `label` - This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration
* `lowBattThreshold` - HomeKit will set the low battery status for this device when the battery (if it has one) reaches this percentage level. Must be `5` or more
* `hideLongDouble` - If <code>true</code>, double and long press options will be hidden for this Zigbee Button
* `scaleBattery` - If <code>true</code>, the battery reading for this Zigbee Contact Sensor will be multiplied by 10
* `sensorTimeDifference` - An offset in seconds to ignore any notifications if they is a delay between this Zigbee Motion Sensor detecting something and the plugin receiving the notification. Must be `10` or more
* `overrideDisabledLogging` - If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Bathroom Motion Sensor",
      "lowBattThreshold": 15,
      "hideLongDouble": true,
      "scaleBattery": false,
      "sensorTimeDifference": 120,
      "overrideDisabledLogging": true
   }
]
```

</td>
</tr>
<tr>
<td><code>bridgeSensors</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Please see [[RF Bridge Sensors]] for further explanations about these options and for configuration examples.

* `fullDeviceId` - Device ID of the sensor (13 digits normally in the format 1000ab23cdSW2)
* `label` - This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration
* `type` - Must be `water`, `smoke`, `co`, `co2`, `contact`, `occupancy` or `motion`
* `sensorTimeLength` - The number of seconds which the sensor tile in the Home app will light up for if this sensor is activated. Must be `1` or more
* `sensorTimeDifference` - An offset in seconds to ignore any notifications if they is a delay between a sensor detecting something and the plugin receiving the notification. Must be `10` or more
* `overrideDisabledLogging` - If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true

</td>
</tr>
<tr>
<td><code>groups</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Please see [[Accessory Simulations]] for further explanations about these options and for configuration examples.

* `deviceId` - eWeLink Device ID
* `label` - This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration
* `type` - Must be `garage`, `garage_two`, `garage_four`, `garage_eachen`, `blind`, `door`, `window`, `lock`, `tap`, `valve`, `valve_two`, `valve_four` or `switch_valve`
* `setup` - Must be `oneSwitch` or `twoSwitch` for `type:garage,lock,tap,valve` depending on if you use a single or multi-channel device. Can be left blank for other `type`s
* `operationTime` - is the time in deciseconds that the garage/blind/door/window takes to open/close, lock stays unlocked for, or left blank for taps and valves. Must be `20` or more
* `sensorId` - A DW2 sensor can be used for `type:garage` to determine the current state of the garage
* `obstructId` - An optional switch that will trigger the Obstruction Detected feature depending on its value and can only be used for `type:garage,garage_eachen`
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin
* `overrideDisabledLogging` - If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true

</td>
</tr>
<tr>
<td><code>ignoredDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of devices to ignore by eWeLink Device ID. For example:

```json
[
   "10009553c8"
]
```

</td>
</tr>
</table>