⚠️ It is recommended (and easier) to use the Homebridge/HOOBS UI plugin settings screen to configure the plugin

> If you are using v6.8.0 or below, please see [[Configuration (v6)]]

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
<td align="center"><code>str</code></td>
<td align="center"><code>"auto"</code></td>
<td>

This setting defines how the plugin communicates with your devices. Options are:

* <code>"auto"</code> to use both LAN and Cloud mode
* <code>"wan"</code> to just use Cloud mode
* <code>"lan"</code> to just use LAN mode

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
<td align="center"><code>str</code></td>
<td align="center"><code>"+44"</code></td>
<td>Override the default country code, may help with login issues for users in other regions.</td>
</tr>
<tr>
<td><code>httpHost</code></td>
<td align="center"><code>str</code></td>
<td align="center"><code>""</code></td>
<td>Override the default API host, may help with login issues for users in other regions.</td>
</tr>
<tr>
<td><code>apiPort</code></td>
<td align="center"><code>int</code></td>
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

Optional configuration for single-channel switch, outlet and light switch devices.

See [[Single Channel Devices]] for a further explanation about this option and configuration examples.

</td>
</tr>
<tr>
<td><code>multiDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Optional configuration for multi-channel switch, outlet and light switch devices.

See [[Multi Channel Devices]] for a further explanation about this option and configuration examples.

</td>
</tr>
<tr>
<td><code>lightDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Optional configuration for dimmer, bulb and LED strip devices.

See [[Light Devices]] for a further explanation about this option and configuration examples.

</td>
</tr>
<tr>
<td><code>thDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Optional configuration for thermostat and TH10/16 devices.

See [[Thermostat Devices]] for a further explanation about this option and configuration examples.

</td>
</tr>
<tr>
<td><code>fanDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Optional configuration for iFan devices.

See [[Fan Devices]] for a further explanation about this option and configuration examples.

</td>
</tr>
<tr>
<td><code>sensorDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Optional configuration for DW2 and Zigbee sensor devices.

See [[Sensor Devices]] for a further explanation about this option and configuration examples.

</td>
</tr>
<tr>
<td><code>rfDevices</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Optional configuration for RF Bridge devices.

See [[RF Devices]] for a further explanation about this option and configuration examples.

</td>
</tr>
<tr>
<td><code>bridgeSensors</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Optional configuration for RF Bridge subdevices.

See [[RF Bridge Sensors]] for a further explanation about this option and configuration examples.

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