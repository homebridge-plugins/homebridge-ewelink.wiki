* This is a non-exhaustive list of devices this plugin does/doesn't yet/cannot support - the general rule is, if it works with the eWeLink app then it will work (or can be implemented) with this plugin
* If you have a device to add to this list then let me know - always appreciated
* This assumes the latest device firmware and latest plugin version installed
* Older model revisions may not (fully) support LAN mode - [more info](https://itead.cc/sonoff/what-is-lan-mode/)
* The plugin does not support devices in DIY mode
* ⁉️ means it is not known yet - if you have the device, let me know

### Supported Devices

<table>
<thead>
<th>Device</th>
<th>Cloud Support</th>
<th>Local Support</th>
<th>Notes</th>
</thead>
<tr>
<td colspan="4">

## Switches

</td>
</tr>
<tr>
<td>Sonoff BASIC/R2/R3</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff BASIC-1GS</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff POW/R2/R3/R316/R316D/R320D</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff MINI/R2/R3</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff MINI-1GSP</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff RF/R2/R3</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SV</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>

<tr>
<td>Sonoff RE5V1C</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff DUAL/R2/R3/R3-Lite</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff MINI-2GS</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff 4CH/PRO/R2/R3</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Matter Metering Switch 2/4-Channel (UIID 289/290)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>4-Channel Switch with eWeLink-Remote (UIID 163)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>CK-BL602-PCSW-01 Switch</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>CK-BL602-SWP1-02 4-Channel Switch</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SPM-4Relay</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>eWeLink Virtual Switch/Button</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff iHost sub-devices (1 or 4-channel switch)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">

## Light Bulbs/Strips

</td>
</tr>
<tr>
<td>Sonoff B1/R2</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff L1/L2/Lite/L3</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff B02-B-A60</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff B02-F-A60</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff B02-F-ST64</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff B05-B-A60</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff B05-BL-A19</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Konesky Mosquito Killer</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>CCT Bulb (UIID 52, for example Cygnett)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Dimmable LED Controller (UIID 20006)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td colspan="4">

## Light Switches

</td>
</tr>
<tr>
<td>Sonoff T1/T2/T3/TX-1C</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff T1/T2/T3/TX-2C/3C/4C</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SwitchMan M5 1-Gang</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SwitchMan M5 2/3-Gang</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SwitchMan R5 (as buttons)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff TX Ultimate T5-1C</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff TX Ultimate T5-2C/3C/4C</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff IW101</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SLAMPHER/R2</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff D1</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff MINI-DIM</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>KingArt KING-M4</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td colspan="4">

## Outlets

</td>
</tr>
<tr>
<td>Sonoff S20</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff S26/R2</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff S31/Lite</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff S40</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff S61STPF</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Two-Way Metering Socket (UIID 294)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff S55</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff IW100</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff Micro/CFH</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td colspan="4">

## Sensors

</td>
</tr>
<tr>
<td>Sonoff RF Bridge</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>rfDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/RF-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff DW1</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>bridgeSensors[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/RF-Bridge-Sensors">➚</a></td>
</tr>
<tr>
<td>Sonoff DW2-RF</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>bridgeSensors[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/RF-Bridge-Sensors">➚</a></td>
</tr>
<tr>
<td>Sonoff PIR3-RF</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>bridgeSensors[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/RF-Bridge-Sensors">➚</a></td>
</tr>
<tr>
<td>SA-026 Doorbell</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>bridgeSensors[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/RF-Bridge-Sensors">➚</a></td>
</tr>
<tr>
<td>Sonoff DW2-WiFi/L</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>sensorDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Sensor-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff TH10/TH16/R2</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>thDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Thermostat-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff TH Origin/Elite (THR316/THR320)</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>thDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Thermostat-Devices">➚</a></td>
</tr>
<tr>
<td>Air Quality Sensor (SAWF-07P/SAWF-08P)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Wireless Temp/Humidity Sensor (UIID 242)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>sensorDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Sensor-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SC</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>thDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Thermostat-Devices">➚</a></td>
</tr>

<tr>
<td>Sonoff S-Mate</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>

<tr>
<td colspan="4">

## Fans

</td>
</tr>
<tr>
<td>Sonoff iFan/02/03/04</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>fanDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Fan-Devices">➚</a></td>
</tr>
<tr>
<td>Three Gear Fan</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">

## Thermostats

</td>
</tr>
<tr>
<td>Sonoff NSPanel</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>thDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Thermostat-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff NSPanel86PB (relay only, as a 2-channel switch)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>KKMOON HC-T010-EWF</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>thDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Thermostat-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff NSPanel Pro/Pro 120 (as a temperature sensor)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>thDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Thermostat-Devices">➚</a></td>
</tr>
<tr>
<td>Air Conditioner</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>

<tr>
<td colspan="4">

## Blinds/Motors

</td>
</tr>
<tr>
<td>Sonoff DUALR3/R3-Lite (Motor Mode)</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>KingArt KING-Q4</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td colspan="4">

## Garage Doors

</td>
</tr>
<tr>
<td>Eachen GD-DC5</td>
<td align="center">🟢</td>
<td align="center">🟢</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>KingArt KING-Q1</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Electric Gate Controller (UIID 216)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td colspan="4">

## Other Devices

</td>
</tr>
<tr>
<td>Sonoff Hum Humidifier</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Diffuser</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>eWeLink Groups (shown as a switch)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">

## Zigbee Bridge

</td>
</tr>
<tr>
<td>Sonoff Zigbee Bridge/Pro/Ultra</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">Any device that can be added to the Sonoff Zigbee Bridge via eWeLink should work with the plugin</td>
</tr>
<tr>
<td>Sonoff BASICZBR3</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff ZBMINI</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff MINI-ZB1GP</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff S26R2ZB</td>
<td align="center">⁉️</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff S31ZB</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SNZB-01 Button</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>sensorDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Sensor-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SNZB-02 Temp/Humidity Sensor</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>sensorDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Sensor-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SNZB-02B/02D/02M/02WD Temp/Humidity Sensor</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>sensorDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Sensor-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SNZB-03 Motion Sensor</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>sensorDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Sensor-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SNZB-04 Door/Window Sensor</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>sensorDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Sensor-Devices">➚</a></td>
</tr>
<tr>
<td>Zigbee Single Channel</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Zigbee Multi Channel</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Zigbee Light (Dimmer)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Zigbee Light (Dimmer + CCT)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Zigbee Light (Dimmer + RGBW)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>lightDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Light-Devices">➚</a></td>
</tr>
<tr>
<td>Zigbee Leak Sensor</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>sensorDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Sensor-Devices">➚</a></td>
</tr>
<tr>
<td>Zigbee Smoke Sensor</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>sensorDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Sensor-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff SNZB-01M Button</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff SNZB-06P Presence Sensor</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff SNZB-06P24 Presence Sensor (with light level)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff SNZB-03PR2 Presence Sensor (with light level)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff AirGuard TH Sensor</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff MINI DUO 2-Gang Switch</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff MINI DUO-L 2-Gang Switch (MINI-ZB2GS-L)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff ZBM5-1C Wall Switch</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>singleDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Single-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff ZBM5-3C Wall Switch</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center">configure with <code>multiDevices[]</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Multi-Channel-Devices">➚</a></td>
</tr>
<tr>
<td>Sonoff S60ZBTPF Outlet</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff TRVZB Radiator Valve (1st and 2nd generation)</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff TP-WGZBA Wall Thermostat</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff SWV-BSP/SWV-ZNE Water Valve</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff SWV-ZF2E Two-Zone Water Valve</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff SNZB-09P Indoor Siren</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Zigbee Motor Controller</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Sonoff MINI-ZBRBS Curtain Motor</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td>Graywind Zigbee Shades</td>
<td align="center">🟢</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
<tr>
<td colspan="4">

## Cameras

</td>
</tr>
<tr>
<td>GK-200MP2-B</td>
<td align="center">🔴</td>
<td align="center">🟢</td>
<td align="center">use <code>homebridge-camera-ffmpeg</code> <a href="https://github.com/homebridge-plugins/homebridge-ewelink/wiki/Sonoff-Camera-Setup">➚</a></td>
</tr>
<tr>
<td>eWeLink Camera App</td>
<td align="center">🔴</td>
<td align="center">🔴</td>
<td align="center"></td>
</tr>
</table>

## Accessory Simulations

An accessory simulation can be used to create a custom accessory in Homebridge/HomeKit from a generic single/multi-channel device. See [[Accessory Simulations]] for information. The following accessories can be setup using Accessory Simulations:

* Garage Doors
* Gates
* Blinds
* Windows
* Doors
* Locks
* Taps/Faucets
* Sprinkler Valves
* Heaters
* Coolers
* Humidifiers
* Dehumidifiers
* Leak Sensors
* Air Purifiers
* Thermostats
* Fans
* Doorbells
* Programmable Buttons
* Sensors
* Audio Receivers, Set Top Boxes and Streaming Sticks
