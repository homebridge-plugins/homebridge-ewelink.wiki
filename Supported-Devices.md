### 🟢 Switches
The plugin **should** work with Sonoff switches (single and multi-channel).
- **Supported:** BASIC, MINI, 4CH
### 🟢 Light Bulbs
The plugin **should** work with Sonoff bulbs and LED strips, giving you control of the brightness and colour of your device.
- **Supported:** B1, L1
### 🟢 Light Switches
The plugin **should** work with Sonoff light and dimmer switches, and will be exposed as lights in Homebridge.
- **Supported:** T1-1C, T1-2C, T1-3C, TX-1C, TX-2C, TX-3C, KING-M4, SLAMPHER, D1
### 🟢 Outlets
The plugin **should** work with Sonoff outlets. Power usage data and history can be viewed through the Eve app (Apple Home app does not support this).
- **Supported:** POW
### 🟢 Sensors
The plugin **should** work with the sensors listed below. Sensors connected to an RF Bridge can also be exposed (see below).
- **Supported:** DW1 (via RF Bridge), DW2
### 🟢 RF Bridge
The plugin **should** work with the Sonoff RF Bridge, exposing buttons and sensors to Homebridge. Different types of sensors can be set up with instructions detailed in [[this article|How-to-set-up-RF-Bridge-sensors]]. The RF Bridge itself will show as an accessory in the Home app with the message "Not Supported". This is normal behaviour and won't affect the usage of its subdevices.
### 🟢 Zigbee Bridge
The plugin **should** work with the Sonoff Zigbee Bridge with the subdevices listed below. The Zigbee Bridge itself will show as an accessory in the Home app with the message "Not Supported". This is normal behaviour and won't affect the usage of its subdevices.
- **Supported:** ZB Door/Window Sensor, ZB Switch, ZB Temp Sensor, ZB Motion Sensor
### 🟢 Thermostats
The plugin **should** work with Sonoff Thermostat devices, exposing a temperature sensor, a humidity sensor (if the device supports it) and a switch in Homebridge for the connected device. Historical data can be viewed through the Eve app.
- **Supported:** TH10, TH16
### 🟢 Fans
The plugin **should** work with Sonoff Fan devices, giving you control of the fan light and four speed states for the fan (off, low, medium and high).
- **Supported:** iFan02, iFan03
### 🟢 Sprinklers
> Extra configuration is needed to set up the following sprinkler/irrigation systems. Please refer to [[the configuration|Configuration]].
- **Supported:** [YUGE Device](https://www.aliexpress.com/item/4000529595817.html)
### 🟢 Garage Doors
> Extra configuration is needed to set up the following garage door setups. Please refer to [[the configuration|Configuration]].
- **Supported:** Garage doors with a Sonoff one-channel device and optional Sonoff DW2 sensor
- **Supported:** Garage doors with a Sonoff multi-channel device (channel 0 for up motor and channel 1 for down motor) and optional Sonoff DW2 sensor
- **Coming Soon:** GD-DC5 garage door device
### 🟢 Blinds
- **Supported:** KING-Q4 
> Extra configuration is needed to set up the following blind setups. Please refer to [[the configuration|Configuration]].
- **Supported:** Blinds with a Sonoff multi-channel device (channel 0 for up motor and channel 1 for down motor)
### 🟢 Locks
> Extra configuration is needed to set up the following lock setups. Please refer to [[the configuration|Configuration]].
- **Supported:** Single lock with a Sonoff one-channel device to mimic a "door-unlock" button
### 🟢 Cameras
The Sonoff camera is not natively supported with this plugin but can be added to Homebridge using the homebridge-camera-ffmpeg plugin. Please see [[this article|How-to-set-up-Sonoff-Camera]] for more details.
- **Available:** GK-200MP2-B