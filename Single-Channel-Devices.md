Use the 'Single Channel Devices' (`singleDevices[]`) configuration section to customise how your single-channel switch, outlet and light switch devices are exposed to HomeKit. 

See [[Supported Devices]] to see which devices can be customised using the 'Single Channel Devices' section.

The easiest way to customise these devices is via the Homebridge/HOOBS UI. However, if you prefer to edit your Homebridge config file manually then here is a list of the options and and an example:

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
<td><code>deviceId</code></td>
<td align="center"><code>str</code></td>
<td align="center">Yes</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>eWeLink Device ID (10 characters e.g. <code>"10000abcde"</code>.</td>
</tr>
<tr>
<td><code>deviceModel</code></td>
<td align="center"><code>str</code></td>
<td align="center">See <sup>1</sup></td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>

Set the model for this device.

* `"single"` - Sonoff BASIC/MINI/RF/SV/RE5V1C
* `"t"` - Sonoff T1/T2/T3/TX-1C
* `"pow"` - Sonoff POW/R2
* `"iw"` - Sonoff IW100/IW101
* `"s"` - Sonoff S20/S26/S31/S55
* `"micro"` - Sonoff Micro
* `"slampher"` - Sonoff SLAMPHER/R2
* `"gddc5"` - Eachen GD-DC5
* `"king"` - KingArt KING-Q4
* `"zb"` - Zigbee Single Switch (BASICZBR3/ZBMINI/S31ZB)

<sup>1</sup> Required with Eachen GD-DC5 - set to `"gddc5"` to show accessory as a garage door.

</td>
</tr>
<tr>
<td><code>label</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>This setting has no effect except to help identify this device.</td>
</tr>
<tr>
<td><code>showAs</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td align="center"></td>
<td>

Expose this device as a different HomeKit accessory type.

* `"default"` - 1 Switch (Default)
* `"outlet"` - 1 Outlet
* `"purifier"` - 1 Air Purifier
* `"doorbell"` - 1 Doorbell
* `"garage"` - 1 Garage Door
* `"valve"` - 1 Irrigation Valve
* `"lock"` - 1 Lock
* `"p_button"` - 1 Programmable Button
* `"sensor"` - 1 Sensor
* `"tap"` - 1 Tap/Faucet

Has no effect if `deviceModel` is `"gddc5"`.

</td>
</tr>
<tr>
<td><code>inUsePowerThreshold</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>0</code></td>
<td align="center"><code>0</code></td>
<td>

HomeKit will set the 'In Use' status of outlet devices to true when the wattage is above this number

Only has effect when `deviceModel` is `"pow"` or `"iw"` and `showAs` is `"outlet"`.

</td>
</tr>
</table>

```json
"singleDevices": [
   {
      "deviceId": "10009553c8"
   },
   {
      "deviceId": "10009553c9"
   }
]
```