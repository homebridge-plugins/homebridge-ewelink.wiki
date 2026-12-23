Use the 'Thermostat Devices' (`thDevices[]`) configuration section to customise how your thermostat and TH10/16 devices are exposed to HomeKit.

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
<td align="center">See <sup>1</sup></td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

Set the model for this device.

* `"th"` - Sonoff TH10/16 and THR316/320
* `"panel"` - Sonoff NSPanel
* `"sc"` - Sonoff SC
* `"hc"` - KKMOON HC-T010-EWF

</td>
</tr>
<tr>
<td><code>showAs</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"th"`.

Expose this device as a different HomeKit accessory type.

* `"default"` - 1 Switch + Sensors (Default)
* `"thermostat"` - 1 Thermostat
* `"heater"` - 1 Heater
* `"cooler"` - 1 Cooler
* `"humidifier"` - 1 Humidifier
* `"dehumidifier"` - 1 Dehumidifier

</td>
</tr>
<tr>
<td><code>showHeatCool</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"th"` and `showAs` is `"thermostat"`.

If <code>true</code>, the 'Heat' and 'Cool' modes will be shown in HomeKit.

</td>
</tr>
<tr>
<td><code>hideSwitch</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"th"` and `showAs` is `"default"`.

If `true`, this accessory will hide the TH10/16 switch from HomeKit.

</td>
</tr>
<tr>
<td><code>offset</code></td>
<td align="center"><code>num</code></td>
<td align="center">No</td>
<td align="center"><code>0</code></td>
<td align="center"></td>
<td>

You can offset the temperature that the sensor reads. An offset of `2` means 2 degrees will be added to the recorded temperature. Can be positive or negative and can include a decimal point '.'.

</td>
</tr>
<tr>
<td><code>offsetFactor</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `offset` is set.

If <code>true</code>, the `offset` value will be used as a factor, so the recorded temperature will be multiplied by this number instead.

</td>
</tr>
<tr>
<td><code>humidityOffset</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>0</code></td>
<td align="center"></td>
<td>

You can offset the humidity that the sensor reads. An offset of `2` means 2% will be added to the recorded relative humidity. Can be positive or negative.

</td>
</tr>
<tr>
<td><code>humidityOffsetFactor</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `humidityOffset` is set.

If <code>true</code>, the `humidityOffset` value will be used as a factor, so the recorded humidity will be multiplied by this number instead.

</td>
</tr>
<tr>
<td><code>targetTempThreshold</code></td>
<td align="center"><code>num</code></td>
<td align="center">No</td>
<td align="center"><code>0</code></td>
<td align="center"></td>
<td>

Only has effect if `showAs` is `"heater"`.

The device will only switch on when the current temperature is at least this far away from the target temperature. This can be useful if you do not need an exact temperature and want fewer on-off cycles. Must be positive and can include a decimal point.

</td>
</tr>
<tr>
<td><code>minTarget</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>10</code></td>
<td align="center"><code>0</code></td>
<td>

Only has effect if `deviceModel` is `"th"` and `showAs` is `"thermostat"`, `"heater"` or `"cooler"`.

Minimum target temperature to show in HomeKit apps.

</td>
</tr>
<tr>
<td><code>maxTarget</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>30</code></td>
<td align="center"><code>1</code></td>
<td>

Only has effect if `deviceModel` is `"th"` and `showAs` is `"thermostat"`, `"heater"` or `"cooler"`.

Maximum target temperature to show in HomeKit apps.

</td>
</tr>
<tr>
<td><code>ipAddress</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"th"` or `"panel"`.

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

An example to set a custom IP, hide the switch and set a temperature offset of `5.5` for a Sonoff TH16:

```json
"thDevices": [
   {
      "deviceId": "10009553c8",
      "deviceModel": "th",
      "showAs": "default",
      "hideSwitch": true,
      "offset": 5.5,
      "ipAddress": "192.168.1.16"
      
   }
]
```

### Accessory Simulations

* [[1 Heater (with Sonoff TH10 or TH16)]]
* [[1 Cooler (with Sonoff TH10 or TH16)]]
* [[1 Humidifier (with Sonoff TH10 or TH16)]]
* [[1 Dehumidifier (with Sonoff TH10 or TH16)]]

#### Documentation Pending

* 1 Thermostat (with Sonoff TH10 or TH16)