⚠️ It is important to have:
* channel 0 connected to the 'up' motor and channel 1 connected to the 'down' motor, and
* both channels 'inched' via the eWeLink app (I would recommend 0.5 seconds).

Your garage door must be able to respond to this 'pulse' by starting to move up/down and then stopping with another 'pulse'. The plugin will send an initial request to turn the switch ON (and then be turned off by the eWeLink 'inching' setting) and the garage door will start moving. The plugin will then send another request to turn the switch ON (and then be turned off by the eWeLink 'inching' setting) after the `operationTime` configuration setting to stop the garage door moving after the appropriate time.

The `operationTime` is defined in deciseconds so time how long it takes to open/close the garage and multiply this by ten.

It is possible to use a Sonoff DW2 sensor to determine the correct position of the garage door, using the `sensorId` option.

Since it is impossible for the switch to report the correct position of the garage doors to Homebridge, the plugin relies on a cached state which changes each time the garage doors are opened/closed. There may be times when this becomes out of sync. If this happens, please make sure all the garage doors are fully closed, then remove the accessory from the Homebridge cache. The accessory will be added again with a CLOSED status which will match the garage doors.

It is also possible to use an existing Sonoff single-channel device (BASIC, MINI, etc) as a DIY method to set the 'Obstruction Detected' property of the garage. If the switch is ON then 'Obstruction Detected' will be set to 'Yes'. This can be configured using the `obstructId` option.

An simple configuration example without a sensor or switch for 'Obstruction Detected':

```
[
   {
      "deviceId": "10009553c8",
      "type": "garage",
      "setup": "twoSwitch",
      "operationTime": 50
   }
]
```

A more complex example with both a sensor and a switch for 'Obstruction Detected':

```
[
   {
      "deviceId": "10009553c8",
      "type": "garage",
      "setup": "twoSwitch",
      "operationTime": 120,
      "sensorId": "10009553c9",
      "obstructId": "10009553c0"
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
<td>In this case this must be set to <code>"garage"</code>.</td>
</tr>
<tr>
<td><code>setup</code></td>
<td align="center"><code>string</code></td>
<td align="center">Yes</td>
<td align="center"><code>""</code></td>
<td>In this case this must be set to <code>"twoSwitch"</code>.</td>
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
<td><code>exposeContactSensor</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, a contact sensor will be exposed which can be useful to view history in the Eve app.</td>
</tr>
<tr>
<td><code>sensorId</code></td>
<td align="center"><code>string</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td>eWeLink Device ID of a DW2 sensor that can be used to determine the current state of the garage.</td>
</tr>
<tr>
<td><code>obstructId</code></td>
<td align="center"><code>string</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td>eWeLink Device ID of a single-channel device used for the obstruction detection.</td>
</tr>
<tr>
<td><code>ipAddress</code></td>
<td align="center"><code>string</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td>You can manually set the IP address for this device if it cannot be discovered by the plugin.</td>
</tr>
<tr>
<td><code>overrideDisabledLogging</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>false</code></td>
<td>If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true.</td>
</tr>
</table>