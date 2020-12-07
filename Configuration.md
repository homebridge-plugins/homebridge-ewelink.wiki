### Required Configuration
> ⚠️ It is no longer necessary and not recommended to use a "secondary" eWeLink account with your devices shared to it. Please use your main eWeLink account credentials for this plugin.

Add the following to your Homebridge configuration file in the appropriate place. These following are the basic required fields.
```json
{
   "platform": "eWeLink",
   "name": "eWeLink",
   "username": "your-ewelink-username (either full phone number (eg +8613185260282) or email address)",
   "password": "your-ewelink-password",
   "countryCode": "your-ewelink-country-code (eg 44 for UK, 1 for USA, 55 for Brazil)"
}
```

> Please note the `"platform" : "eWeLink",` line **must not** be changed.

### Additional Configuration
All of these settings are optional - just pick and choose the ones you require.
<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Default</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>debug</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If set to <code>true</code> then more information will be added to the Homebridge log.</td>
</tr>
<tr>
<td><code>debugReqRes</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If set to <code>true</code>, HTTP, web socket and LAN mode messages will be added to the log. Not recommended for long-term use.</td>
</tr>
<tr>
<td><code>disableHTTPRefresh</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If set to <code>true</code>, devices will not be refreshed with their most recent status from eWeLink when Homebridge starts. This setting can be useful for users who block their devices from accessing the internet.</td>
</tr>
<tr>
<td><code>disableLANMode</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If set to <code>true</code>, all device updates will be sent straight to the cloud.</td>
</tr>
<tr>
<td><code>disablePlugin</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>Setting this to <code>true</code> will disable the plugin from loading when Homebridge (re)starts, also removing any eWeLink accessories.</td>
</tr>
<tr>
<td><code>hideDevFromHB</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of eWeLink devices to hide from Homebridge. For example <code>"10009553c8"</code> or multiple devices separated with a comma <code>"10009553c8,10009553c9"</code>.</td>
</tr>
<tr>
<td><code>hideChanFromHB</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of light/switch channels to hide from Homebridge. For example <code>"10009553c8SW0"</code> or multiple channels separated with a comma <code>"10009553c8SW0,10009553c8SW1,10009553c9SW2"</code>.</td>
</tr>
<tr>
<td><code>outletAsSwitch</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of eWeLink outlet devices to show as switches in Homebridge. For example '10009553c8' or multiple separated with a comma '10009553c8,10009553c9'</td>
</tr>
<tr>
<td><code>inUsePowerThreshold</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>0</code></td>
<td>Homebridge will set the 'In Use' status of outlet devices to true when the wattage is above this number.</td>
</tr>
<tr>
<td><code>hideLightFromFan</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of eWeLink iFan devices for which the light will be hidden from Homebridge. For example <code>"10009553c8"</code> or multiple separated with a comma <code>"10009553c8,10009553c9"</code>.</td>
</tr>
<tr>
<td><code>hideSwitchFromTH</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of TH10/TH16 devices for which the switch will be hidden from Homebridge. For example <code>"10009553c8"</code> or multiple separated with a comma <code>"10009553c8,10009553c9"</code>.</td>
</tr>
<td><code>thAsThermostat</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of TH10/TH16 devices to show as thermostats. For example <code>"10009553c8"</code> or multiple separated with a comma <code>"10009553c8,10009553c9"</code>.</td>
</tr>
<tr>
<td><code>thTempOffset</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

You can offset the temperature that the sensor reads. An offset of `2` means 2 degrees will be added to the recorded temperature. `offset` can be negative/positive and can include a decimal point ".".
```json
[
   { "deviceId": "10009553c8", "offset": 2 }
]
```
Another example with multiple devices:
```json
[
   { "deviceId": "10009553c8", "offset": 1.5 },
   { "deviceId": "10009553c7", "offset": -3 }
]
```
</td>
</tr>
<tr>
<td><code>resetRFBridge</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>Setting this to <code>true</code> will remove and re-add these RF Bridges on Homebridge restart. This can be useful when adding/removing sensors to the RF Bridge and need to 'refresh' the sub-devices in Homebridge. For example <code>"10009553c8"</code> or multiple separated with a comma <code>"10009553c8,10009553c9"</code>.</td>
</tr>
<tr>
<td><code>lowBattThreshold</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>25</code></td>
<td>Homebridge will set the low battery status for supported devices when the device battery reaches this percentage level.</td>
</tr>
<tr>
<td><code>sensorTimeDifference</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>120</code></td>
<td>An offset in seconds to ignore any notifications if they is a delay between a sensor detecting something and Homebridge receiving the notification.</td>
</tr>
<tr>
<td><code>hideZBLDPress</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If enabled, double and long press options will be hidden for the ZigBee button.</td>
</tr>
<tr>
<td><code>groups</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Value for `type` must be `garage`, `garage_two`, `garage_eachen`, `blind`, `lock`, `valve`, `valve_two` or `switch_valve`. Value for `setup` must be `"oneSwitch"` or `"twoSwitch"` for `type:garage`, and can be any value for blinds, locks and valves. Value for `operationTime` is the amount of time in deciseconds that the blind or garage door takes to open/close, that the lock stays unlocked for, or for valves an initial time to pass to HomeKit. `sensorId` is optional and can only be used `type:garage` or `type:garage_two`.

Example:
```json
[
   {
      "deviceId": "10009553c8",
      "type": "garage",
      "setup": "oneSwitch",
      "operationTime": 75,
      "sensorId": "10009553c9"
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
      "deviceId": "10009553c8",
      "type": "water",
      "fullDeviceId": "10009553c8SW1",
      "sensorTimeLength": 60
   },
   {
      "deviceId": "10009553c8", 
      "type": "contact",
      "fullDeviceId": "10009553c8SW2",
      "sensorTimeLength": 10
   }
]
```

</td>
</tr>
<tr>
<td><code>nameOverride</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

You can override the default name that accessories are given when added to Homebridge. Example:
```json
[
   { "fullDeviceId": "10009553c8SWX", "deviceName": "My Lamp" }
]
```
Another example with multiple devices:
```json
[
   { "fullDeviceId": "10009553c8SWX", "deviceName": "My Lamp" },
   { "fullDeviceId": "10009553c7SW0", "deviceName": "Lights" },
   { "fullDeviceId": "10009553c7SW1", "deviceName": "Light 1" },
   { "fullDeviceId": "10009553c7SW2", "deviceName": "Light 2" },
   { "fullDeviceId": "10009553b6SWX", "deviceName": "RF Bridge" }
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
   { "deviceId": "10009553c8", "deviceIP": "192.168.1.14" }
]
```
Another example with multiple devices:
```json
[
   { "deviceId": "10009553c8", "deviceIP": "192.168.1.14" },
   { "deviceId": "10009553c7", "deviceIP": "192.168.1.17" },
   { "deviceId": "10009553b6", "deviceIP": "192.168.1.23" }
]
```
</td>
</tr>
</table>