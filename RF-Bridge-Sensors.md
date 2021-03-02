The RF bridge will expose buttons as switches, and sensors as motion sensors by default. You can use the configuration to change the sensor types. The valid options are:
- `water` for a leak sensor
- `smoke` for a smoke detector
- `co` for a carbon monoxide detector
- `co2` for a carbon dioxide detector
- `contact` for a contact sensor (this can be further customised in the Home app as a door/window/garage sensor)
- `occupancy` for an occupancy sensor, or
- `motion` for a motion sensor (this is the default option).

1.  **Find `Sensor Device ID`**

    To enable different device types, you will need to find the `Sensor Device ID`. This can be found from the "Accessories" page in the Homebridge Config UI. The `Sensor Device ID` can only be found in Homebridge and will normally have thirteen characters. Please see example below:

    ![](https://user-images.githubusercontent.com/43026681/90312776-1e06a480-deff-11ea-895e-5c262747a47f.png)

2. **Update the plugin settings**

    Once you have obtained the `Sensor Device ID`, then you can use the plugin settings page to update the device.

    ![](https://user-images.githubusercontent.com/43026681/103903333-b04c5680-50f3-11eb-936b-b26cca121333.png)

    Or if you feel confident editing the Homebridge config.json file directly, the available can be seen below.

    <table>
    <thead>
    <th>Entry</th>
    <th>Type</th>
    <th>Required</th>
    <th>Default</th>
    <th>Explanation</th>
    </thead>
    <tr>
    <td><code>fullDeviceId</code></td>
    <td align="center"><code>string</code></td>
    <td align="center">Yes</td>
    <td align="center"><code>""</code></td>
    <td>Device ID of the sensor (13/14 digits normally in the format 1000ab23cdSW2).</td>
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
    <td>Must be `water`, `smoke`, `co`, `co2`, `contact`, `occupancy` or `motion`.</td>
    </tr>
    <tr>
    <td><code>sensorTimeLength</code></td>
    <td align="center"><code>integer</code></td>
    <td align="center">No</td>
    <td align="center"><code>60</code></td>
    <td>The number of seconds which the sensor tile in the Home app will light up for if this sensor is activated. Must be `1` or more.</td>
    </tr>
    <tr>
    <td><code>sensorTimeDifference</code></td>
    <td align="center"><code>integer</code></td>
    <td align="center">No</td>
    <td align="center"><code>120</code></td>
    <td>An offset in seconds to ignore any notifications if they is a delay between a sensor detecting something and the plugin receiving the notification. Must be `10` or more.</td>
    </tr>
    <tr>
    <td><code>overrideDisabledLogging</code></td>
    <td align="center"><code>bool</code></td>
    <td align="center">No</td>
    <td align="center"><code>false</code></td>
    <td>If <code>true</code>, updates for this device will be added to the log, even if the general 'Disable Device Logging' setting is true.</td>
    </tr>
    </table>
    
    Example:
    ```json
    [
       {
          "fullDeviceId": "10009553c8SW1",
          "label": "Kitchen Leak Sensor",
          "type": "water",
          "sensorTimeLength": 60,
          "sensorTimeDifference": 120,
          "overrideDisabledLogging": true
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

3. **Restart Homebridge**

    You must restart Homebridge for the changes to take effect.

### Disclaimer
Please use these at your own risk. I do not guarantee functionality in case of emergency, nor do I take responsibility for any false alarms.