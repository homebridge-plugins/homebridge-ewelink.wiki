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
* `showAsOutlet` - If <code>true</code>,  this accessory will show as an outlet in HomeKit instead of a switch
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "showAsSwitch": false,
      "ipAddress": "192.168.4.10"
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
* `hideChannels` - A comma separated list of channels to hide for this device. For example `"0"` or `"0,1,2"`
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "hideChannels": "2,3",
      "ipAddress": "192.168.4.10"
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
* `showAsSwitch` - If <code>true</code>, this accessory will show as a switch in HomeKit instead of an outlet
* `inUsePowerThreshold` - HomeKit will set the 'In Use' status of outlet devices to true when the wattage is above this number. Must be `0` or more
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "showAsSwitch": false,
      "inUsePowerThreshold": 5,
      "ipAddress": "192.168.4.10"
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

An array of objects to define custom options for your light bulb and LED strip devices.
* `deviceId` - eWeLink Device ID
* `bulbModel` - Should be `"bulbB02BA60"`, `"bulbB02FA60"` or `"bulbB02FST64"` if the device is one of these models
* `brightnessStep` - A minimum step for the brightness slider in the Home app. Must be `1` or more
* `adaptiveLightingShift` - An adjustment factor for Adaptive Lighting. The mired value for each update will be increased by this setting, making the light appear warmer. A value in the range 50-200 should be appropriate. Must be `0` or more

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "bulbModel": "",
      "brightnessStep": 10,
      "adaptiveLightingShift": 0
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
* `hideSwitch` - If <code>true</code>, this accessory will hide the TH10/16 switch from HomeKit
* `offset` - You can offset the temperature that the sensor reads. An offset of 2 means 2 degrees will be added to the recorded temperature. Can be positive or negative and can include a decimal point '.'

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "hideSwitch": false,
      "offset": -2.5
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

Value for `type` must be `water`, `smoke`, `co`, `co2`, `contact`, `occupancy` or `motion`. Value for `sensorTimeLength` must be an integer and is the number of seconds that the sensor will be activated for in HomeKit.

Example:
```json
[
   {
      "fullDeviceId": "10009553c8SW1",
      "type": "water",
      "sensorTimeLength": 60
   }
]
```

</td>
</tr>
<tr>
<td><code>groups</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

* `type` must be `garage`, `garage_two`, `garage_four`, `garage_eachen`, `blind`, `lock`, `tap`, `valve`, `valve_two`, `valve_four` or `switch_valve`
* `setup` must be `oneSwitch` or `twoSwitch` for `type:garage,lock,tap,valve` depending on if you use a single or multi-channel device. Can be left blank for `type:blind`
* `operationTime` is the time in deciseconds that the blind or garage door takes to open/close, lock stays unlocked for, or left blank for taps and valves
* `sensorId` is optional and can only be used for `type:garage`
* `obstructId` is optional and can only be used for `type:garage,garage_eachen`

Please see [[Accessory Simulations]] for further explanations about these options and for configuration examples.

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