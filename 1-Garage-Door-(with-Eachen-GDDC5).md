This plugin can expose Eachen GD-DC5 devices to HomeKit for garage door functionality. It is important to have the Eachen's magnetic sensor mounted, as HomeKit's Door OPEN/CLOSED status is based off the true state of this sensor.

A basic single door configuration example:

```
[
   {
      "deviceId": "10009553c8",
      "type": "garage_eachen",
      "operationTime": 100,
   }
]
```

* If using the Homebridge UI, it's easier to use the plugin settings screen to configure the simulation
* If using the HOOBS UI, copy and paste the example above into the 'Groups' box on the plugin settings screen
* If manually editing the config JSON, don't forget to change the first line to `"groups": [`

## Available Options

<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Required</th>
<th>Default</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>deviceId</code></td>
<td align="center"><code>string</code></td>
<td align="center">Yes</td>
<td align="center"><code>""</code></td>
<td>eWeLink Device ID.</td>
</tr>
<tr>
<td><code>label</code></td>
<td align="center"><code>string</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td>This setting has no effect except to be a helpful label for identifying which device this is when editing the configuration.</td>
</tr>
<tr>
<td><code>type</code></td>
<td align="center"><code>string</code></td>
<td align="center">Yes</td>
<td align="center"><code>""</code></td>
<td>In this case this must be set to <code>"garage_eachen"</code>.</td>
</tr>
<tr>
<td><code>operationTime</code></td>
<td align="center"><code>int</code></td>
<td align="center">Yes</td>
<td align="center"><code>100</code></td>
<td>The time in deciseconds that the garage door takes to open/close. Must be <code>20</code> or more.</td>
</tr>
<tr>
<td><code>operationTimeDown</code></td>
<td align="center"><code>int</code></td>
<td align="center">No</td>
<td align="center"><code>100</code></td>
<td>If the garage door has a different operation time for up and down, use this setting to specify the operation time DOWN (in deciseconds) and the other setting to specify the operation time UP. Must be <code>20</code> or more.</td>
</tr>
<tr>
<td><code>obstructId</code></td>
<td align="center"><code>string</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td>eWeLink Device ID of the single-channel device used for the obstruction detection (see below).</td>
</tr>
<tr>
<td><code>overrideLogging</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td>Override global logging setting for this device. Can be <code>default</code> (follows global setting), <code>standard</code> for standard logging, <code>debug</code> for debug logging or <code>disable</code> to disable accessory logging.</td>
</tr>
</table>

## Obstruction Detection

It is also possible to use an additional single-channel device (i.e. Sonoff BASIC, MINI, etc.) to set the HomeKit 'Obstruction Detected' property of the garage. If this switch is ON then 'Obstruction Detected' will be set to 'Yes'. This can be configured by assigning the device under the `obstructId` option. This feature has been tested by connecting an E3JK-R4M1 photoelectric detector with (NO/NC) switch circuitry, connecting the (NO) circuit to a Sonoff MINI to turn it ON if the beam is broken.

**NOTICE**: HomeKit itself does not block activation of a door even if 'Obstruction Detected' is set to 'Yes'. Therefore, to prevent door activation when an object is in the door's path, it is strongly advised that the (NC) circuit of the photoelectric detector be used as an interrupt for the Eachen's activation circuit when the photoelectric beam is broken.

![Wiring Diagram](https://upload.wikimedia.org/wikipedia/commons/a/ab/Garage_Safe_Wiring.jpg)

A single door configuration example with an additional switch used for 'Obstruction Detected':

```
[
   {
      "deviceId": "10009553c8",
      "type": "garage_eachen",
      "operationTime": 100,
      "obstructId": "10009553c0"
   }
]
```

A multiple door configuration example, each with its own additional switch used for 'Obstruction Detected':

```
[
   {
      "deviceId": "10009553c8",
      "type": "garage_eachen",
      "operationTime": 100,
      "obstructId": "10009553c0"
   },
   {
      "deviceId": "10009553c9",
      "type": "garage_eachen",
      "operationTime": 100,
      "obstructId": "10009553c1"
   }
]
```