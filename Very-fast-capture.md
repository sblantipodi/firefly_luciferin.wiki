## What is the Performance Impact on your System?
Firefly Luciferin is a very optimized software and it has **nearly no impact on your system performance**.  
By default Firefly Luciferin captures at 30FPS, if you want you can unlock the framerate.

If you are using a slow microcontroller, capturing at a very high framerate will not help. If you right click the tray icon and then click `FPS`,
you can see the output as shown in the image below. In that output you can see how fast the software is capturing the screen (producing)
and how fast your microcontroller is able to process (consume) this data.

<p align="center">
  <img width="450" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/info_screen.png">
</p>

Increase `baud rate` accordingly to your microcontroller's serial speed, 500K is generally more than enough for 30FPS. Producers framerate should not exceed the consuming one, all data that is not consumed in time, is lost.
Higher baud rate allows for higher framerates when driving LEDs using USB cable but it can cause flickering.
Increasing baud rate is not required if driving LEDs via WiFi or via Ethernet.

Producer framerate should not exceed the consuming one, all data that is not consumed in time, is lost and may cause stuttering.   
A good WiFi signal strength is required for wireless stream.

**Wireless stream using UDP stream is faster than USB cable and it is generally recommended when using the FULL firmware.**

Please check what is the [best GPIO](https://github.com/sblantipodi/firefly_luciferin/wiki/Supported-GPIO-and-Baud-Rate) for your use case for increased performance.

### ESP8266 performance.

| 100 LEDs           | FPS (RGB) | FPS (RGBW) |   
| :---               |:---------:|:----------:|   
| **WiFi UDP GPIO2** |  230 FPS  |  185 FPS   |   
| **WiFi UDP GPIO3** |  255 FPS  |  225 FPS   |   
| **WiFi UDP GPIO5** |  210 FPS  |  175 FPS   |    
| **USB GPIO2**      |  145 FPS  |  115 FPS   |    

| 300 LEDs           |   FPS (RGB)   |  FPS (RGBW)   |   
| :---               |:-------:|:------:|   
| **WiFi UDP GPIO2** | 70 FPS  | 65 FPS |   
| **WiFi UDP GPIO3** | 100 FPS | 75 FPS |   
| **WiFi UDP GPIO5** | 65 FPS  | 60 FPS |    
| **USB GPIO2**      | 45 FPS  | 40 FPS |    

| 500 LEDs           |  FPS (RGB)   |  FPS (RGBW)   |   
| :---               |:------:|:------:|   
| **WiFi UDP GPIO2** | 45 FPS | 35 FPS |   
| **WiFi UDP GPIO3** | 60 FPS | 45 FPS |   
| **WiFi UDP GPIO5** | 45 FPS | 35 FPS |   
| **USB GPIO2**      | 30 FPS | 25 FPS |    

### ESP32 performance.
GPIO in use does not affect performance on ESP32.

| 100 LEDs           | FPS (RGB) | FPS (RGBW) |   
| :---               |:---------:|:----------:|   
| **WiFi UDP**       |  300 FPS  |  235 FPS   |   
| **USB**            |  150 FPS  |  150 FPS   |    
| **Ethernet**       |  160 FPS  |  160 FPS   |    

| 300 LEDs           |   FPS (RGB)   |  FPS (RGBW)   |   
| :---               |:-------:|:------:|   
| **WiFi UDP**       | 105 FPS | 80 FPS | 
| **USB**            | 80 FPS  | 50 FPS |    
| **Ethernet**       |  100 FPS  |  78 FPS  |    

| 500 LEDs           |  FPS (RGB)   |  FPS (RGBW)   |   
| :---               |:------:|:------:|   
| **WiFi UDP**       | 65 FPS | 50 FPS |  
| **USB**            | 40 FPS  | 40 FPS  |
| **Ethernet**       |  60 FPS  |  47 FPS  |     

Note: USB tests have been done at 1.5 million baudrate on both ESP8266 and ESP32. Both microcontrollers use CH340 UART chip.
The Ethernet port guarantees better latency compared to other connection methods; however, at extremely high frame rates, it may have a higher overhead.
Performance is influenced by the connection method and the CPU performance of the microcontroller.
These benchmarks can help you understand what is best for your use case.

## The use of anti-lag technologies is recommended whenever possible
When the GPU is under heavy load, for example, when running a video game, using anti-lag technologies like `NVIDIA Reflex-Boost` or `AMD Anti-Lag` can help maximize Luciferin’s response.

## GPU hardware acceleration using Java Native Access
Screen capturing is pretty slow and very CPU intensive in Windows systems (Linux is much more efficient in this regard),
for this reason I wrapped the Windows GDI32 C class using [Java Native Access](https://github.com/java-native-access/jna) to access Windows hardware acceleration.

This API captures and delivers captured frames in GPU memory.

If you are running Windows 8 or Windows 10/11 you can use `Desktop Duplication API (DDUPL)`, it's the fastest implementation yet, no lag,
no stutter, very small usage of resources. DDUPL is accessed via [JNA](https://github.com/java-native-access/jna) using the [GStreamer bindings for Java](https://gstreamer.freedesktop.org/bindings/java.html).

## CPU acceleration using AVX SIMD extensions
Firefly Luciferin detects your CPU capabilities and uses the best ones available.

<img align="center" width="400" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/simd.png?raw=true">

`Advanced Vector Extensions` are `Single Instruction, Multiple Data` extensions to the x86 instruction set architecture for microprocessors from Intel and Advanced Micro Devices (AMD).  
AVX 512 and AVX 256 offer great performance and resource optimization benefits.  
The Info menu displays the current CPU latency. Lower values indicate better performance. This value can be influenced by your screen resolution, capture area dimensions, CPU/RAM overclocking, and AVX extensions available on the CPU.
Auto settings is the recommended option.

# SIMD Benchmark

At startup, the system benchmarks two SIMD (vectorized) processing strategies on real frames and picks the fastest one for the host CPU. After selection, only the winner is used.

#### Why

Processing every captured frame is the single biggest CPU bottleneck. SIMD (AVX2 / AVX-512) processes **16–32 pixels at once** instead of one at a time, but different CPUs execute different vector strategies at different speeds. A static choice would be suboptimal on some hardware - so the system measures and decides at runtime.

#### How

| Phase | What happens |
|-------|-------------|
| **Detect** | Checks if the CPU supports SIMD. Falls back to a scalar loop if not. |
| **Benchmark** | For a few milliseconds, processes frames with **both** strategies - `FULL_VECTOR` (one vector per iteration) and `DOUBLE_VECTOR` (two vectors per iteration) - and accumulates nanoseconds per LED. |
| **Select** | Picks the strategy with the lowest average time. |
| **Run** | Uses the winner for the rest of the session. |

#### Override

| Environment variable | Effect |
|----------------------|--------|
| `LUCIFERIN_SIMD_STRATEGY_OVERRIDE=FULL_VECTOR` | Skip benchmark, always use FULL_VECTOR |
| `LUCIFERIN_SIMD_STRATEGY_OVERRIDE=DOUBLE_VECTOR` | Skip benchmark, always use DOUBLE_VECTOR |
| (not set) | Runtime benchmark runs normally |

