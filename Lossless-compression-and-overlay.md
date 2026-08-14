Firefly Luciferin (the PC-side capture application) and Glow Worm Luciferin (the ESP8266/ESP32 firmware) exchange LED color data continuously, frame after frame, over UDP (and optionally USB serial). As LED strip lengths grow hundreds or even thousands of individually addressable LEDs the volume of data that has to be sent for every single frame grows with it. To keep the system fast, responsive, and reliable even on larger setups, the Luciferin ecosystem implements a lossless Run-Length Encoding (RLE) compression scheme for LED frame data.

<img align="center"  src="https://github.com/sblantipodi/firefly_luciferin/blob/rle-map_tofix/data/img/ovelay.jpg?raw=true">  

>Through the [Test Image](https://github.com/sblantipodi/firefly_luciferin/wiki/Test-image-and-latency-test) feature you can enable an `overlay` that shows, in real time on screen, exactly what is being sent to the LEDs. It also provides information about the lossless compression in use, the capture framerate, and the dynamic‑range handling.

"Lossless" means exactly what it says: the color values received by the firmware are bit-for-bit identical to the ones captured and processed on the PC side. Compression only removes redundancy in how the data is represented on the wire it never approximates, rounds, or discards color information.

###  Why compress LED data at all?

Every frame update is, at its core, a list of RGB (or RGBW) values, one per LED. Sent naively, this list is:


Bandwidth-heavy: a strip of 300 LEDs needs 900 bytes per frame just for raw color data (3 bytes × 300 LEDs), before any protocol overhead. At high frame rates this adds up quickly.
Sensitive to packet size limits: UDP packets and USB serial buffers both have practical size ceilings. Larger strips risk exceeding a single packet, which historically required chunking (splitting one frame across multiple packets, then reassembling them on the firmware side).
A bottleneck for responsiveness: the more bytes that need to travel down the wire (or through USB), the more latency and jitter can creep into the lighting effect, especially on constrained microcontrollers like the ESP8266.

RLE compression tackles this directly: instead of sending every LED's value individually, it sends runs of identical consecutive values as a single (value, count) pair. Because ambient-lighting content is often made up of large blocks of similar or identical color (background colors, letterboxing bars, solid-color scenes, gradients with many near-identical steps), a large fraction of any given frame typically compresses very well.

### Why grouped LEDs benefit the most

Firefly Luciferin supports LED grouping, where several physical LEDs are driven from a single logical color value (useful for very dense strips, or when finer per-LED addressing isn't needed for a particular zone). Grouping has a direct, compounding benefit for compression:

Without grouping, neighboring LEDs can still differ slightly frame to frame (video content, gradients, capture noise), which breaks up otherwise-long runs.
With grouping, multiple physical LEDs collapse into fewer logical values, which mechanically increases the length of runs of identical values and RLE compression ratio scales directly with run length. Longer runs mean fewer (value, count) pairs are needed to describe the same number of physical LEDs, so the compressed payload shrinks proportionally more than it would on an ungrouped strip.


In practice, this means setups using grouping see the largest reduction in bytes-on-the-wire, on top of the baseline savings RLE already provides a nice compounding effect for large or dense installations where grouping is common anyway.

### Benefits in summary

Lower bandwidth usage over UDP and USB, for the same visual result.
Fewer multi-chunk packets needed per frame, since compressed frames are more likely to fit in a single packet.
Better scalability to large LED counts without sacrificing frame rate.
No quality loss compression is fully lossless, so the firmware reconstructs the exact same values that were sent.
Extra gains with LED grouping, where longer runs of identical values make the compression ratio even higher.

> For more information on how compression works, see [Run Length Encoding Algorithm](https://github.com/sblantipodi/firefly_luciferin/wiki/Run-Length-Encoding-Algorithm).
