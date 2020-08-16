### 🟢 Switches
The plugin **should** work with Sonoff switches (single and multi-channel).
- **Supported:** BASIC, MINI, 4CH
### 🟢 Light Bulbs
The plugin **should** work with Sonoff bulbs and LED strips, giving you control of the brightness and colour (🇬🇧!) of your device.
- **Supported:** B1, L1
### 🟢 Light Switches
The plugin **should** work with Sonoff light and dimmer switches, and will be exposed as lights in Homebridge.
- **Supported:** T1-1C, T1-2C, T1-3C, TX-1C, TX-2C, TX-3C, KING-M4, SLAMPHER, D1
### 🟢 Outlets
The plugin **should** work with Sonoff outlets. Unfortunately there is no native method in HomeKit to show power readings.
- **Supported:** POW
### 🟢 Sensors
The plugin **should** work with the sensors listed below. Sensors connected to an RF Bridge can also be exposed (see below).
- **Supported:** DW1 (via RF Bridge), DW2
### 🟢 RF Bridge
The plugin **should** work with the Sonoff RF Bridge, by default exposing each connected device as a motion sensor. Different types of sensors and buttons can be set up with the [[Configuration]].
### 🟠 ZigBee Bridge
The plugin **should** work with the Sonoff ZigBee Bridge with the following sub-devices:
- **Supported:** ZB Door/Window Sensor
- **Coming Soon:** ZB Switch, ZB Temp Sensor, ZB Motion Sensor, ZB Basic, ZB Lite
### 🟢 Thermostats
The plugin **should** work with Sonoff Thermostat devices, exposing a temperature sensor, a humidity sensor (if the device supports it) and a switch in Homebridge for the connected device.
- **Supported:** TH10, TH16
### 🟢 Fans
The plugin **should** work with Sonoff Fan devices, giving you control of the fan light and four speed states for the fan (off, low, medium and high).
- **Supported:** iFan02, iFan03
### 🟢 Sprinklers
The plugin **should** work with the following devices (albeit not Sonoff), exposing valve accessories in Homebridge.
- **Supported:** [YUGE Device](https://www.aliexpress.com/item/4000529595817.html)
### 🟠 Garage Doors
- **Needs Testing:** Garage Doors (with a Sonoff one-channel device and optional Sonoff DW2 sensor)
- **Coming Soon:** Garage Doors (with a Sonoff two-channel device)
### 🟠 Blinds
- **Needs Testing:** Blinds (with a Sonoff two-channel device)
### 🔴 Cameras
I currently have no plans to support the Sonoff camera (GK-200MP2-B) or the [eWeLink Camera](https://help.ewelink.cc/hc/en-us/articles/360025017471-Use-your-phone-as-IP-camera). I hope to add some documentation on how these can be used with the [homebridge-camera-ffmpeg](https://www.npmjs.com/package/homebridge-camera-ffmpeg) plugin.