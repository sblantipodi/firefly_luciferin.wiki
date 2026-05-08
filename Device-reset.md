It may happen that your **Glow Worm Luciferin** device stops responding because your WiFi or MQTT password has changed and it can no longer connect to the network.

If this happens, you can **reset your device and set a new password** using one of the following methods:

---

### 1) Using USB and Web Installer

- Plug the ESP into your computer with a USB cable.
- Reinstall the firmware using the  
[![Web Installer](https://img.shields.io/website/https/sblantipodi.github.io/glow_worm_luciferin.svg?label=Web%20Installer&down_color=red&down_message=offline&up_color=4bc51d&up_message=online&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAAIAAAACACAMAAAD04JH5AAAAD1BMVEUAAAD%2F%2F%2F%2F%2F%2F%2F%2F%2FVyL%2F%2F%2F8bK2t7AAAAA3RSTlMAARYXuUDOAAAAhklEQVR42u3WyQ2AMAwEQAz9lxxCCRCuONHse2XPy3JsS98EAAAAAAAAQDpAfLywAgAADAuoJ716dw4AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAMAwgLcCAACQH%2FB3AAAAAAAAAPoDWovrxYdjBwAAmA7QerAKAADANICnD0sBAADIDjgAPijZuQgZskEAAAAASUVORK5CYII%3D)](https://sblantipodi.github.io/glow_worm_luciferin)

---

### 2) Provision directly from Firefly Luciferin

- Plug the ESP into your computer with a USB cable.
- Provision the firmware directly from [**Firefly Luciferin**](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access#provision-directly-from-firefly-luciferin).

---

### 3) Using the ESP WiFi Access Point (no USB required)

If your ESP is far from your PC and you cannot connect a USB cable:

1. Power off the ESP device.
2. Luciferin will attempt to connect to the old network using the old password for **3 minutes**.
   - After 3 minutes, if the connection fails, the LEDs will **turn red for 3 minutes**.
   - LEDs will stay on for 3 minutes, then turn off if no action is taken.
3. Reboot the ESP **three times**. On each reboot, the LEDs will light up in a different color: **Red, Green, Blue, Orange**.
4. When the LEDs turn **orange**, Luciferin will start a **WiFi access point**.
5. Connect your PC or phone to the **Luciferin WiFi network**.
6. Open a browser and navigate to: [http://192.168.4.1](http://192.168.4.1)
7. You can now **reset your Luciferin device with new settings**.

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/web_installer/7_webinstaller.png?raw=true">
