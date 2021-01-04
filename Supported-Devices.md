### 🟢 Switches
The plugin **should** work with eWeLink compatible switches (single and multi-channel).
* **Supported:**
  * Sonoff BASIC
  * Sonoff DUAL
  * Sonoff MINI
  * Sonoff 4CH

---

### 🟢 Light Bulbs
The plugin **should** work with eWeLink compatible bulbs and LED strips, giving you control of the brightness and colour of your device.
* **Supported:**
  * Sonoff B1 (RGB mode)
  * Sonoff L1 (RGB & CCT mode)
  * Sonoff L1 Lite (RGB & CCT mode)
  * Sonoff B02-F-A60 (CCT mode)
  * Sonoff B02-F-ST64 (CCT mode) (see config[`bulbB02FST64`](https://github.com/bwp91/homebridge-ewelink/wiki/Configuration#optional-settings))
  * Sonoff B02-B-A60 (CCT mode) (see config[`bulbB02BA60`](https://github.com/bwp91/homebridge-ewelink/wiki/Configuration#optional-settings))
  * Sonoff B05-B-A60 (RGB & CCT mode)

* **Coming Soon:**

---

### 🟢 Light Switches
The plugin **should** work with eWeLink compatible light and dimmer switches, and will be exposed as switches in Homebridge.
* **Supported:**
  * Sonoff T1-1C/T1-2C/T1-3C/TX-1C/TX-2C/TX-3C
  * Sonoff Slampher
  * Sonoff D1
  * KingArt KING-M4

---

### 🟢 Outlets
The plugin **should** work with eWeLink compatible outlets. Power usage data and history can be viewed through the Eve app (except for the USB Smart Adaptor).
* **Supported:**
  * Sonoff POW/POWR2
  * Sonoff S26
  * Sonoff S55
  * Sonoff USB Smart Adaptor

---

### 🟢 Sensors
The plugin **should** work with the sensors listed below. Sensors connected to an RF Bridge can also be exposed (see below).
* **Supported:**
  * Sonoff DW1 (via RF Bridge)
  * Sonoff DW2

---

### 🟢 RF Bridge
The plugin **should** work with the Sonoff RF Bridge, exposing buttons and sensors to Homebridge. Different types of sensors can be set up with instructions detailed in [[this article|How-to-set-up-RF-Bridge-sensors]].

---

### 🟢 Zigbee Bridge
The plugin **should** work with the Sonoff Zigbee Bridge with the subdevices listed below.
* **Supported:**
  * Zigbee Single Switch
  * Zigbee SNZB-01 Button
  * Zigbee SNZB-02 Temp/Humidity Sensor
  * Zigbee SNZB-03 Motion Sensor
  * Zigbee SNZB-04 Door/Window Sensor

---

### 🟢 Thermostats
The plugin **should** work with eWeLink Thermostat devices, exposing a temperature sensor, a humidity sensor (if the device supports it) and a switch in Homebridge for the connected device. Historical data can be viewed through the Eve app.
* **Supported:**
  * Sonoff TH10
  * Sonoff TH16

---

### 🟢 Fans
The plugin **should** work with eWeLink compatible Fan devices, giving you control of the fan light and four speed states for the fan (off, low, medium and high).
* **Supported:**
  * Sonoff iFan02
  * Sonoff iFan03

---

### 🟢 Garage Doors
Please refer to [[Accessory Simulations]] for information on how to set up a garage door accessory.

---

### 🟢 Blinds
* **Supported:**
  * KingArt KING-Q4

Please refer to [[Accessory Simulations]] for information on how to set up a different blind accessory.

---

### 🟢 Locks
Please refer to [[Accessory Simulations]] for information on how to set up a lock accessory.

---

### 🟢 Sprinklers
Please refer to [[Accessory Simulations]] for information on how to set up a sprinkler accessory.

---

### 🟢 Cameras
The Sonoff camera is not natively supported with this plugin but can be added to Homebridge using the homebridge-camera-ffmpeg plugin. Please see [[this article|How-to-set-up-Sonoff-Camera]] for more details.
* **Available:**
  * GK-200MP2-B

* **Not Supported:**
  * eWeLink Camera App