## Turn off LEDs for long inactivity period

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/power_saving.jpg?raw=true">

`Luciferin` is able to detect inactivity on the LEDs strip, you can choose to turn off LEDs if there is no activity on screen for the configured number of minutes.
The energy saving function is also activated when the screensaver is active.
If the power saving feature is active, LEDs will be turned off when you turn off the PC.

## Add a relay to cut power to the LED strip

There is one tiny controller for each LED on the LED strip, this means that the LED strip continue to consume power even when all the LEDs are powered off. A WS2812B LED strip with 300 LEDs consume up to 6W when all the LEDs are powered off.

Including a power relay can prevent this energy being wasted.  

Some devices, like the DigUno and certain Gledopto models, have an integrated relay. In these cases, it’s necessary to configure the relay GPIO even if no external relays are used.

<img align="center" width="250" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/relay.jpg?raw=true">

You have two options:
1) Add a relay in the DC path after the LED's power supply.
2) Add a relay in the AC path before the LED's power supply.
You can still power the ESP via a USB cable using a separate power supply like a phone charger.

`Luciferin` sends an HIGH signal to GPIO some milliseconds before the LEDs are turned on and a LOW signal some seconds after the LEDs are powered off.

- Relay is controlled via GPIO12 on ESP8266
- Relay is controlled via GPIO12 and GPIO22 on ESP32

NOTE: Some devices, like GLEDOPTO ones, need the GPIO signal to be inverted. You can enable this option when configuring the GPIO.  

Here you can [learn how to change the GPIO in use](https://github.com/sblantipodi/firefly_luciferin/wiki/Supported-GPIO-and-Baud-Rate#how-to-change-the-gpio-in-use).


**PLEASE DOUBLE CHECK YOUR RELAY RATING BEFORE USING IT, __DC RATING IS USUALLY DIFFERENT FROM THE AC RATING__.  
USING A RELAY WHEN THE ESP IS CONNECTED TO USB IS NOT RECOMMENDED.** 