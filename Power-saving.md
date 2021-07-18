## Turn off LEDs for long inactivity period

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/effects.jpg?raw=true">

`Luciferin` is able to detect inactivity on the LEDs strip, you can choose to turn off LEDs if there is no activity for the configured number of minutes.

## Add a relay to cut power to the LED strip

Digital LEDs are basically analog LEDs but each LED has a tiny controller inside of them.  
That means that even when you turn them off each LED will continue using a little bit of power (6W on WS2812B per 300 LEDs).  
  
The QuinLED-Dig-Uno was designed to be able to use a power supply relay and this can be done in 2 different scenarios. Either by adding a relay behind the output of the QuinLED-Dig-Uno board so in the DC path. Or by using 2 power supplies. One to power the board with 5v and GND and another big power supply (5v or 12v) to provide power for the LEDs that has a relay so it can be switched on and off independently.