## Official Printed Circuit Board for Luciferin

<a href="https://raw.githubusercontent.com/sblantipodi/glow_worm_luciferin/refs/heads/master/assets/CAD_schematics/PCB_ESP8266/img/PCB_front.jpg"><img width="700" src="https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/CAD_schematics/PCB_ESP8266/img/PCB_front.jpg?raw=true"></a>  
(click the image to zoom)  

If you don't want to design your own PCB and you have a soldering iron, you might find Luciferin's official PCB interesting.

All you need to do to create your Luciferin PCB is:
1) Download the GERBER file for the [D1 Mini format](https://github.com/sblantipodi/glow_worm_luciferin/raw/master/assets/CAD_schematics/PCB_ESP8266/Gerber_Luciferin_ESP8266_PCB_V1.1_final.zip).
2) "Print the GERBER file" using your favourite PCB Fabrication Manufacturer. If you want to use JLCPCB [here a link](https://jlcpcb.com/help/article/how-do-i-place-an-order) on how to place the order.
3) Order all the components from Amazon, Aliexpress, Mouser, Digikey or where you prefer.
- BOM (bill of material):
  - D1 Mini board (Lolin ESP8266, Lolin ESP32-C3 Mini, Lolin ESP32-S2 Mini, Lolin ESP32-S3 Mini).   
   For new purchases, preference should be given to chips from the ESP32-S3 or ESP32-C6/C5 families.
  - 74AHCT125N (logic level converter from 3.3V to 5V) **NOTE: align the notch correctly before soldering**.
  - 1500uf 16V capacitor
  - 100nf capacitor
  - 3x 330 Ohm resistance (R1, R2, R3)
  - WS2812B 5V LED strip
  - Fuse holder (search for Keystone Electronics 3557-2)
  - Full size "ATO" fuses. (WS2812B consume up to 0.060A each LED. This means that if you have 100 LEDs your strip needs 6A, you want a fuse value that isn’t too high because it gives less protection but too low values might pop the fuse while nothing is wrong. For example with a load of 6A a 7.5A fuse will be ok).
  - Header pins (2.54mm)
  - Jumpers (2.54mm)
  - 5x 2pin terminal block (5.08mm)
  - OPTIONAL [for auto brightness](https://github.com/sblantipodi/firefly_luciferin/wiki/Eye-care-and-night-mode#automatic-brightness-control-using-ldr): LDR GL5516 (R5) + 10k Ohm resistance (R4)

5) Solder all the components on the PCB. You can't go wrong if you follow the silkscreen on the PCB.
6) Enjoy.

### Parts (this video shows how to solder the PCB)
[<img align="center" width="700" src="https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/CAD_schematics/PCB_ESP8266/img/all_parts_play.jpg?raw=true">](https://youtu.be/J4TE75ME86w)

### All parts assembled
<img align="center" width="700" src="https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/CAD_schematics/PCB_ESP8266/img/all_parts_assembled.jpg?raw=true">

### How to connect the strip
- Once all parts are assembled you can connect your power supply to the first terminal block. (+ IN -)
- LED strip must be connected on both sides. You can use the second and third terminal block for the purpose. (+ OUT -)
- The digital pin of the LED strip must be connected to the fourth or the fifth terminal block in the relative position.   
  Check it [here](https://github.com/sblantipodi/firefly_luciferin/wiki/Supported-GPIO-and-Baud-Rate) how to choose the right GPIO.
  If you connect the digital pin of the strip to the fourth terminal block in the "ALL" position, you can switch between a GPIO to another simply by moving the jumper to the relative GPIO.
- If you want to use a relay, link [here](https://github.com/sblantipodi/firefly_luciferin/wiki/Power-saving-features#add-a-relay-to-cut-power-to-the-led-strip). Relay is optional.
- **DO NOT ADD A JUMPER on the USB pins if you want to use USB cable. Put the jumper in case you are not using a USB cable.**

### Max load
Luciferin PCB has been tested up to 10A when using 1oz and up to 15A when using 2oz.  
(You can choose 1oz or 2oz when "printing the PCB")  
The tests were done using quality components with an appropriate rating.  
Thermal testing with a thermal camera in free air showed that with max load,  
PCB has a temperature raise over ambient of 15°C.

<img width="800" src="https://github.com/sblantipodi/glow_worm_luciferin/blob/master/assets/CAD_schematics/PCB_ESP8266/img/thermal_test.png?raw=true">

## PCB Upgradeability

Luciferin PCBs are designed to be **future-proof and fully upgradable**.  
Your setup will never become obsolete or unsupported.

If you originally built your Luciferin PCB using an **ESP8266** and later decide to upgrade to a newer microcontroller (ESP32, ESP32-C3, ESP32-S2, ESP32-S3, and others), you can do so simply by **replacing the microcontroller** with a supported one in **full D1 Mini format**.  
No PCB redesign is required.

## Luciferin Module for the Official PCB

If you prefer using a board that is **smaller than the D1 Mini**, features a **newer chip**, is **cheaper**, or simply fits your personal preference, you can still use it by adopting the **Luciferin Module for the Official PCB**.

<img width="700" src="https://www.dpsoftware.org/pcb_noeth.jpg">

The Luciferin Module supports a wide range of boards with pin spacing of **6 × 2.54 mm (15.24 mm)**, such as:

- WaveShare **Zero** series
- Seeed Studio **XIAO** series
- ESP32 **Super Mini** series
- Unexpected Maker **Tiny** series
- Adafruit **QT Py** series
- Other compatible boards with similar pin layouts

NOTE: Power pins (VCC and GND) must be located within the first three pins on either the left or right side of the board.

### Hardware and Software Configuration

Luciferin can be configured on **both the software side and the hardware side**.

#### Software Configuration (GPIO Mapping)

Using the **Glow Worm Luciferin firmware**, you can remap the GPIOs so that the pins on your specific board match the pin positions expected by the official Luciferin PCB.  
This allows you to use different microcontrollers without changing the PCB layout.

#### Hardware Configuration (Power and Ground)

Power lines (**5V, 3V3, and GND**) cannot be reassigned via software.  
However, the **Luciferin Module for the Official PCB** allows you to configure them easily at the hardware level.

This is done by applying a **small drop of solder** on specific solder pads on the module.

#### Example

Suppose your board has:

- **5V** on the first pin on the right
- **GND** on the second pin on the right
- **3V3** on the first pin on the left

You would then:
raga
- Add a solder bridge on **L1 – 5V** (left, first pin)
- Add a solder bridge on **L2 – GND** (left, second pin)
- Add a solder bridge on **R1 – 3V3** (right, first pin)

This simple solder configuration adapts the power routing of the module to your specific board.

#### Summary

With the **Luciferin Module for the Official PCB**, you can:

- Use a wide variety of ESP-based boards
- Upgrade to newer ESP generations without redesigning the PCB
- Configure GPIOs via firmware
- Configure power and ground routing via simple hardware solder bridges

This modular approach ensures **maximum flexibility**, **long-term support**, and **freedom of choice** when building or upgrading your Luciferin setup.

## Ethernet Support

<img width="700" src="https://www.dpsoftware.org/pcb_eth.jpg">

The **Luciferin Ethernet Module for the Official PCB** allows you to add **Ethernet connectivity** even to boards that do not natively support it, effectively bringing Ethernet support to the official Luciferin PCB.

#### Requirements

To enable Ethernet, you only need:

- **Luciferin Ethernet Module for the Official PCB**
- **ESP32 (or newer)**
- **W5500 Lite Ethernet module**

#### Configuration

Ethernet configuration is quick and straightforward.

Simply access the **Luciferin web interface**, enable Ethernet by checking the dedicated option, and assign the correct GPIOs for:

- **MISO**
- **MOSI**
- **SCLK**
- **CS**

Once configured, the device is ready to operate over Ethernet.

## Luciferin Case
This is a case for the Official Printed Circuit Board for Luciferin.

<img align="center" width="900" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/luciferin_case_4_photos.png?raw=true">

The case can be used in WiFi or USB installations and supports the regular ESP8266 and the Tiny Pico upgrade board for ESP32 variants.

The case comes in two variants:
- Desktop version (DV; without mounting flaps)
- Regular version (incl. mounting flaps for horizontal mounting)
  The lid is universal and fits on both variants.

Print the lid upside down with a support blocker at the logo to get a clean nice looking logo.

Print details:
- Material: PLA
- Infill: 20%
- Layer height: 0.2mm
- Supports: Yes

[@pbl0m (Patrick Blom)](https://github.com/patrick-blom) is the designer and the author of this wonderful case, all credits belongs to him.  
The case can be downloaded on [Thingverse](https://www.thingiverse.com/thing:5220580) or [Thangs](https://thangs.com/pbl0m/Luciferin%2520Case-51051).

If you have some doubts or questions, feel free to join the community on  
[![Discord](https://img.shields.io/discord/747247942074892328.svg?label=LUCIFERIN&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://discord.gg/aXf9jeN)  
It is better ask twice than go wrong, if you like the project please cast a star here on GitHub.

This PCB and/or electronic kit is provided for educational and hobby use only. It is not a certified commercial product and is not intended for use in safety-critical or industrial applications.

By "printing" this item, you acknowledge that:
The final assembly and use are your sole responsibility.
The author is not liable for any damage resulting from improper use, assembly errors, or misuse.
This kit does not comply with CE/FCC/EMC/RoHS certifications as a finished product.
Always use proper precautions and tools when working with electronic components.
If you are unsure about any aspect of assembly or usage, please consult a qualified technician.