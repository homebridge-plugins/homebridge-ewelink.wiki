An accessory simulation can be used to create a custom accessory in Homebridge/HomeKit from a generic single/multi-channel device.
> For example, a Sonoff Dual would, by default, appear in Homebridge as two switches. If this device were wired to a garage door then you could use an accessory simulation to make the device appear as a garage door accessory in Homebridge rather than two switches.

Please do take note as these accessory simulations require specific setup and configuration.

⚠️ This page is incomplete and will contain more information very soon!

---

### 🟢 1 Garage Door - Using a generic one-channel device
> It is important to have the device "inched" via the eWeLink app (I would recommend 0.5 seconds).

Your garage door must be able to respond to this "pulse" by starting to move up/down and then stopping with another "pulse". The plugin will send an initial request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) and the garage door will start moving. The plugin will then send another request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) after the `operationTime` configuration setting to stop the garage door moving after the appropriate time.

Since it is impossible for the switch to report the correct position of the garage door to Homebridge, the plugin relies on a cached state which changes each time the garage door is opened/closed. There may be times when this becomes out of sync. If this happens, please make sure the garage door is fully closed, then remove the accessory from the Homebridge cache using [[this guide|How-to-remove-an-accessory-from-the-cache]]. The accessory will be added again with a CLOSED status which will match the garage door.

It is possible to use a Sonoff DW2 sensor to determine the correct position of the garage door.

---

### 🟢 2 Garage Doors - Using a generic multi-channel device
> It is important to have:
> * channel 0 connected to the "up" motor and channel 1 connected to the "down" motor, and
> * both channels "inched" via the eWeLink app (I would recommend 0.5 seconds).

Your garage door must be able to respond to this "pulse" by starting to move up/down and then stopping with another "pulse". The plugin will send an initial request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) and the garage door will start moving. The plugin will then send another request to turn the switch ON (and then be turned off by the eWeLink "inching" setting) after the `operationTime` configuration setting to stop the garage door moving after the appropriate time.

It is possible to use a Sonoff DW2 sensor to determine the correct position of the garage door.

---

### 🟢 4 Garage Doors - Using a generic multi-channel device
*Available, documentation coming soon*

---

### 🟢 1 Garage Door - Using Eachen GD-DC5
This device can be exposed to HomeKit as a garage door opener. It is important to have the sensor mounted as the HomeKit OPEN/CLOSED status is based off this.

---

### 🟢 1 Window Blind - Using a generic multi-channel device
(channel 0 for up motor and channel 1 for down motor)

*Available, documentation coming soon*

---

### 🟢 1 Lock - Using a generic one-channel device
Single lock to mimic a "door-unlock" button

*Available, documentation coming soon*

---

### 🟢 1 Tap/Faucet - Using a generic one-channel device
*Available, documentation coming soon*

---

### 🟢 1 Irrigation Valve - Using a generic one-channel device
*Available, documentation coming soon*

---

### 🟢 2 Irrigation Valves - Using a generic multi-channel device
*Available, documentation coming soon*

**Supported:** Using this [YUGE Device](https://www.aliexpress.com/item/4000529595817.html)

---

### 🟢 4 Irrigation Valves - Using a generic multi-channel device
*Available, documentation coming soon*

**Supported:** Using this [YUGE Device](https://www.aliexpress.com/item/4000529595817.html)

---

### 🟢 1 Switch + 1 Irrigation Valve - Using a generic multi-channel device
*Available, documentation coming soon*