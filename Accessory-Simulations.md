An accessory simulation can be used to create a custom accessory in Homebridge/HomeKit from a generic single/multi-channel device.
> For example, a Sonoff Dual would, by default, appear in Homebridge as two switches. If this device were wired to a garage door then you could use an accessory simulation to make the device appear as a garage door accessory in Homebridge rather than two switches.

Please do take note as these accessory simulations require specific setup and configuration.

⚠️ This page is incomplete and will contain more information very soon!

### 🟢 Garage Doors
#### Eachen GD-DC5
This device can be exposed to HomeKit as a garage door opener. It is important to have the sensor mounted as the HomeKit OPEN/CLOSED status is based off this. The following configuration is needed:

![Configuration Example](https://user-images.githubusercontent.com/43026681/94925929-e86e4880-04b7-11eb-97dc-a163dae738d6.png)

#### Garage doors with a generic eWeLink compatible one-channel device and optional Sonoff DW2 sensor
#### Garage doors with a generic eWeLink compatible multi-channel device (channel 0 for up motor and channel 1 for down motor) and optional Sonoff DW2 sensor
### 🟢 Blinds
#### Blinds with a generic eWeLink compatible multi-channel device (channel 0 for up motor and channel 1 for down motor)
### 🟢 Locks
#### Single lock with a eWeLink compatible generic one-channel device to mimic a "door-unlock" button
### 🟢 Sprinklers
#### [YUGE Device](https://www.aliexpress.com/item/4000529595817.html)
