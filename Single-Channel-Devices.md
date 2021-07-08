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
<td>eWeLink Device ID (10 characters e.g. <code>"10000abcde"</code>
</td>
</tr>
<tr>
<td><code>label</code></td>
<td align="center"><code>str</code></td>
<td align="center">No</td>
<td align="center"><code>""</code></td>
<td align="center"></td>
<td>This setting has no effect except to help identify this device</td>
</tr>
<tr>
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