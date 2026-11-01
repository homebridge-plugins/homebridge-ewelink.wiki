The plugin will expose RF Bridge subdevices dependant on their eWeLink remote type:

- `1-button` will be exposed as a single accessory with one switch
- `2-button` will be exposed as a single accessory with two switches
- `3-button` will be exposed as a single accessory with three switches
- `4-button` will be exposed as a single accessory with four switches
- `Curtain` will be exposed as a single accessory with three switches - `ON` (open), `OFF` (close) and `Stop` (pause), or as a window blind, door or window (see `curtainType` below)
- `Alarm` will be exposed as a single accessory with one sensor

You can setup the type of sensor that is shown for the `Alarm` type. The instructions are detailed below. The valid options are:

- `motion` for a motion sensor (default)
- `water` for a leak sensor
- `smoke` for a smoke detector
- `co` for a carbon monoxide detector
- `co2` for a carbon dioxide detector
- `contact` for a contact sensor (this can be further customised in the Home app as a door/window/garage sensor)
- `occupancy` for an occupancy sensor, or
- `p_button` for a stateless programmable switch (to add HomeKit automation on single press), or
- `doorbell` for a doorbell (for doorbell press notifications only - accessory will show as unsupported)

1.  **Find 'Sensor Device ID'**

    To enable a different device type, you will need to find the 'Sensor Device ID' of the accessory. This can be found from the accessory information in the Home app under 'Serial Number'. It is the eWeLink Device ID of the RF Bridge followed by 'SW' followed by a number, for example `1000abcdeSW3`.

2. **Update the plugin settings**

    Once you have obtained the 'Sensor Device ID', then you can use the Homebridge/HOOBS UI plugin settings page to update the device. You'll need to add an entry under the 'RF Subdevices' section. Don't forget to click 'Save' (at the bottom of the screen) when finished.

    If you prefer to edit your Homebridge config file manually then here is a list of the options and and an example:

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
    <td><code>fullDeviceId</code></td>
    <td align="center"><code>str</code></td>
    <td align="center">Yes</td>
    <td align="center"><code>""</code></td>
    <td align="center"></td>
    <td>Device ID of the sensor (13/14 digits normally in the format <code>"1000ab23cdSW2"</code>).</td>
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
    <td><code>deviceType</code></td>
    <td align="center"><code>str</code></td>
    <td align="center">No</td>
    <td align="center"><code>"button"</code></td>
    <td align="center"></td>
    <td>The type of RF device this is. Can be <code>"button"</code> (default) for button(s), <code>"curtain"</code> for a curtain or <code>"sensor"</code> for a sensor/doorbell. In the plugin settings screen, this shows the options for that type. The plugin itself uses the remote type set in the eWeLink app.</td>
    </tr>
    <tr>
    <td><code>curtainType</code></td>
    <td align="center"><code>str</code></td>
    <td align="center">No</td>
    <td align="center"><code>"buttons"</code></td>
    <td align="center"></td>
    <td>Only has effect for a <code>Curtain</code> remote type. Can be <code>"buttons"</code> (default) for 3 buttons (open, close and stop), <code>"blind"</code> for a window blind/covering, <code>"door"</code> for a door or <code>"window"</code> for a window. Showing a curtain as a blind, door or window needs the next plugin release - earlier versions fail to set it up.</td>
    </tr>
    <tr>
    <td><code>operationTime</code></td>
    <td align="center"><code>int</code></td>
    <td align="center">No</td>
    <td align="center"><code>100</code></td>
    <td align="center"><code>20</code></td>
    <td>Only has effect if <code>curtainType</code> is <code>"blind"</code>, <code>"door"</code> or <code>"window"</code>. The time to open/close the device. This setting is in deciseconds - count the time in seconds and multiply by 10, for example <code>75</code> for 7.5 seconds.</td>
    </tr>
    <tr>
    <td><code>operationTimeDown</code></td>
    <td align="center"><code>int</code></td>
    <td align="center">No</td>
    <td align="center"></td>
    <td align="center"><code>20</code></td>
    <td>Only has effect if <code>curtainType</code> is <code>"blind"</code>, <code>"door"</code> or <code>"window"</code>. If your device has a different operation time for up and down, use this setting to specify the operation time DOWN (in deciseconds) and <code>operationTime</code> to specify the operation time UP. Otherwise leave it out.</td>
    </tr>
    <tr>
    <td><code>type</code></td>
    <td align="center"><code>str</code></td>
    <td align="center">No</td>
    <td align="center"><code>""</code></td>
    <td align="center"></td>
    <td>Must be <code>"water"</code>, <code>"smoke"</code>, <code>"co"</code>, <code>"co2"</code>, <code>"contact"</code>, <code>"occupancy"</code>, <code>"p_button"</code>, <code>"doorbell"</code> or <code>"motion"</code> (default).</td>
    </tr>
    <tr>
    <td><code>sensorTimeLength</code></td>
    <td align="center"><code>int</code></td>
    <td align="center">No</td>
    <td align="center"><code>60</code></td>
    <td align="center"><code>1</code></td>
    <td>The number of seconds which the sensor tile in the Home app will light up for if this sensor is activated.</td>
    </tr>
    <tr>
    <td><code>sensorTimeDifference</code></td>
    <td align="center"><code>int</code></td>
    <td align="center">No</td>
    <td align="center"><code>60</code></td>
    <td align="center"><code>5</code></td>
    <td>An offset in seconds to ignore notifications if the delay between this sensor activating and the plugin receiving the notification is greater than this number.</td>
    </tr>
    <tr>
    <td><code>sensorWebHook</code></td>
    <td align="center"><code>str</code></td>
    <td align="center">No</td>
    <td align="center"><code>""</code></td>
    <td align="center"></td>
    <td>Only has effect for the <code>Alarm</code> remote type. A URL for the plugin to call (with an HTTP GET request) when the sensor is activated, for example <code>"http://192.168.1.1/endpoint"</code>.</td>
    </tr>
    </table>
    
    ```json
    "bridgeSensors": [
       {
          "fullDeviceId": "10009553c8SW1",
          "label": "Kitchen Leak Sensor",
          "type": "water",
          "sensorTimeLength": 60,
          "sensorTimeDifference": 60
       },
       {
          "fullDeviceId": "10009553c8SW2",
          "label": "Kitchen CO2 Sensor",
          "type": "co2",
          "sensorTimeLength": 10,
          "sensorTimeDifference": 240
       }
    ]
    ```

3. **Restart Homebridge/HOOBS**

    You must restart Homebridge/HOOBS for the changes to take effect.

### Disclaimer
Please use these at your own risk. I do not guarantee functionality in case of emergency, nor do I take responsibility for any false alarms.