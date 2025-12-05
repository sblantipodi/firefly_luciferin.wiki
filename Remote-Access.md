## Configure WiFi, Ethernet, MQTT on Glow Worm Luciferin FULL firmware using the Web Installer

Luciferin Web Installer is available [here](https://sblantipodi.github.io/glow_worm_luciferin).  

Please click the `Install FULL` button
  
<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/web_installer/1_webinstaller.png?raw=true">  
  
The install procedure will ask you the COM port where you want to install the firmware.
Once the installation is finished you'll be able to enter the WiFi credentials.  
  
<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/web_installer/4_webinstaller.png?raw=true">  
  
If you entered the right credentials you can visit the device where you can finish the firmware configuration.
If you entered wrong credentials, please reinstall the firmware and select "erase device" checkbox during the process to clean the stored credentials.
  
<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/web_installer/5_webinstaller.png?raw=true">  
  
Click visit device. Once landed on the Web Interface, click the three lines button on the top right to access the firmware settings.  
**MQTT is optional but if you want to use MQTT**, you must enable MQTT on the Web Interface settings.   
If you are using an [ethernet device](https://github.com/sblantipodi/firefly_luciferin/wiki/Compatible-Hardware#ethernet-devices) in this page you can enable Ethernet.  
  
<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/web_installer/7_webinstaller.png?raw=true">  
  
There is an alternative way to configure the firmware for people who don't want to use the web installer. More info [here](https://github.com/sblantipodi/firefly_luciferin/wiki/WiFi-and-MQTT-configuration-using-the-Luciferin-Access-Point).

## Provision directly from Firefly Luciferin

You don’t always need the Web Installer to set up your device.
Firefly Luciferin can provision the firmware directly, letting you configure WiFi and MQTT without touching the browser.

This feature becomes extremely handy if your device suddenly goes offline. for instance, when your WiFi password changes and the device can’t reconnect.
With Firefly Luciferin, you can bring it back to life in seconds, no reflashing required.

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/provisioning.png?raw=true">

## Configure Firefly Luciferin for FULL firmware

You can download Firefly Luciferin [here](https://github.com/sblantipodi/firefly_luciferin/releases).  
**If you are using the FULL firmware**, you need to enable `FULL firmware` in the `Firefly Luciferin` settings, `Mode` tab, enabling MQTT in the `Network` tab is optional.  
**If you want to use MQTT, both Firefly and Glow Worm must be configured to use MQTT. If you don't want to use MQTT, please disable MQTT on both Firefly and Glow Worm.**
Note: Once Firefly Luciferin is properly paired with a Glow Worm device, any changes made in Firefly are automatically transferred to the Glow Worm device.
Wireless Stream is the recommended setting and it's generally faster than USB.

<img align="center" width="750" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/enable_wifi_mixed.png?raw=true">  

if you have more than one devices running Glow Worm firmware it is recommended to select which device to use in the `Output device` section under the `Mode tab`.

## Luciferin Web Interface
Glow Worm Luciferin FULL firmware exposes a `Web Interface` to control your lights from your browser without the needs of the Firefly Luciferin PC client.

<img align="center" width="750" src="https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/img/web_interface.jpg?raw=true">  

If you are on Windows, macOS or newer Android smartphones you can access your device by pointing your browser to:  
http://your_device_name.local  
another method is to use the IP address of your microcontroller, example:  
http://192.168.1.82

The web interface features a `Save state` button. Pressing this button will store color, current effect, and brightness information in memory to retain these settings after a reboot. If the lights are on, they will automatically turn on after reboot. If the lights are off, they will remain off after reboot.

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/webinterfaceaccess.png?raw=true">

If `Firefly Luciferin` is correctly configured, you can see your devices in the "Devices" tab and you can access the web interface
by clicking on the device's IP.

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
- bpm
- fire
- twinkle
- rainbow
- chase rainbow
- solid rainbow
- mixed rainbow
- solid

If you are using MQTT you can consider adding `Luciferin` to `Home Assistant` in one click via `MQTT Auto Discovery`. 