The smoothing feature is used to smooth the transitions from one color to another,
this is particularly useful to reduce eye strain with contents that produces fast flashing like fast peaced games or similar.

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/smoothing_frame_insertion.jpg?raw=true">  

Higher levels will increase the smoothing effect but LEDs will be slightly less responsive to quick changes.  
If you want the fastest responsiveness from your LEDs, please disable the smoothing features.

## How does it works? Linear interpolation with frame insertion.

<img align="center" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/linear_interpolation_frame_insertion.jpg?raw=true">  

When smoothing feature is enabled Luciferin slow down the capture framerate and it starts inserting computed frames between the captured frames.  

Inserted frames are computed using a linear interpolation between the starting frame and the ending one, in this way, the transition from one color to another is much more smooth.

When using the smoothing feature you may notice that the Glow Worm Luciferin firmware consumes much more frames than what Firefly Luciferin produces.

<img align="center" width="550" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/smoothing_framerate.jpg?raw=true">  

This is completely normal since the computed frames are not counted in the capture pipeline.  

Linear interpolation on the CPU is much faster than grabbing an entire frame from the GPU and process it with the CPU, 
for this reason, higher level of smoothing will help to reduce both CPU and GPU load.

## Exponential Moving Average (EMA) 
The Exponential Moving Average (EMA) is a type of weighted moving average that gives more importance to recent data points while still considering past values. This makes it particularly useful for smoothing time-series data while maintaining responsiveness to recent changes.  

Why Use EMA?
- Smoother Transitions
- Reduces flickering in color changes.
- Creates more natural-looking transitions.
- Faster Adaptation to Changes
- Avoids excessive lag while still filtering out sudden noise.
- Balances Stability and Real-Time Responsiveness
- Keeps the colors steady while allowing smooth adaptation to screen changes.

EMA is enabled by default on all smoothing levels in addition to linear interpolation, improving both fluidity and responsiveness in transitions.


NOTE: Smoothing feature controls the capture framerate, this is the reason why framerate option is disabled when smoothing is enabled.  
`Advanced smoothing` does not use linear interpolation and does not block the framerate, but it still uses `EMA`.





