## Connect to the WiFi and MQTT network.
Thanks to [Arduino Bootstrapper](https://github.com/sblantipodi/arduino_bootstrapper), **Glow Worm Luciferin** firmware starts an access point for easy configuration via a web browser.  
Please connect to the access point, if you search for WiFi networks you will find your ESP **device named GLOW_WORM**, once connected go to http://192.168.4.1 and you will access a GUI where you can enter all the passwords without the needs of hardcoding them.

<p align="left">
  <img width="450" src="https://raw.githubusercontent.com/sblantipodi/glow_worm_luciferin/master/assets/img/luciferin_access_point.jpg">
</p>

1) **Device Name:** The device name you will use in Firefly Luciferin to point to your microcontroller. If you have multiple devices, choose a different device name.
2) **IP Address:** The IP address that your ESP should use (this field is optional, if you leave it blank it will use DHCP).
3) **SSID:** Your Wifi SSID, the name of your Wifi.
4) **Wifi Password:** Your Wifi password
5) **OTA Password:** You can use this password to update Luciferin via wireless.
6) **MQTT Server IP:** The IP address of your MQTT server. (MQTT is optional)
7) **MQTT Server Port:** The port of your MQTT server. (MQTT is optional)
8) **MQTT Username:** The username you use to login to your MQTT server. (MQTT is optional)
9) **MQTT Password:** Your MQTT password. (MQTT is optional)
10) **GPIO PIN FOR THE LED STRIP:** The GPIO PIN you want to use to drive your LED strip (2, 3, 5 or 16).  
   Please read here to understand what is the [best GPIO](https://github.com/sblantipodi/firefly_luciferin/wiki/Supported-GPIO-and-Baud-Rate) for your use case.

**Please double check your input before clicking the 'Store config' button. If you enter wrong data you need to erase the ESP memory and reflash the firmware.**

## Configure Firefly Luciferin for FULL firmware

If you are using the FULL firmware, you need to enable WiFi on the `Firefly Luciferin` settings, enabling MQTT is optional.  
**If you want to use MQTT, both Firefly and Glow Worm must be configured to use MQTT. If you don't want to use MQTT, please disable MQTT on both Firefly and Glow Worm.**

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/enable_wifi.jpg?raw=true">

if you have more than one devices running Glow Worm firmware it is recommended to select which device to use in the `Output device` section under the `Mode tab`.

## Luciferin Web Interface
Glow Worm Luciferin FULL firmware exposes a `Web Interface` to control your lights from your browser without the needs of the Firefly Luciferin PC client.

<img align="center" width="750" src="https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/img/web_interface.jpg?raw=true">

If you are on Windows or macOS you can access your device by pointing your browser to:  
http://your_device_name.local  
If you are using Android you need to enter the IP address of your microcontroller, example:  
http://192.168.1.82

## MQTT support  

**Luciferin** supports `MQTT` and can be controlled via a smartphone or via a PC remotely using a generic MQTT client.

![SCREENSHOT](https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/img/HA_mobile_client_screenshot.jpg?raw=true)

## Default topic
```
lights/glowwormluciferin/set
```

## Turn ON/OFF the LED strip remotely, apply light effects  

```yaml
{"state": "ON"}
```
```yaml
{"state": "OFF"}
```
```yaml
{"state": "ON", "effect": "rainbow"}
```

Those are the supported effects:
- GlowWorm
- GlowWormWifi
- bpm
- rainbow
- solid rainbow
- mixed rainbow
- solid
