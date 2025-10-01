If you are using NVIDIA Surround or AMD Eyefinity, you don't need to configure Luciferin for multi-monitor, because the monitors are managed as a single display.

`Luciferin` supports multi monitor configurations (via USB or Wireless through MQTT).
You can choose to use **one microcontroller for all the monitors** or **one microcontroller per monitor**.

## Pros of one microcontroller per monitor (1 LED strip per monitor driven by a dedicated microcontroller)
- No need for daisy chaining multiple monitors, no flying connection between monitors.
- No bandwidth restrictions on the microcontroller, higher framerates are possible.
- Per monitor control, if you have a triple monitor setup, but you want to game on a single monitor, you can do it.

## Pros on one microcontroller for all the monitors (1 single LED strip for all the monitors driven by 1 microcontroller)
- Light effects like rainbow or similar can be synced along the entire LED strip.
- Easier wiring and easier to troubleshoot.

## How to setup multiple monitors

- If you are using FULL firmware and you want to use the same MQTT server on all the monitors, please configure MQTT, skip this step if you are using the LIGHT firmware.  

<img width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/multi_display/multimonitor_1.jpg?raw=true">  
  
- In the "devices" tab, please select dual or triple display as per your preference, please select **"Single device"** if you want to use one microcontroller for all the monitors, click save  

<img width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/multi_display/multimonitor_3.jpg?raw=true">   
  
- `Luciferin` creates a tray icon for each monitor
<img width="100" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/multi_display/triple_monitor_tray_grey.jpg?raw=true">  
  
- Right click the tray icon and configure the number of LEDs you are using on that monitor. 

<img width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/multi_display/multimonitor_7.jpg?raw=true">  

- If you are using one microcontroller per monitor, you need to configure an output device for each monitor. 
Please use "COM ports" if you are using a USB cable, use "Device Name" if you are using Wireless Stream.  

<img width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/multi_display/multimonitor_6.jpg?raw=true">  
  
If you are using a single microcontroller `Firefly Luciferin` will generate a **Gold instance**, gold instance is the master instance that rule them all.

<img width="100" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/multi_display/gold_instance.jpg?raw=true">  

## Screen capture quality
The screen capture quality can be adjusted in the settings under the Mode tab.
- Balanced (recommended): Best option for most users.
- High quality: Provides more precision, but uses more system resources.
- Low quality: Reduces the system load, useful on less powerful machines.

This feature is particularly helpful on lower-end hardware or in multi-screen setups
with high resolutions.

