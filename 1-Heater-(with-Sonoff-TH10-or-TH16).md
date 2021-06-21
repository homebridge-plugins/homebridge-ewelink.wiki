A fully working implementation of using a TH10/16 device as a heater is now available.

You can use the home app to choose a target temperature and the plugin will automatically turn ON the switch if the current temperature falls below this target temperature. The plugin will turn OFF the switch once the current temperature reaches the target temperature.

The plugin will use and setup the 'Auto' mode of the eWeLink app to do the above.

This can be useful if you have a heater connected to the TH device.

A simple configuration example:

```
[
   {
      "deviceId": "10009553c8",
      "type": "thermostat"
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
<td>In this case this must be set to <code>"thermostat"</code>.</td>
</tr>
<tr>
<td><code>overrideLogging</code></td>
<td align="center"><code>bool</code></td>
<td align="center">No</td>
<td align="center"><code>"default"</code></td>
<td>Override global logging setting for this device. Can be <code>default</code> (follows global setting), <code>standard</code> for standard logging, <code>debug</code> for debug logging or <code>disable</code> to disable accessory logging.</td>
</tr>
</table>