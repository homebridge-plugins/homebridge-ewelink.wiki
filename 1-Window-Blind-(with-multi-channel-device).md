⚠️ It is important to have:
* channel 0 connected to the 'up' motor and
* channel 1 connected to the 'down' motor

When fully opening/closing the blind, the plugin will turn the appropriate channel ON for the duration of the specified `operationTime` and then turn the channel OFF. When opening/closing the blinds to a custom position (e.g. 50% open) then the plugin will calculate the time that the channels need to be ON based on the `operationTime`.

The `operationTime` is defined in deciseconds so time how long it takes to open/close the window blind and multiply this by ten.

Since it is impossible for the device to report the correct position of the window blind to Homebridge, the plugin relies on a cached state which changes each time the blind is opened/closed. There may be times when this becomes out of sync. If this happens, please make sure the blind is fully closed, then remove the accessory from the Homebridge cache. The accessory will be added again with a CLOSED status which will match the blind.

A configuration example:

```
[
   {
      "deviceId": "10009553c8",
      "type": "blind",
      "operationTime": 80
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
<td>In this case this must be set to <code>"blind"</code>.</td>
</tr>
<tr>
<td><code>operationTime</code></td>
<td align="center"><code>int</code></td>
<td align="center">Yes</td>
<td align="center"><code>100</code></td>
<td>The time in deciseconds that the window blind takes to open/close. Must be <code>20</code> or more.</td>
</tr>
<tr>
<td><code>ipAddress</code></td>
<td align="center"><code>string</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td>You can manually set the IP address for this device if it cannot be discovered by the plugin.</td>
</tr>
<tr>
<td><code>overrideLogging</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td>Override global logging setting for this device. Can be <code>default</code> (follows global setting), <code>standard</code> for standard logging, <code>debug</code> for debug logging or <code>disable</code> to disable accessory logging.</td>
</tr>
</table>