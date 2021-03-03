This plugin can expose Eachen GD-DC5 devices to HomeKit for garage door functionality. It is important to have the Eachen's magnetic sensor mounted, as HomeKit's Door OPEN/CLOSED status is based off the true state of this sensor.

### A basic single door configuration example:

```
[
   {
      "deviceId": "10009553c8",
      "type": "garage_eachen",
      "operationTime": 100,
   }
]
```
**Detecting Obstructions and Safety**

It is also possible to use an additional single-channel device (i.e. Sonoff BASIC, MINI, etc.) to set the HomeKit `Obstruction Detected` property of the garage. If this switch is ON then `Obstruction Detected` will be set to `Yes`. This can be configured by assigning the device under the `obstructId` option. This feature has been tested by connecting an E3JK-R4M1 photoelectric detector with (NO/NC) switch circuitry, connecting the (NO) circuit to a Sonoff MINI to turn it ON if the beam is broken.

**NOTICE**: HomeKit itself does not block activation of a door even if `Obstruction Detected` is set to `Yes`. Therefore, to prevent door activation when an object is in the door's path, it is strongly advised that the (NC) circuit of the photoelectric detector be used as an interrupt for the Eachen's activation circuit when the photoelectric beam is broken.
![Wiring Diagram](https://doc-10-ak-docs.googleusercontent.com/docs/securesc/103jquoaem6q6gc5tnjv72fns1s045js/elp87dqq4o2n5khf1hrcdhe9pan5rpfk/1614767625000/16510497832315938730/16510497832315938730/1PqOl2F1i4Y_sIazfU6KgJlwCYGCSt5RT?e=download&authuser=0&nonce=d4vlgtb537qrg&user=16510497832315938730&hash=pe699jt63pcrvhjb9bcss2pk4hu0607e)

### A single door configuration example with an additional switch used for `Obstruction Detected`:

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
### A multiple door configuration example, each with its own additional switch used for `Obstruction Detected`:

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