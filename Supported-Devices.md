## Switches
The plugin **should** work with eWeLink compatible switches (single and multi-channel).

<table>
<thead>
<th>Device</th>
<th>Cloud Support</th>
<th>LAN Support</th>
<th>Notes</th>
</thead>
<tr>
<td>Sonoff BASIC</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff DUAL</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff MINI</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff 4CH</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
</table>

## Light Bulbs
The plugin **should** work with eWeLink compatible bulbs and LED strips, giving you control of the brightness and colour of your device.

<table>
<thead>
<th>Device</th>
<th>Cloud Support</th>
<th>LAN Support</th>
<th>Notes</th>
</thead>
<tr>
<td>Sonoff B1</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">RGB Mode</td>
</tr>
<tr>
<td>Sonoff L1/L1 Lite</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">RGB & CCT mode</td>
</tr>
<tr>
<td>Sonoff B02-F-A60</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">CCT mode</td>
</tr>
<tr>
<td>Sonoff B02-F-ST64</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">CCT mode - see config <a href="https://github.com/bwp91/homebridge-ewelink/wiki/Configuration#optional-settings">bulbB02FST64</a></td>
</tr>
<tr>
<td>Sonoff B02-B-A60</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">CCT mode - see config <a href="https://github.com/bwp91/homebridge-ewelink/wiki/Configuration#optional-settings">bulbB02BA60</a></td>
</tr>
<tr>
<td>Sonoff B05-B-A60</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">RGB & CCT mode</td>
</tr>
</table>

## Light Switches
The plugin **should** work with eWeLink compatible light and dimmer switches, and will be exposed as switches in Homebridge.

<table>
<thead>
<th>Device</th>
<th>Cloud Support</th>
<th>LAN Support</th>
<th>Notes</th>
</thead>
<tr>
<td>Sonoff T1-#C/TX-#C</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff IW100/IW101</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff Slampher</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff D1</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>KingArt KING-M4</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
</table>


## Outlets
The plugin **should** work with eWeLink compatible outlets. Power usage data and history can be viewed through the Eve app (except for the USB Smart Adaptor).

<table>
<thead>
<th>Device</th>
<th>Cloud Support</th>
<th>LAN Support</th>
<th>Notes</th>
</thead>
<tr>
<td>Sonoff POW</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff S26</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
<tr>
<td>S31/S31 Lite</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
<tr>
<td>S55</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff USB Adaptor</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
</table>

## Sensors
The plugin **should** work with the sensors listed below. Sensors connected to an RF Bridge can also be exposed (see below).

<table>
<thead>
<th>Device</th>
<th>Cloud Support</th>
<th>LAN Support</th>
<th>Notes</th>
</thead>
<tr>
<td>Sonoff DW1</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">Via RF Bridge</td>
</tr>
<tr>
<td>Sonoff DW2</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
</table>

## RF Bridge
The plugin **should** work with the Sonoff RF Bridge, exposing buttons and sensors to Homebridge. Different types of sensors can be set up with instructions detailed in [[this article|How-to-set-up-RF-Bridge-sensors]].

## Zigbee Bridge
The plugin **should** work with the Sonoff Zigbee Bridge with the subdevices listed below.
* **Supported:**
  * Zigbee Single Switch
  * Zigbee SNZB-01 Button
  * Zigbee SNZB-02 Temp/Humidity Sensor
  * Zigbee SNZB-03 Motion Sensor
  * Zigbee SNZB-04 Door/Window Sensor

## Thermostats
The plugin **should** work with eWeLink Thermostat devices, exposing a temperature sensor, a humidity sensor (if the device supports it) and a switch in Homebridge for the connected device. Historical data can be viewed through the Eve app.
* **Supported:**
  * Sonoff TH10
  * Sonoff TH16

## Fans
The plugin **should** work with eWeLink compatible Fan devices, giving you control of the fan light and four speed states for the fan (off, low, medium and high).
* **Supported:**
  * Sonoff iFan02
  * Sonoff iFan03

## Garage Doors
Please refer to [[Accessory Simulations]] for information on how to set up a garage door accessory.

## Blinds
* **Supported:**
  * KingArt KING-Q4

Please refer to [[Accessory Simulations]] for information on how to set up a different blind accessory.

## Locks
Please refer to [[Accessory Simulations]] for information on how to set up a lock accessory.

## Taps/Faucets
Please refer to [[Accessory Simulations]] for information on how to set up a sprinkler accessory.

## Sprinkler Valves
Please refer to [[Accessory Simulations]] for information on how to set up a sprinkler accessory.

## Cameras
The Sonoff camera is not natively supported with this plugin but can be added to Homebridge using the homebridge-camera-ffmpeg plugin. Please see [[this article|How-to-set-up-Sonoff-Camera]] for more details.
* **Available:**
  * GK-200MP2-B

* **Not Supported:**
  * eWeLink Camera App