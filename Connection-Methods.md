### 🟢 HTTPS API
The plugin connects to the eWeLink HTTPS API on Homebridge startup to authenticate user credentials, obtain a web socket host and request a list of devices and their current state. This is the only time the HTTPS API is used.
### 🟢 LAN Mode
LAN mode is available for devices that support this mode and is generally faster than the web socket (see below). Currently the plugin will:
- Discover eWeLink devices on your local network,
- Send device updates for supported devices, and
- Receive real-time updates when devices are controlled outside of Homebridge (e.g. physically or through the eWeLink app).
#### Limitations
- This plugin will discover devices along with their IP addresses on Homebridge startup. Any device that changes IP whilst Homebridge is running will fail to update. You'll either need to restart Homebridge again, or better, give your devices their own static IPs.
- Devices are unable to "alert" Homebridge via LAN mode if they go offline - because they are offline! The only way that Homebridge gets notified of offline devices is through the web socket (see above).
> For more information about LAN mode, please visit the [eWeLink announcement](https://help.ewelink.cc/hc/en-us/articles/360027586291--eWeLink3-5-10-LAN-feature-updated-).
### 🟢 Web Socket
A web socket connection is used for (1) devices that don't support LAN mode and (2) as a "fallback" if there is an issue with LAN mode. In these cases the web socket is used to:
- Send device updates from Homebridge to eWeLink, and
- Receive real-time updates from eWeLink when devices are controlled outside of Homebridge (e.g. physically or through the eWeLink app)
### Device Status
The LAN mode monitoring and the web socket are persistent connections that "listen" for device updates whilst Homebridge is running. This means there is no need to "poll" for device updates. If a device goes offline then Homebridge will be notified once eWeLink updates the device status. There can be a small delay. If a devices comes back online then Homebridge will be notified once eWeLink updates the device status. Again, there can be a small delay. Homebridge will refresh a device's current status upon being notified it is online.
