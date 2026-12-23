Use the 'Fan Devices' (`fanDevices[]`) configuration section to customise how your iFan devices are exposed to HomeKit.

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

* `"ifan"` - Sonoff iFan/02/03/04

</td>
</tr>
<tr>
<td><code>hideLight</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"ifan"`.

If `true`, the light switch will be hidden from HomeKit

</td>
</tr>
<tr>
<td><code>speedAsPercent</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"ifan"`.

If `true`, the fan speed shows as a percentage (low 33%, medium 66%, high 99%) instead of levels 1 to 3. Siri's low, medium and high only work with a percentage. Changing this re-adds the fan to HomeKit, so check any scenes or automations that use it.

</td>
</tr>
<tr>
<td><code>ipAddress</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"ifan"`.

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

An example to hide the light switch for an iFan03 device:

```json
"fanDevices": [
   {
      "deviceId": "10009553c8",
      "deviceModel": "ifan",
      "hideLight": true
   }
]
```