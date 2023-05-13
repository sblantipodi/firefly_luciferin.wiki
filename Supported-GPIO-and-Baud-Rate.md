**Luciferin** supports three different GPIO per microcontroller:

#### ESP8266
- **GPIO2 (Default)** (Hardware accelerated GPIO using UART, prefer this GPIO if you want to be able to use both Wireless Stream and the USB Cable)
- **GPIO3** (Hardware accelerated GPIO using DMA, this is the fastest option for wireless stream, when using GPIO3 USB will not work)
- **GPIO5** (Standard GPIO without hardware acceleration, prefer the first two ones)

#### ESP32
- **GPIO2 (Default)**  (Hardware accelerated GPIO using DMA)
- **GPIO5**  (Hardware accelerated GPIO using DMA)
- **GPIO16** (Hardware accelerated GPIO using DMA) 

#### GPIO can be changed on the fly on both `Full and Light firmware` from the `Firefly Luciferin` settings.  
Are you interested in the achievable framerate? Click [here](https://github.com/sblantipodi/firefly_luciferin/wiki/Very-fast-capture).

## How to change the GPIO in use?

From the "Devices" tab, double click on the GPIO you want to change, **press enter**.  
  
<img width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/gpio1.jpg?raw=true">  
  
---
It will take a while for the user interface to register the change.  
Once the GPIO is changed you can restart the capture.
  
<img width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/gpio2.jpg?raw=true">  


## Baud rate
If you are experiencing flickering and your hardware connections are properly made, lowering the baud rate may reduce the flicker.

If you want to increase the maximum framerate, increasing the baud rate can help. 
ESP8266 with CH340 chip works well up to 1 million baud rate, ESP8266 with CP2102 chip works well up to 921600.

**If you increase the baud rate and your microcontroller doesn't support that speed, you will not be able to change it again until you manually reflash the firmware.**

**The default baud rate for newly flashed devices is 500K for Light Firmware and 115200 for Full firmware.**
			
