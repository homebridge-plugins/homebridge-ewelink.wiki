Use the 'Sensor Devices' (`sensorDevices[]`) configuration section to customise how your DW2 and Zigbee sensor devices are exposed to HomeKit.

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

* `"dw"` - Sonoff DW2-Wifi
* `"snzb01"` - Sonoff SNZB-01 Button
* `"snzb02"` - Sonoff SNZB-02 Temp/Humidity
* `"snzb03"` - Sonoff SNZB-03 Motion
* `"snzb04"` - Sonoff SNZB-04 Door/Window
* `"leak"` - Zigbee Leak Sensor

</td>
</tr>
<tr>
<td><code>showAs</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"dw"`.

Expose this device as a different HomeKit accessory type.

* `"default"` - 1 Contact Sensor (Default)
* `"sensor_leak"` - 1 Leak Sensor

</td>
</tr>
<tr>
<td><code>lowBattThreshold</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>25</code></td>
<td align="center"><code>5</code></td>
<td>

HomeKit will set the low battery status for this device when the battery (if it has one) reaches this percentage level.

</td>
</tr>
<tr>
<td><code>offset</code></td>
<td align="center"><code>num</code></td>
<td align="center">No</td>
<td align="center"><code>0</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"snzb02"`.

You can offset the temperature that the SNZB-02 sensor reads. An offset of `2` means 2 degrees will be added to the recorded temperature. Can be positive or negative and can include a decimal point '.'.

</td>
</tr>
<tr>
<td><code>offsetFactor</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"snzb02"` and `offset` is set.

If `true`, the temperature is multiplied by `offset` instead of adding it.

</td>
</tr>
<tr>
<td><code>humidityOffset</code></td>
<td align="center"><code>num</code></td>
<td align="center">No</td>
<td align="center"><code>0</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"snzb02"`.

You can offset the humidity that the SNZB-02 sensor reads. An offset of `2` means 2% will be added to the recorded relative humidity. Can be positive or negative. Whole numbers only.

</td>
</tr>
<tr>
<td><code>humidityOffsetFactor</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"snzb02"` and `humidityOffset` is set.

If `true`, the humidity is multiplied by `humidityOffset` instead of adding it.

</td>
</tr>
<tr>
<td><code>hideLongDouble</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"snzb01"`.

If `true`, double and long press options will be hidden for this Zigbee Button.

</td>
</tr>
<tr>
<td><code>scaleBattery</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td align="center"></td>
<td>

Only has effect if `deviceModel` is `"snzb04"`.

If `true`, the battery reading for this Zigbee Contact Sensor will be multiplied by 10.

</td>
</tr>
<tr>
<td><code>sensorTimeDifference</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>60</code></td>
<td align="center"><code>5</code></td>
<td>

Only has effect if `deviceModel` is `"snzb01"`, `"snzb03"` or `"leak"`.

An offset in seconds to ignore notifications if the delay between this Zigbee Motion/Leak activating or Zigbee Button press and the plugin receiving the notification is greater than this number.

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

An example to add a temperature offset of `6.5` and a humidity offset of `-3` for a Sonoff SNZB-02 Temp/Humidity sensor:

```json
"sensorDevices": [
   {
      "deviceId": "a0009553c8",
      "deviceModel": "snzb02",
      "offset": 6.5,
      "humidityOffset": -3
   }
]
```

### Accessory Simulations

#### Documentation Pending

* 1 Leak Sensor (with Sonoff DW2) (see [video](https://www.youtube.com/watch?v=YFu2LZfrrqs))