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
<td><code>disablePlugin</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the plugin will remove all accessories and not load the plugin on restart.</td>
</tr>
<tr>
<td><code>ignoredDevices</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of devices to ignore by device id. For example <code>"10009553c8"</code> or multiple separated by a comma.</td>
</tr>
<tr>
<td><code>hideChanFromHB</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of light/switch channels to hide. For example <code>"10009553c8SW0"</code> or multiple separated by a comma.</td>
</tr>
<tr>
<td><code>switchAsOutlet</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of switch devices to show as outlets. For example <code>"10009553c8"</code> or multiple separated by a comma.</td>
</tr>
<tr>
<td><code>outletAsSwitch</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of outlet devices to show as switches. For example <code>"10009553c8"</code> or multiple separated by a comma.</td>
</tr>
<tr>
<td><code>inUsePowerThreshold</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>0</code></td>
<td>HomeKit will set the 'In Use' status of outlet devices to true when the wattage is above this number. Must be 0 or more.</td>
</tr>
<tr>
<td><code>hideLightFromFan</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of iFan devices for which the light will be hidden. For example <code>"10009553c8"</code> or multiple separated by a comma.</td>
</tr>
<tr>
<td><code>hideSwitchFromTH</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of TH10/TH16 devices for which the switch will be hidden. For example <code>"10009553c8"</code> or multiple separated by a comma.</td>
</tr>
<tr>
<td><code>resetRFBridge</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of RF Bridges to remove and re-add on restart. This is needed when adding/removed sub-devices from the RF Bridge. For example <code>"10009553c8"</code> or multiple separated by a comma.</td>
</tr>
<tr>
<td><code>lowBattThreshold</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>25</code></td>
<td>HomeKit will set the low battery status for supported devices when the device battery reaches this percentage level. Must be 5 or more.</td>
</tr>
<tr>
<td><code>sensorTimeDifference</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>120</code></td>
<td>An offset in seconds to ignore any notifications if they is a delay between a sensor detecting something and the plugin receiving the notification. This setting applies to sensors connected to RF/Zigbee Bridges. Must be 10 or more.</td>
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
<td><code>ipOverride</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Devices that support LAN mode will have their IP addresses automatically discovered. You can use this setting to override a device's IP which can be useful for example if you have devices located on a VLAN. Example:
```json
[
   {
      "deviceId": "10009553c8",
      "deviceIP": "192.168.1.14"
   }
]
```

</td>
</tr>
</table>

## Manual Settings
The following entries are not available to configure through the Homebridge UI interface. They can only be added by directly editing the config json file.

<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Default</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>debugFakegato</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the included Fakegato library will debug to the log.</td>
</tr>
<tr>
<td><code>bulbB02BA60</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of B02-B-A60 devices. This is necessary to set the mired range approproately. For example <code>"10009553c8"</code> or multiple separated by a comma.</td>
</tr>
<tr>
<td><code>bulbB02FST64</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of B02-F-ST64 devices. This is necessary to set the mired range approproately. For example <code>"10009553c8"</code> or multiple separated by a comma.</td>
</tr>
<tr>
<td><code>thTempOffset</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

You can offset the temperature that the sensor reads. An offset of `2` means 2 degrees will be added to the recorded temperature. `offset` can be negative/positive and can include a decimal point ".".
```json
[
   {
      "deviceId": "10009553c8",
      "offset": -1.5
   }
]
```
</td>
</tr>
<tr>
<td><code>hideZBLDPress</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, double and long press options will be hidden for the Zigbee button.</td>
</tr>
<tr>
<td><code>ZBDWBatt</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, the battery reading for the Zigbee Contact Sensor will be multiplied by three.</td>
</tr>
</table>
