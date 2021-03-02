An accessory simulation can be used to create a custom accessory in Homebridge/HomeKit from a generic single/multi-channel device.

For example, a Sonoff Dual would, by default, appear in Homebridge as two switches. If this device were wired to a garage door then you could use an accessory simulation to make the device appear as a garage door accessory in Homebridge rather than two switches.

⚠️ After setting up any Accessory Simulation in the configuration, you will need to remove the existing accessory from the cache so that it removes any existing switch services (otherwise the accessory will appear duplicated in HomeKit)

Please do take note as these accessory simulations require specific setup and configuration.

* For any of these setups, you can use the `label` option within the json config block which has no effect except to be a helpful label for identifying which device this is when editing the configuration.

* For any of these setups, you can use the `overrideDisabledLogging` option within the json config block to enable logging for your accessory if you have the general `disableDeviceLogging` set to `true`.

* For any of these setups which use a LAN mode compatible device (for example Sonoff BASIC, MINI) you can use the `ipAddress` option within the json config block to manually set the IP for this device if the plugin cannot obtain the IP automatically.

## Available Simulations

* [1 Thermostat (w/ TH10/16)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-thermostat-w-th1016)
* [Garage Door(s) - (w/ Eachen GD-DC5)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#garage-doors---w-eachen-gd-dc5)
* [1 Garage Door (w/ single-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-garage-door-w-single-channel-device)
* [1 Garage Door (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-garage-door-w-multi-channel-device)
* [2 Garage Doors (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#2-garage-doors-w-multi-channel-device)
* [4 Garage Doors (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#4-garage-doors-w-multi-channel-device)
* [1 Window Blind (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-window-blind-w-multi-channel-device)
* [1 Door (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-door-w-multi-channel-device)
* [1 Window (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-window-w-multi-channel-device)
* [1 Lock (w/ single-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-lock-w-single-channel-device)
* [1 Lock (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-lock-w-multi-channel-device)
* [1 Tap/Faucet (w/ single-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-tapfaucet-w-single-channel-device)
* [1 Tap/Faucet (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-tapfaucet-w-multi-channel-device)
* [2 Taps/Faucets (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#2-tapsfaucets-w-multi-channel-device)
* [1 Irrigation Valve (w/ single-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-irrigation-valve-w-single-channel-device)
* [1 Irrigation Valve (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-irrigation-valve-w-multi-channel-device)
* [2 Irrigation Valves (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#2-irrigation-valves-w-multi-channel-device)
* [4 Irrigation Valves (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#4-irrigation-valves-w-multi-channel-device)
* [1 Switch + 1 Irrigation Valve (w/ multi-channel device)](https://github.com/bwp91/homebridge-ewelink/wiki/Accessory-Simulations#1-switch--1-irrigation-valve-w-multi-channel-device)

---

## 1 Thermostat (w/ TH10/16)

A fully working implementation of using a TH10/16 device as a thermostat is now available.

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

## Garage Door(s) - (w/ Eachen GD-DC5)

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

## 1 Garage Door (w/ single-channel device)

> It is important to have the device "inched" via the eWeLink app (I would recommend 0.5 seconds).

Your garage door must be able to respond to this "pulse" by starting to move up/down and then stopping with another "pulse". The plugin will send an initial request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) and the garage door will start moving. The plugin will then send another request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) after the `operationTime` configuration setting to stop the garage door moving after the appropriate time.

The `operationTime` is defined in deciseconds so time how long it takes to open/close the garage and multiply this by ten.

Since it is impossible for the switch to report the correct position of the garage door to Homebridge, the plugin relies on a cached state which changes each time the garage door is opened/closed. There may be times when this becomes out of sync. If this happens, please make sure the garage door is fully closed, then remove the accessory from the Homebridge cache using [[this guide|How-to-remove-an-accessory-from-the-cache]]. The accessory will be added again with a CLOSED status which will match the garage door.

It is possible to use a Sonoff DW2 sensor to determine the correct position of the garage door, using the `sensorId` option.

It is also possible to use an existing Sonoff single-channel device (BASIC, MINI, etc) as a DIY method to set the `Obstruction Detected` property of the garage. If the switch is ON then `Obstruction Detected` will be set to `Yes`. This can be configured using the `obstructId` option.

A simple configuration example without a sensor or switch for `Obstruction Detected`:

```
[
   {
      "deviceId": "10009553c8",
      "type": "garage",
      "setup": "oneSwitch",
      "operationTime": 100
   }
]
```

A more complex example with both a sensor and a switch for `Obstruction Detected`:

```
[
   {
      "deviceId": "10009553c8",
      "type": "garage",
      "setup": "oneSwitch",
      "operationTime": 75,
      "sensorId": "10009553c9",
      "obstructId": "10009553c0"
   }
]
```

## 1 Garage Door (w/ multi-channel device)

> It is important to have:
> * channel 0 connected to the "up" motor and channel 1 connected to the "down" motor, and
> * both channels "inched" via the eWeLink app (I would recommend 0.5 seconds).

Your garage door must be able to respond to this "pulse" by starting to move up/down and then stopping with another "pulse". The plugin will send an initial request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) and the garage door will start moving. The plugin will then send another request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) after the `operationTime` configuration setting to stop the garage door moving after the appropriate time.

The `operationTime` is defined in deciseconds so time how long it takes to open/close the garage and multiply this by ten.

It is possible to use a Sonoff DW2 sensor to determine the correct position of the garage door, using the `sensorId` option.

It is also possible to use an existing Sonoff single-channel device (BASIC, MINI, etc) as a DIY method to set the `Obstruction Detected` property of the garage. If the switch is ON then `Obstruction Detected` will be set to `Yes`. This can be configured using the `obstructId` option.

An simple configuration example without a sensor or switch for `Obstruction Detected`:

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

A more complex example with both a sensor and a switch for `Obstruction Detected`:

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

## 2 Garage Doors (w/ multi-channel device)

> It is important to have:
> * channel 0 connected to the "up" motor and channel 1 connected to the "down" motor for the first garage
> * channel 2 connected to the "up" motor and channel 3 connected to the "down" motor for the second garage, and
> * all channels "inched" via the eWeLink app (I would recommend 0.5 seconds).

Your garage doors must be able to respond to this "pulse" by starting to move up/down and then stopping with another "pulse". The plugin will send an initial request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) and the garage door will start moving. The plugin will then send another request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) after the `operationTime` configuration setting to stop the garage door moving after the appropriate time.

The `operationTime` is defined in deciseconds so time how long it takes to open/close the garage and multiply this by ten.

An simple configuration example:

```
[
   {
      "deviceId": "10009553c8",
      "type": "garage_two",
      "operationTime": 95
   }
]
```

## 4 Garage Doors (w/ multi-channel device)

> It is important to have all four device channels "inched" via the eWeLink app (I would recommend 0.5 seconds).

Your garage doors must be able to respond to this "pulse" by starting to move up/down and then stopping with another "pulse". The plugin will send an initial request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) and the garage door will start moving. The plugin will then send another request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) after the `operationTime` configuration setting to stop the garage door moving after the appropriate time.

The `operationTime` is defined in deciseconds so time how long it takes to open/close the garages and multiply this by ten.

Since it is impossible for the switch to report the correct position of the garage doors to Homebridge, the plugin relies on a cached state which changes each time the garage doors are opened/closed. There may be times when this becomes out of sync. If this happens, please make sure **all** the garage doors are fully closed, then remove the accessory from the Homebridge cache using [[this guide|How-to-remove-an-accessory-from-the-cache]]. The accessory will be added again with a CLOSED status which will match the garage doors.

An simple configuration example:

```
[
   {
      "deviceId": "10009553c8",
      "type": "garage_four",
      "operationTime": 105
   }
]
```

## 1 Window Blind (w/ multi-channel device)

> It is important to have:
> * channel 0 connected to the "up" motor and channel 1 connected to the "down" motor

When fully opening/closing the blind, the plugin will turn the appropriate channel ON for the duration of the specified `operationTime` and then turn the channel OFF. When opening/closing the blinds to a custom position (e.g. 50% open) then the plugin will calculate the time that the channels need to be ON based on the `operationTime`.

The `operationTime` is defined in deciseconds so time how long it takes to open/close the window blind and multiply this by ten.

Since it is impossible for the device to report the correct position of the window blind to Homebridge, the plugin relies on a cached state which changes each time the blind is opened/closed. There may be times when this becomes out of sync. If this happens, please make sure the blind is fully closed, then remove the accessory from the Homebridge cache using [[this guide|How-to-remove-an-accessory-from-the-cache]]. The accessory will be added again with a CLOSED status which will match the blind.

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

## 1 Door (w/ multi-channel device)

> It is important to have:
> * channel 0 connected to the "open" motor and channel 1 connected to the "close" motor

When fully opening/closing the door, the plugin will turn the appropriate channel ON for the duration of the specified `operationTime` and then turn the channel OFF. When opening/closing the door to a custom position (e.g. 50% open) then the plugin will calculate the time that the channels need to be ON based on the `operationTime`.

The `operationTime` is defined in deciseconds so time how long it takes to open/close the door and multiply this by ten.

Since it is impossible for the device to report the correct position of the door to Homebridge, the plugin relies on a cached state which changes each time the door is opened/closed. There may be times when this becomes out of sync. If this happens, please make sure the door is fully closed, then remove the accessory from the Homebridge cache using [[this guide|How-to-remove-an-accessory-from-the-cache]]. The accessory will be added again with a CLOSED status which will match the door.

A configuration example:

```
[
   {
      "deviceId": "10009553c8",
      "type": "door",
      "operationTime": 50
   }
]
```

## 1 Window (w/ multi-channel device)

> It is important to have:
> * channel 0 connected to the "open" motor and channel 1 connected to the "close" motor

When fully opening/closing the window, the plugin will turn the appropriate channel ON for the duration of the specified `operationTime` and then turn the channel OFF. When opening/closing the window to a custom position (e.g. 50% open) then the plugin will calculate the time that the channels need to be ON based on the `operationTime`.

The `operationTime` is defined in deciseconds so time how long it takes to open/close the window and multiply this by ten.

Since it is impossible for the device to report the correct position of the window to Homebridge, the plugin relies on a cached state which changes each time the window is opened/closed. There may be times when this becomes out of sync. If this happens, please make sure the window is fully closed, then remove the accessory from the Homebridge cache using [[this guide|How-to-remove-an-accessory-from-the-cache]]. The accessory will be added again with a CLOSED status which will match the window.

A configuration example:

```
[
   {
      "deviceId": "10009553c8",
      "type": "window",
      "operationTime": 100
   }
]
```

## 1 Lock (w/ single-channel device)

Single lock to mimic a "door-unlock" button

*Available, documentation coming soon*

## 1 Lock (w/ multi-channel device)

Single lock to mimic a "door-unlock" button

*Available, documentation coming soon*

## 1 Tap/Faucet (w/ single-channel device)

*Available, documentation coming soon*

## 1 Tap/Faucet (w/ multi-channel device)

Single lock to mimic a "door-unlock" button

*Available, documentation coming soon*

## 2 Taps/Faucets (w/ multi-channel device)

*Available, documentation coming soon*

## 1 Irrigation Valve (w/ single-channel device)

*Available, documentation coming soon*

## 1 Irrigation Valve (w/ multi-channel device)

*Available, documentation coming soon*

## 2 Irrigation Valves (w/ multi-channel device)

*Available, documentation coming soon*

**Supported:** Using this [YUGE Device](https://www.aliexpress.com/item/4000529595817.html)

## 4 Irrigation Valves (w/ multi-channel device)

*Available, documentation coming soon*

## 1 Switch + 1 Irrigation Valve (w/ multi-channel device)

*Available, documentation coming soon*