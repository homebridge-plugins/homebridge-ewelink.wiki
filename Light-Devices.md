Use the 'Light Devices' (`lightDevices[]`) configuration section to customise how your dimmer, bulb and LED strip devices are exposed to HomeKit.

See [[Supported Devices]] to see which devices can be customised using this section.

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
<td><code>label</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>This setting has no effect except to help identify this device.</td>
</tr>
<tr>
<td><code>deviceId</code></td>
<td align="center"><code>str</code></td>
<td align="center">Yes</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>eWeLink Device ID (10 characters e.g. <code>"10000abcde"</code>.</td>
</tr>
<tr>
<td><code>ignoreDevice</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>If <code>true</code>, this accessory will be removed and ignored from HomeKit.</td>
</tr>
<tr>
<td><code>deviceModel</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

Set the model for this device.

* `"d1"` - Sonoff D1/R2
* `"b1"` - Sonoff B1/R2
* `"l1"` - Sonoff L1/L2/Lite
* `"bulbB02BA60"` - Sonoff B02-B-A60
* `"bulbB02FA60"` - Sonoff B02-F-A60
* `"bulbB02FST64"` - Sonoff B02-F-ST64
* `"bulbB05BA60"` - Sonoff B05-B-A60
* `"bulbB05BLA19"` - Sonoff B05-BL-A19
* `"king"` - KingArt KING-M4
* `"zl_d"` - Zigbee Light (Dimmer)
* `"zl_dc"` - Zigbee Light (Dimmer + CCT)

</td>
</tr>
<tr>
<td><code>showAs</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"d1"` or `"king"`.

Expose this device as a different HomeKit accessory type.

* `"default"` - 1 Light (Default)
* `"fan"` - 1 Fan

</td>
</tr>
<tr>
<td><code>brightnessStep</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>1</code></td>
<td align="center"><code>1</code></td>
<td>

Only has effect if `deviceModel` is **not** `"b1"`.

A minimum step for the brightness slider in the Home app.

</td>
</tr>
<tr>
<td><code>adaptiveLightingShift</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>0</code></td>
<td align="center"><code>-1</code></td>
<td>

Only has effect if `deviceModel` is `"l1"`, `"bulbB02BA60"`, `"bulbB05BA60"`, `"bulbB02FA60"`, `"bulbB02FST64"`, `"bulbB05BLA19"` or `"zl_dc"`.

The mired for each Adaptive Lighting update will be increased by this value, making the light appear warmer. Set to `-1` to remove Adaptive Lighting feature.

</td>
</tr>
<tr>
<td><code>offlineAsOff</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

If <code>true</code>, this accessory will show as off if reported offline.

</td>
</tr>
<tr>
<td><code>ipAddress</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"d1"` or `"bulbB05BLA19"`.

You can manually set the IP address for this device if it cannot be discovered by the plugin.

</td>
</tr>
<tr>
<td><code>overrideLogging</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"></td>
<td align="center"></td>
<td>

Override global logging setting for this device. Leave this out to follow the global setting.

* `"standard"` for standard logging
* `"debug"` for debug logging
* `"disable"` to disable all accessory logging

</td>
</tr>
</table>

### Examples

An example to set a custom IP and no disabling all accessory logging for a Sonoff D1:

```json
"lightDevices": [
   {
      "deviceId": "10009553c8",
      "deviceModel": "d1",
      "ipAddress": "192.168.1.13",
      "overrideLogging": "disable"
      
   }
]
```

An example for a generic Zigbee Light (Dimmer + CCT) (connected to Sonoff Zigbee Hub), setting a brightness step to 10% and disabling adaptive lighting feature:

```json
"lightDevices": [
   {
      "deviceId": "10009553c8",
      "deviceModel": "zl_dc",
      "adaptiveLightingShift": -1,
      "brightnessStep": 10
   }
]
```