LEDs can be grouped together, which is especially useful when you have a LED strip with a very high number of LEDs.

<img align="center" width="400" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/groupleds.jpg?raw=true">

Luciferin provides a dynamically generated test image to help you verify the LED positioning behind your monitor.

### No LED grouping
The following example shows the test image with **no LED grouping applied**:

![settings_screen](https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/test_image_black.gif?raw=true)

### Grouping six LEDs
This example shows the result when **six LEDs are grouped together**:

![settings_screen](https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/groupleds_ti.gif?raw=true)

LED grouping helps:
- LED grouping transmits only the minimal set of color values (e.g., 100 LEDs with group size 2 send only 50 values). The microcontroller expands the grouped data locally for optimal efficiency and latency.
- Reduce visual noise caused by very dense LED strips
- Improve color uniformity
- Reduce processing load when using a large number of LEDs

> For more information on how compression works, see [Lossless compression and overlay](https://github.com/sblantipodi/firefly_luciferin/wiki/Lossless-compression-and-overlay).

