[**Glow Worm Luciferin**](https://github.com/sblantipodi/glow_worm_luciferin) is a firmware designed for **ESP microcontrollers**.  

**ESP8266, ESP32, ESP32-C3, ESP32-S2, ESP32-S3 are fully supported**.  
The ESP32-S3 is currently the newest and most powerful ESP32 chip.

If you want to use another microcontroller you can build your own firmware.  
D1 Mini format is compatible with the [Luciferin Official PCB](https://github.com/sblantipodi/firefly_luciferin/wiki/Ready-to-print-PCB).

These are some microcontrollers that are fully tested with Luciferin.

## Lolin D1 Mini [ESP32-C3, ESP32-S2, ESP32-S3]
| Lolin ESP32-C3                                                                                                                                                        | Lolin ESP32-S2                                                                                                                                                        | Lolin ESP32-S3                                                                                                                                                             |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://www.wemos.cc"><img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/c3_mini_v2.1.0_1_16x16.jpg"></a> | <a href="https://www.wemos.cc"><img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/s2_mini_v1.0.0_1_16x16.jpg"></a> | <a href="https://www.wemos.cc"><img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/s3_mini_v1.0.0_1_16x16.jpg"></a> |  

## Lolin D1 Mini [ESP8266]
| LOLIN ESP8266 D1 Mini 4MB | LOLIN ESP8266 D1 Mini Pro 4MB                                                                                                                                |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|<a href="https://www.wemos.cc"><img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/d1_mini_v4.0.0_1_16x16.png"></a>| <a href="https://www.wemos.cc"><img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/d1_mini_pro_v2.0.0_1_16x16.jpg"></a> |

Full firmware requires an ESP8266 with 4MB of flash memory, Light firmware can run on ESP8266 Lite with 1MB of flash memory.

## ESP32
|  Lolin ESP32 D32     | TinyPICO ESP32                                                                                                                                               |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
|<a href="https://www.wemos.cc"><img width="400" src="https://docs.wemos.cc/en/latest/_images/d32_v1.0.0_1_16x16.jpg"></a>| <a href="https://www.tinypico.com/"><img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/tinypico.jpg"></a> |  

## Ethernet devices
| QuinLED-ESP32-ABE                                                                                                                                                | WT32-ETH01                                                                                                              | ESP32-POE                                                                                                                                               |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| <img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/quindor_esp32_eth.png"> | <img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/wt32-eth01.jpg">  | <img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/esp32poe.jpg"> |  

NOTE: Ethernet devices must be directly supported by the firmware. These are the supported ethernet devices:
- QuinLed-ESP32-Ethernet
- QuinLed-Dig-Octa Brainboard-32-8L
- LilyGO-T-ETH-POE
- LilyGO-T-POE-Pro
- WT32-ETH01
- ESP32-ETHERNET-KIT-VE
- ESP32-POE
- ESP32-POE-WROVER
- WESP32

Thanks to [Arduino Boostrapper](https://github.com/sblantipodi/arduino_bootstrapper), Luciferin can run on a lot of devices but if you want to run of a different board than ESP8266/ESP32, you need to manually compile the firmware.

## LED Strip WS2812B/SK6812/APA102/SK9812 5V
Luciferin supports RGB and RGBW strips. 60 LEDs per meter is generally bright enough for most applications and does not require a lot of power.
SK6812 is a good choice if you need to purchase LEDs right now.

<img width="700" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/ledstrip.jpg?raw=true">

[WS2812B RGB 5V LED strip](https://it.aliexpress.com/wholesale?catId=0&initiative_id=SB_20200731160829&origin=y&SearchText=WS2812B+5v) | [SK6812 RGBW 5V LED strip](https://it.aliexpress.com/wholesale?catId=0&initiative_id=SB_20220318143945&SearchText=SK6812B+5v)

You can learn how to configure Luciferin for RGB or RGBW strip [here](https://github.com/sblantipodi/firefly_luciferin/wiki/Color-Temperature-and-White-Balance).

## Power supply for the LED strip
You need to buy a [power supply](https://it.aliexpress.com/wholesale?catId=0&initiative_id=SB_20200731160904&SearchText=5v+power+supply) capable of powering all the LEDs you want. For 60 LEDs a power supply of at least 5V/3A it's recommended, for 120 LEDs you need a 5V/6A power supply, do your math here.
A bigger power supply generally works better and runs less hot than a smaller one. **Don't undersize the power supply**.

## Simple schematic
![CIRCUITS](https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/img/ambilight_bb.png)
**FULL firmware version adds suppmaddaort for remote control, if you flash FULL version you MUST configure** [WiFi and MQTT](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access). With FULL firmware USB connection is optional.  
**If you flash LIGHT firmware you MUST use USB cable**.  
Note: If you want to use the FULL firmware without using a USB cable you need to connect the 5V microcontroller's PIN to the power supply.

## Luciferin Official PCB

<img align="center" width="700" src="https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/CAD_schematics/PCB_ESP8266/img/PCB_front.jpg?raw=true">
<img align="center" width="700" src="https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/CAD_schematics/PCB_ESP8266/img/pre_after.jpg?raw=true">

If you don't want to design your own PCB and you have a soldering iron, you might find [Luciferin's official PCB](https://github.com/sblantipodi/firefly_luciferin/wiki/Ready-to-print-PCB) interesting.

## Pre-build boards support
Luciferin supports pre-build boards like [QuinLED-Dig-Uno](https://quinled.info/pre-assembled-quinled-dig-uno/), [QuinLED dig2go](https://quinled.info/quinled-dig2go/) or [Gledopto](https://gledopto.com/).

| [QuinLED-Dig-Uno](https://quinled.info/pre-assembled-quinled-dig-uno/)                                                                                                                                                  | [QuinLED dig2go](https://quinled.info/quinled-dig2go/)                                                                                                              | [GLEDOPTO](https://gledopto.com/)                                                                                                                                 |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| [<img width="500" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/quinled.png?raw=true">](https://quinled.info/pre-assembled-quinled-dig-uno/) | [<img width="500" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/dig2go.jpg?raw=true">](https://quinled.info/quinled-dig2go/)  | [<img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/gledopto.png">](https://gledopto.com) |  


DigUno and dig2Go board uses GPIO16 as default pin, so don't forget to [configure the GPIO](https://github.com/sblantipodi/firefly_luciferin/wiki/Supported-GPIO-and-Baud-Rate) if you choose to use this board. dig2go is limited to 5V/3A, brightness can be limited when using a lot of LEDs.

Gledopto boards need the [inverted relay option](https://github.com/sblantipodi/firefly_luciferin/wiki/Supported-GPIO-and-Baud-Rate#how-to-change-the-gpio-in-use) to work correctly