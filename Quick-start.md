## What you don't need  
<img align="right" width="100" height="100" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/luciferin_logo.png?raw=true">

1) You don't need to be a developer
2) You don't need to be an electrical engineer
3) You don't need a lot of time to complete the job

## What you need  

1) A `Windows PC or Linux` for the screen capture (macOS will be supported soon), captured images are sent to the LED strip that should be positioned behind the monitor.
2) A cheap microcontroler, `ESP8266` or `ESP32` are the recommended ones. The ESP32-S3 is the preferred option.
3) An addressable LED strip, the SK6812 is preferable.
4) A `power supply` for the LED strip
5) **[OPTIONAL]** An `MQTT Server` or an Home Automation system ex: `Home Assistant`, `OpenHAB`, ecc. 

## Install Glow Worm Luciferin firmware on your microcontroller  

<a href="https://www.wemos.cc/en/latest/s3/s3_mini.html"><img align="right" width="200" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/s3_mini_v1.0.0_1_16x16.jpg"></a>  

`ESP8266 and ESP32` are the preferred microcontrollers, they are cheap, they are extremely stable, and they have built in WiFi.  
If you are buying the components to build your Luciferin now, it is better to purchase a new ESP32-S3.

- Please install the firmware using the [web browser based installer](https://sblantipodi.github.io/glow_worm_luciferin) or if you prefer, you can 
  download the firmware from [here](https://github.com/sblantipodi/glow_worm_luciferin/releases) and then use your favourite flash tool.  
**FULL firmware version adds support for remote control and automatic updates, if you flash FULL version you MUST configure** [WiFi or Ethernet](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access). With FULL firmware USB connection is optional.  
**If you flash LIGHT firmware you MUST use a USB cable**.  
NOTE: Driving LEDs via WiFi/Ethernet is faster than USB and it is the recommended method if WiFi signal strength is good or if you have a microcontroller that supports ethernet.

## Connect the LED strip to your microcontroller  

![CIRCUITS](https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/img/ambilight_bb.png?raw=true)
Note: If you want to use the FULL firmware without using a USB cable you need to connect the 5V microcontroller's PIN to the power supply.
If you have a low quality microcontroller, capacitor, resistance and logic level converter helps "stabilizing the circuit".

If you don't want to design your own PCB you may look at the [compatible hardware section](https://github.com/sblantipodi/firefly_luciferin/wiki/Compatible-Hardware).

## Install LED strip behind you monitor
- This is an easy step, a little bit of double sided tape, easy to remove, easy to fix.  
**NOTE:** If you want to use the automatically generated configuration, **your first LED should be positioned in the bottom half of your monitor**. LED strip can be placed clockwise or anticlockwise.

<img width="500" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/moitorled.png">

## Install Firefly Luciferin Java fast screen capture software on your PC  

- Please download and install `Firefly Luciferin` on your PC, you can download it from [here](https://github.com/sblantipodi/firefly_luciferin/releases)
- Once installed the software, start it and select the firmware type you previously installed (`Full firmware` or `Light firmware`).  

<img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/init.png">  

- enter the number of LEDs you are using in the `LEDs config` tab, the orientation of your LED strip and click Save,  
Luciferin will start an auto discover of your Glow Worm Luciferin device.  
 
![Luciferin](https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/settings_screen.png?raw=true)

- Bias lighting can be started by double clicking `Firefly Luciferin` tray icon.
- You can continue reading the Wiki to discover more features [configure Firefly Luciferin for FULL firmware](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access).  
**NOTE: By defaults Glow Worm Luciferin firmware is able drive 50 LED, once you start the `Bias Light` effect, Firefly Luciferin program the firmware with the number od LEDs you configured in the "LEDs config" tab.** 
 
## Want to use it as a lamp, control it remotely, apply special effects to the LED strip, connect it via Home Assistant or OpenHAB?
- [Remote control and FULL firmware configuration](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access)
- [Home Automation](https://github.com/sblantipodi/firefly_luciferin/wiki/Home-Automation-configs)