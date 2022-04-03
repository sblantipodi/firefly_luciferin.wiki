## Color Temperature and White Balance
In the simplest possible words, white balance is the setting that allows you to choose the most accurate colours for a scene.

When we talk about colour temperature we are referring to the warmth or coolness of light.  
Warmer light being more yellow, cooler being more blue. There is no ‘standard’ ‘White’ LED.    
Candles are very warm of course, basically yellow/orange, whereas daylight at noon is very cool.  The colour or warmth of white light is ranked on a scale, The Kelvin scale, the warmer the colour the lower the colour temperature. Candles being around 2000 degrees Kelvin (k) while daylight typically 5500 – 6500k.

<img align="center" width="700" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/Lighting-colour-temperature.jpg?raw=true">  

Luciferin gives you the possibility to precisely correct the Color Temperature by adjusting the White Balance in the settings.

<img align="center" width="500" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/whitebalance.png?raw=true">  

**If you put the slider in the center, colore temperature adjustment is disabled.**

## RGB and RGBW support
Luciferin supports **RGB strips** (WS2812B) and **RGBW strips** (SK6812).  
You can choose the type of the LED strip you are using from the settings.

<img align="center" width="500" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/luciferin_rgb_rgbw.png?raw=true">  

- **RGB:** RGB strips only
- **RGBW:** white is reproduced only with the white component (lower power consumption)  
- **RGBW mixed (Brighter):** all four channels are used for white (high power consumption, maxed out brightness)  
- **RGBW (RGB only):** white is reproducedonly by RGB components (white channel is not used)


## Gamma correction
The effect of gamma correction on an image: The original image was taken to varying powers, showing that powers larger than 1 make the shadows darker, while powers smaller than 1 make dark regions lighter.  

<img align="center" width="330" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/white_balance/gamma.jpg?raw=true">  

You can find some basics on Gamma Correction [here.](https://en.wikipedia.org/wiki/Gamma_correction)

## Conclusion
Remember, the values in the charts in this article are merely a starting point for your own explorations and experiments. Particularly with the black body illuminants, the color of lighting is all relative, so remember to adjust your values accordingly. 