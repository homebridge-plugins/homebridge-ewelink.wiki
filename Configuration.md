### Required Configuration
Add the following to your Homebridge configuration file in the appropriate place. These following are the basic required fields.
```json
{
   "platform": "eWeLink",
   "name": "eWeLink",
   "username": "your-ewelink-username (either full phone number (eg +8613185260282) or email address)",
   "password": "your-ewelink-password",
   "countryCode": "your-ewelink-country-code (eg 44 for UK, 1 for USA, 55 for Brazil)"
}
```
> Please note the `"platform" : "eWeLink",` line **must not** be changed.

### Additional Configuration
All of these settings are optional - just pick and choose the ones you require.
<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Default</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>debug</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If set to <code>true</code> then more information will be added to the Homebridge log.</td>
</tr>
<tr>
<td><code>debugReqRes</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If set to <code>true</code>, HTTP, web socket and LAN mode messages will be added to the log. Not recommended for long-term use.</td>
</tr>
<tr>
<td><code>hideDevFromHB</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of eWeLink devices to hide from Homebridge. For example <code>"10009553c8"</code> or multiple devices separated with a comma <code>"10009553c8,10009553c9"</code>.</td>
</tr>
<tr>
<td><code>hideFromHB</code></td>
<td align="center"><code>string</code></td>
<td align="center"><code>""</code></td>
<td>A list of device channels to hide from Homebridge. For example <code>"10009553c8SW1"</code> or multiple channels separated with a comma <code>"10009553c8SW1,10009553c9SW2"</code>.</td>
</tr>
<tr>
<td><code>sensorTimeLength</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>2</code></td>
<td>The number of seconds which the sensor tile in the Home app will light up for if a sensor detects something.</td>
</tr>
<tr>
<td><code>sensorTimeDifference</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>120</code></td>
<td>An offset in seconds to ignore any notifications if they is a delay between a sensor detecting something and Homebridge receiving the notification.</td>
</tr>
<tr>
<td><code>groups</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Values for `type` can be `garage` or `blind`. Value for `setup` must be `"oneSwitch"`. Value for `operationTime` is the amount of time in deciseconds that the blind or garage door takes to open/close. Value for `inched` is `bool` depending on whether switch has inching setup in your eWeLink app. `sensorId` is optional.

Example:
```json
[
   {
      "deviceId": "10009553c8",
      "type": "garage",
      "sensorId": "10009553c9",
      "setup": "oneSwitch",
      "operationTime": 75,
      "inched": false
   }
]
```

</td>
</tr>
<tr>
<td><code>bridgeSensors</code></td>
<td align="center"><code>array</code></td>
<td align="center"><code>[]</code></td>
<td>

Values for `type` can be `water`, `smoke`, `co`, `co2`, `contact`, `occupancy`, `motion` and `button`.

Example:
```json
[
   {
      "deviceId": "10009553c8",
      "type": "water",
      "fullDeviceId": "10009553c8SW1"
   },
   {
      "deviceId": "10009553c8", 
      "type": "button",
      "fullDeviceId": "10009553c8SW2"
   }
]
```

</td>
</tr>
</table>