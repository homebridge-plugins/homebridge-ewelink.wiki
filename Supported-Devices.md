### 🟢 Switches
The plugin **should** work with eWeLink compatible switches (single and multi-channel).
- **Supported:** Sonoff BASIC, Sonoff MINI, Sonoff 4CH
### 🟢 Light Bulbs
The plugin **should** work with eWeLink compatible bulbs and LED strips, giving you control of the brightness and colour of your device.
- **Supported:** Sonoff B1, Sonoff L1
### 🟢 Light Switches
The plugin **should** work with eWeLink compatible light and dimmer switches, and will be exposed as lights in Homebridge.
- **Supported:** Sonoff T1-1C/T1-2C/T1-3C/TX-1C/TX-2C/TX-3C, Sonoff Slampher, Sonoff D1, KingArt KING-M4
### 🟢 Outlets
The plugin **should** work with eWeLink compatible outlets. Power usage data and history can be viewed through the Eve app (Apple Home app does not support this).
- **Supported:** Sonoff POW, Sonoff S26
### 🟢 Sensors
The plugin **should** work with the sensors listed below. Sensors connected to an RF Bridge can also be exposed (see below).
- **Supported:** Sonoff DW1 (via RF Bridge), Sonoff DW2
### 🟢 RF Bridge
The plugin **should** work with the Sonoff RF Bridge, exposing buttons and sensors to Homebridge. Different types of sensors can be set up with instructions detailed in [[this article|How-to-set-up-RF-Bridge-sensors]].
### 🟢 Zigbee Bridge
The plugin **should** work with the Sonoff Zigbee Bridge with the subdevices listed below.
- **Supported:** Zb Door/Window Sensor, Zb Switch, Zb Temp Sensor, Zb Motion Sensor
### 🟢 Thermostats
The plugin **should** work with eWeLink Thermostat devices, exposing a temperature sensor, a humidity sensor (if the device supports it) and a switch in Homebridge for the connected device. Historical data can be viewed through the Eve app.
- **Supported:** Sonoff TH10/TH16
### 🟢 Fans
The plugin **should** work with eWeLink compatible Fan devices, giving you control of the fan light and four speed states for the fan (off, low, medium and high).
- **Supported:** Sonoff iFan02/iFan03
### 🟢 Sprinklers
> Extra configuration is needed to set up the following sprinkler/irrigation systems. Please refer to [[the configuration|Configuration]].
- **Supported:** [YUGE Device](https://www.aliexpress.com/item/4000529595817.html)
### 🟢 Garage Doors
> Extra configuration is needed to set up the following garage door setups. Please refer to [[the configuration|Configuration]].
- **Supported:** GD-DC5 garage door device
- **Supported:** Garage doors with a generic eWeLink compatible one-channel device and optional Sonoff DW2 sensor
- **Supported:** Garage doors with a generic eWeLink compatible multi-channel device (channel 0 for up motor and channel 1 for down motor) and optional Sonoff DW2 sensor
### 🟢 Blinds
- **Supported:** KingArt KING-Q4 
> Extra configuration is needed to set up the following blind setups. Please refer to [[the configuration|Configuration]].
- **Supported:** Blinds with a generic eWeLink compatible multi-channel device (channel 0 for up motor and channel 1 for down motor)
### 🟢 Locks
> Extra configuration is needed to set up the following lock setups. Please refer to [[the configuration|Configuration]].
- **Supported:** Single lock with a eWeLink compatible generic one-channel device to mimic a "door-unlock" button
### 🟢 Cameras
The Sonoff camera is not natively supported with this plugin but can be added to Homebridge using the homebridge-camera-ffmpeg plugin. Please see [[this article|How-to-set-up-Sonoff-Camera]] for more details.
- **Available:** GK-200MP2-B