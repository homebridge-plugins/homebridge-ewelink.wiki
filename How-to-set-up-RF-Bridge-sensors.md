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

    Or if you feel confident editing the Homebridge config.json file directly, a configuration template can be seen below.

    <table>
    <thead>
    <th>Entry</th>
    <th>Type</th>
    <th>Default</th>
    <th>Explanation</th>
    </thead>
    <tr>
    <td><code>bridgeSensors</code></td>
    <td align="center"><code>array</code></td>
    <td align="center"><code>[]</code></td>
    <td>
    
    Values for `type` must be `motion`, `water`, `smoke`, `co`, `co2`, `contact`, or `occupancy`. Value for `sensorTimeLength` must be an integer and is the number of seconds that the sensor will be activated for in HomeKit.
    
    Example:
    ```json
    [
       {
          "fullDeviceId": "10009553c8SW1",
          "type": "water",
          "sensorTimeLength": 60
       },
       {
          "fullDeviceId": "10009553c8SW2",
          "type": "co2",
          "sensorTimeLength": 10
       }
    ]
    ```
    
    </td>
    </tr>
    </table>

3. **Restart Homebridge**

    You must restart Homebridge for the changes to take effect.

### Disclaimer
Please use these at your own risk. I do not guarantee functionality in case of emergency, nor do I take responsibility for any false alarms.