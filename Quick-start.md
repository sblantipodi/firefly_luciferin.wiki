
## What You Don't Need
<img align="right" width="100" height="100" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/luciferin_logo.png?raw=true">

You can set up Glow Worm Luciferin even if you are **not an expert**:

1. You don't need to be a developer.
2. You don't need to be an electrical engineer.
3. You don't need a lot of time to complete the setup.

---

## What You Need

1. **A PC for screen capture**: Windows or Linux (macOS support coming soon). The captured images are sent to the LED strip behind your monitor.
2. **A microcontroller**: ESP8266 or ESP32 are recommended. The ESP32-S3 is the preferred choice.
3. **An addressable LED strip**: SK6812 is recommended.
4. **A power supply** for the LED strip.
5. **[Optional]** An MQTT server or a Home Automation system (e.g., Home Assistant, OpenHAB).

---

## Install Glow Worm Luciferin Firmware on Your Microcontroller

<a href="https://www.wemos.cc/en/latest/s3/s3_mini.html"><img align="right" width="200" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/s3_mini_v1.0.0_1_16x16.jpg"></a>

ESP8266 and ESP32 microcontrollers are preferred because they are cheap, stable, and have built-in WiFi.  
If you are buying components now, consider the **ESP32-S3** for the best performance.

- Install the firmware using the  
[![Web Installer](https://img.shields.io/website/https/sblantipodi.github.io/glow_worm_luciferin.svg?label=Web%20Installer&down_color=red&down_message=offline&up_color=4bc51d&up_message=online&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAAIAAAACACAMAAAD04JH5AAAAD1BMVEUAAAD%2F%2F%2F%2F%2F%2F%2F%2F%2FVyL%2F%2F%2F8bK2t7AAAAA3RSTlMAARYXuUDOAAAAhklEQVR42u3WyQ2AMAwEQAz9lxxCCRCuONHse2XPy3JsS98EAAAAAAAAQDpAfLywAgAADAuoJ716dw4AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAMAwgLcCAACQH%2FB3AAAAAAAAAPoDWovrxYdjBwAAmA7QerAKAADANICnD0sBAADIDjgAPijZuQgZskEAAAAASUVORK5CYII%3D)](https://sblantipodi.github.io/glow_worm_luciferin)
- or download the firmware from **[here](https://github.com/sblantipodi/glow_worm_luciferin/releases)** and flash it using your preferred tool.

**Firmware types:**

- **FULL Firmware**: supports remote control and automatic updates. You must configure [WiFi or Ethernet](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access). USB connection is optional.
- **LIGHT Firmware**: requires a USB cable.

> Driving LEDs via WiFi/Ethernet is faster than USB and is recommended if your WiFi signal is strong or if your microcontroller supports Ethernet.

---

## Connect the LED Strip to Your Microcontroller

![Circuit Diagram](https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/img/ambilight_bb.png?raw=true)

**Notes:**

- For FULL firmware without USB, connect the **5V microcontroller pin** to the power supply.
- For low-quality microcontrollers, adding a **capacitor, resistor, and logic level converter** can help stabilize the circuit.
- If you don't want to design your own PCB, see the **[Compatible Hardware](https://github.com/sblantipodi/firefly_luciferin/wiki/Compatible-Hardware)** section.

---

## Install the LED Strip Behind Your Monitor

- Use double-sided tape for an easy and removable installation.
- The LED strip can be positioned clockwise or counterclockwise.

<img width="500" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/moitorled.png">

---

## Install Firefly Luciferin Software on Your PC

- Download and install **Firefly Luciferin**  
[![Firefly Luciferin](https://img.shields.io/website/https/github.com/sblantipodi/firefly_luciferin/releases.svg?label=Firefly%20Luciferin&down_color=red&down_message=offline&up_color=orange&up_message=Download&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAAIAAAACACAMAAAD04JH5AAAAD1BMVEUAAAD%2F%2F%2F%2F%2F%2F%2F%2F%2FVyL%2F%2F%2F8bK2t7AAAAA3RSTlMAARYXuUDOAAAAhklEQVR42u3WyQ2AMAwEQAz9lxxCCRCuONHse2XPy3JsS98EAAAAAAAAQDpAfLywAgAADAuoJ716dw4AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAMAwgLcCAACQH%2FB3AAAAAAAAAPoDWovrxYdjBwAAmA7QerAKAADANICnD0sBAADIDjgAPijZuQgZskEAAAAASUVORK5CYII%3D)](https://github.com/sblantipodi/firefly_luciferin/releases)
- Launch the software and select the firmware type you installed (**Full** or **Light**).

<img width="400" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/init.png">

1. Go to the **LEDs Config** tab.
2. Enter the number of LEDs and the strip orientation, then click **Save**.
3. Firefly Luciferin will auto-discover your Glow Worm Luciferin device.

![Settings Screen](https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/settings_screen.png?raw=true)

- Start bias lighting by **double-clicking the tray icon**.
- Continue reading the wiki for more features: [FULL firmware configuration](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access).

> By default, the firmware drives **50 LEDs**. Firefly Luciferin will update the firmware with your configured number of LEDs when the Bias Light effect starts.

---

## Advanced Features

Want to use it as a **lamp**, control it **remotely**, apply **special effects**, or integrate with **Home Automation**?

- [Remote control and FULL firmware configuration](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access)
- [Home Automation integration](https://github.com/sblantipodi/firefly_luciferin/wiki/Home-Automation-configs)
