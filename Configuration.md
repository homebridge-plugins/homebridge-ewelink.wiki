⚠️ This configuration assumes the latest version of the plugin.

> If you are using v6.8.0 or below, please see [[Configuration (v6)]]

> If you are using v4.7.6 or below, please see [[Configuration (v4)]]

## Required Settings
Add the following to your configuration file in the appropriate place. The following are the basic required fields.
```json
{
   "name": "eWeLink",
   "username": "your-ewelink-username (either full phone (eg +8613185260282) or email address)",
   "password": "your-ewelink-password",
   "platform": "eWeLink"
}
```

* ⚠️ The `"platform": "eWeLink"` line **must not** be changed.
* It is recommended to use your main eWeLink account for the plugin (contrary to the past where a separate account was needed with devices shared to it)
* See [[Connection Methods]] for the exception when your eWeLink credentials can be removed from the configuration in LAN mode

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
<td><code>offlineAsNoResponse</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>Whether to mark cloud-offline accessories as 'No Response' in HomeKit. This setting has no effect if the plugin is in LAN mode and does not apply to Zigbee devices nor the DW2 sensor.</td>
</tr>
<tr>
<td><code>countryCode</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>"+44"</code></td>
<td>Override the default country code, may help with login issues for users in other regions.</td>
</tr>
<tr>
<td><code>httpHost</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>Override the default API host, may help with login issues for users in other regions.</td>
</tr>
<tr>
<td><code>apiPort</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>0</code></td>
<td>Port to use for the [[Internal API]]. Set to <code>0</code> to disable. Set to <code>1</code> to choose a randomly available port.</td>
</tr>
<tr>
<td><code>disableDeviceLogging</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>Global logging setting for accessory status changes. If <code>true</code> then accessory status changes will not be logged. This can also be set per accessory later in the config.</td>
</tr>
<tr>
<td><code>debug</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>Global logging setting for the plugin. If <code>true</code> then debug information will be added to the log. This can also be set per accessory later in the config.</td>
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
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Some Switch",
      "showAsOutlet": false,
      "ipAddress": "192.168.4.10",
      "overrideLogging": "default"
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
* `showAsOutlet` - If <code>true</code>,  this accessory will show as an outlets in HomeKit instead of a switches
* `inUsePowerThreshold` - Applies to DUALR3 devices. HomeKit will set the 'In Use' status of outlet devices to true when the wattage is above this number. Must be `0` or more
* `hideChannels` - A comma separated list of channels to hide for this device. For example `"0"` or `"0,1,2"`
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Front Lights",
      "showAsOutlet": false,
      "inUsePowerThreshold": 0,
      "hideChannels": "2,3",
      "ipAddress": "192.168.4.10",
      "overrideLogging": "standard"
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
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Washing Machine Outlet",
      "showAsSwitch": false,
      "inUsePowerThreshold": 5,
      "ipAddress": "192.168.4.10",
      "overrideLogging": "debug"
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
* `adaptiveLightingShift` - The mired for each Adaptive Lighting update will be increased by this value, making the light appear warmer. Set to <code>-1</code> to remove Adaptive Lighting feature. Must be <code>-1</code> or more
* `ipAddress` - You can manually set the IP address for this Sonoff D1 if it cannot be discovered by the plugin
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Bedroom Lamp",
      "bulbModel": "",
      "brightnessStep": 10,
      "adaptiveLightingShift": 0,
      "overrideLogging": "disable"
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
* `minTarget` - Minimum target temperature for TH10/16 thermostat simulation to show in HomeKit apps. Must be <code>0</code> or more
* `maxTarget` - Maximum target temperature for TH10/16 thermostat simulation to show in HomeKit apps. Must be<code>1</code> or more, and greater than the minimum value set above
* `offset` - You can offset the temperature that the sensor reads. An offset of <code>2</code> means 2 degrees will be added to the recorded temperature. Can be positive or negative and can include a decimal point '.'
* `humidityOffset` - You can offset the humidity that the sensor reads. An offset of <code>2</code> means 2% will be added to the recorded relative humidity. Can be positive or negative
* `ipAddress` - You can manually set the IP address for this Sonoff TH10/16 if it cannot be discovered by the plugin
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Fish Tank Sensor",
      "hideSwitch": false,
      "offset": -2.5,
      "humidityOffset": 0,
      "minTarget": 5,
      "maxTarget": 40,
      "ipAddress": "196.168.4.10",
      "overrideLogging": "default"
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
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Kitchen Fan",
      "hideLight": true,
      "overrideLogging": "standard"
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
* `offset` - You can offset the temperature that the SNZB-02 sensor reads. An offset of 2 means 2 degrees will be added to the recorded temperature. Can be positive or negative and can include a decimal point '.'
* `humidityOffset` - You can offset the temperature that the SNZB-02 sensor reads. An offset of <code>2</code> means 2% will be added to the recorded relative humidity. Can be positive or negative
* `hideLongDouble` - If <code>true</code>, double and long press options will be hidden for this Zigbee Button
* `scaleBattery` - If <code>true</code>, the battery reading for this Zigbee Contact Sensor will be multiplied by 10
* `sensorTimeDifference` - An offset in seconds to ignore notifications if the a delay between this Zigbee Motion activating or Zigbee Button press and the plugin receiving the notification is greater than this number. Must be `5` or more
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Bathroom Motion Sensor",
      "lowBattThreshold": 15,
      "offset": 0,
      "humidityOffset": 0,
      "hideLongDouble": true,
      "scaleBattery": false,
      "sensorTimeDifference": 60,
      "overrideLogging": "disable"
   }
]
```

</td>
</tr>
<tr>
<td><code>rfDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

An array of objects to define custom options for your RF Bridge devices.
* `deviceId` - eWeLink Device ID
* `label` - This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration
* `resetOnStartup` - If `true`, the plugin will remove and re-add all subdevices when the plugin initialises. Useful if adding or removing subdevices via the eWeLink app
* `ipAddress` - You can manually set the IP address for this device if it cannot be discovered by the plugin
* `overrideLogging` - Override global logging setting for this device. Can be `default` (follows global setting), `standard` for standard logging, `debug` for debug logging or `disable` to disable accessory logging

Example:

```json
[
   {
      "deviceId": "1000ab23cd",
      "label": "Main RF Bridge",
      "resetOnStartup": false,
      "ipAddress": "192.168.4.19",
      "overrideLogging": "debug"
   }
]
```

</td>
</tr>
<tr>
<td><code>bridgeSensors</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Please see [[RF Bridge Sensors]] for a further explanation about this option and configuration examples.</td>
</tr>
<tr>
<td><code>groups</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>Please see [[Accessory Simulations]] for a further explanation about this option and configuration examples.</td>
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

or multiple devices

```json
[
   "10009553c7",
   "10009553c8",
   "10009553c9"
]
```

</td>
</tr>
</table>