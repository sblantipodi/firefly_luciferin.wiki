The smoothing feature is designed to create seamless transitions between colors, significantly reducing eye strain caused by rapid flashes, such as those in fast-paced games or high-action videos.

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/smoothing_frame_insertion.jpg?raw=true">  

Increasing the smoothing level enhances the fluidity of color transitions but slightly reduces LED responsiveness to sudden changes.   
If you prioritize maximum responsiveness, you may want to disable smoothing.

## How does it work? Linear interpolation with Frame Generation

<img align="center" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/linear_interpolation_frame_insertion.jpg?raw=true">

When the smoothing feature is enabled, Luciferin reduces the capture framerate and starts inserting interpolated frames between captured frames.

**These interpolated frames are generated using linear interpolation**, meaning that each generated frame represents a gradual transition between two captured frames.  
This smooths out abrupt changes in color, making the lighting effect much more natural and fluid.

## Why does the firmware process more frames than the capture system?  
If you're using the smoothing feature, you may notice that the Glow Worm Luciferin firmware processes more frames than Firefly Luciferin captures.

<img align="center" width="550" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/smoothing_framerate.jpg?raw=true">

This is completely normal because interpolated frames are generated in software rather than being captured from the screen.

## Additional Benefits of Frame Generation
- **Reduced CPU & GPU load:** Generating interpolated frames is computationally cheaper than capturing and processing new frames from the GPU. This means higher smoothing levels can reduce overall system load, improving performance.
- **Better motion consistency:** Linear interpolation helps prevent flickering or abrupt jumps in brightness, resulting in a more cinematic and immersive ambient lighting effect.
- **Customizable experience:** Users can adjust the smoothing intensity to find the perfect balance between responsiveness and smoothness, adapting the effect to different types of content.

If you prefer the fastest LED response, disable smoothing. However, for a more pleasant and comfortable viewing experience, enabling frame interpolation can significantly enhance the effect.

## What is Exponential Moving Average (EMA)?
The Exponential Moving Average (EMA) is a smoothing technique that gradually adjusts values over time, giving more weight to recent data while still considering past values.  
Unlike a simple average, EMA reacts faster to changes while still keeping transitions smooth.

## Why Luciferin uses EMA?
Luciferin already uses frame generation with linear interpolation to generate additional frames between captured frames.    
This helps smooth out color transitions, but it still treats every frame equally.    
EMA adds an extra layer of smoothing, making brightness and color changes even more fluid and natural.  

## Advantages of EMA in Luciferin:
- **Even smoother transitions:** EMA prevents sudden color jumps by softly blending recent colors with past ones.
- **Faster reaction to gradual changes:** It keeps transitions smooth without excessive delay, making it ideal for ambient lighting.
- **Reduced flickering:** Helps eliminate small, rapid fluctuations that might appear in fast-moving content.
- **Works alongside frame generation:** EMA does not replace linear interpolation but enhances it, adding extra smoothness without sacrificing responsiveness.

By combining Frame Generation and EMA, Luciferin delivers an even more natural and immersive ambient lighting effect while keeping system performance efficient.

## Smoothing levels in detail
| Smoothing level    | Capture framerate | Frame Generation | Output framerate | EMA    |
|--------------------|-------------------|------------------|------------------|--------|
| No Smoothing       | User defined      | Off              | User defined     | Off    |
| Advanced Smoothing | User defined      | Off              | User defined     | Fast   |
| Level 1            | 30 FPS            | 2x               | 60 FPS           | Medium |
| Level 2            | 20 FPS            | 3x               | 60 FPS           | Medium |
| Level 3            | 15 FPS            | 4x               | 60 FPS           | Medium |
| Level 4            | 10 FPS            | 6x               | 60 FPS           | Medium |
| Level 5            | 5  FPS            | 12x              | 60 FPS           | Medium |
| Level 6            | 2  FPS            | 30x              | 60 FPS           | Slow   |

NOTE: Smoothing feature controls the capture framerate, this is the reason why framerate option is disabled when smoothing is enabled.  
`Advanced smoothing` does not use linear interpolation and frame generation and does not block the framerate, but it still uses `EMA`.





