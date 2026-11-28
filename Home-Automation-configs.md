## Home Assistant integration
<img align="right" width="100" height="100" src="https://avatars3.githubusercontent.com/u/13844975?s=200&v=4">

MQTT connects Luciferin to Home Assistant for lighting controls, profiles, effects, and status sensors.

Before discovery, enable Home Assistant's MQTT integration and configure **Firefly and Glow Worm FULL** to use the same reachable broker with matching device topics. MQTT is optional for normal UDP lighting, but required for this integration.

<img align="center" width="1000" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/ha_luciferin.jpg?raw=true">

Once `Firefly Luciferin` is up and running, please follow the steps below:
- `Settings` -> `Network tab` -> `MQTT discovery topic`
- Click the `✔` button

Entities will be automatically added to `Home Assistant` via MQTT Auto Discovery.  
You can customize the `MQTT discovery topic` or use the default one for `Home Assistant`.

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/ha_integration_auto.jpg?raw=true">  

As soon as you click the button, all entities will be available in `Home Assistant`. Open a dashboard and add them to it.  
Entity names contain the `Luciferin` keyword, making them easy to find.  
If you have more than one `Glow Worm Luciferin` device, the entity will contain the name of the MQTT topic the device is using.

The following names are examples; actual entity IDs depend on device topics, discovery, and any Home Assistant renaming. Controller entities describe Glow Worm, while capture, profiles, gamma, and LUT settings belong to Firefly and require it to be running.

| Entity                                   | Description                                                                                           |
|------------------------------------------|-------------------------------------------------------------------------------------------------------|
| `light.luciferin_switch`                 | Turn on/off light, change color and brightness.                                                       | 
| `select.luciferin_effect_selector`       | Choose your preferred effect.                                                                         |
| `select.luciferin_color_mode`            | Choose between RGB, RGBW, RGBW mixed (Brighter), RGBW (RGB only) mode.                                |
| `select.luciferin_aspect_ratio`          | Switch aspect ratio between Fullscreen, Pillarbox, Letterbox, Auto.                                   |
| `select.luciferin_gamma`                 | Choose the preferred gamma.                                                                           |
| `select.luciferin_frame_generation`      | Smoothing control for Frame generation.                                                               |
| `select.luciferin_smoothing_ema`         | Smoothing control for Exponential Moving Average (EMA).                                               |
| `select.luciferin_profiles`              | Choose the profile you want to use.                                                                   |
| `number.luciferin_white_temp`            | Choose white temperature.                                                                             |
| `button.luciferin_reboot_glow_worm`      | Reboot Glow Worm device.                                                                              |
| `sensor.luciferin_glow_worm_version`     | Glow Worm Luciferin version.                                                                          |
| `sensor.luciferin_number_of_leds`        | Number of LEDs in use on the Glow Worm Luciferin device.                                              |
| `sensor.luciferin_gpio`                  | GPIO in use on the Glow Worm Luciferin device.                                                        |
| `sensor.luciferin_wifi`                  | Glow Worm Luciferin WiFi signal strength.                                                             |
| `sensor.luciferin_adaptive_gamma`        | Current Adaptive Gamma.                                                                               |
| `sensor.luciferin_last_update_glow_worm` | Last time Glow Worm device was sighted. Useful to check if the device is alive.                       |
| `sensor.luciferin_firefly_producing`     | Firefly capture framerate, for PC screen or HDMI input (FPS).                                                     |
| `sensor.luciferin_firefly_consuming`     | Firefly Luciferin throughput, shows how fast Luciferin is sending data to the Glow Worm device (FPS). |
| `sensor.luciferin_glow_worm_consuming`   | Shows how fast Glow Worm Luciferin is processing the received data (FPS).                             |
| `sensor.luciferin_ldr`                   | Reading of the LDR from 0% to 100% (room brightness).                                                 |
| `switch.luciferin_bias_light`            | Start and stop PC screen or HDMI capture on Firefly Luciferin.                                               |

## Matter

Glow Worm Luciferin FULL currently supports Matter over Wi-Fi on **8MB devices**. It exposes the LED strip as a light with on/off, brightness, color, and color temperature controls. Matter works without an MQTT broker.

<p align="center">
  <img alt="Capture and LED controller frame rates" src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/matter.jpg">
</p>

Thanks to Matter over WiFi, Luciferin integrates with the major smart home ecosystems using a modern and standardized local protocol.

Control your lighting through Alexa, Google Home, Apple Home, Smarthings and others. 

### Get the Matter pairing code or QR code

1. Install a Matter-enabled firmware build and connect Glow Worm to Wi-Fi.
2. Open **Set settings** in the Glow Worm Web UI, or go to `http://<device-ip>/setsettings`.
3. Find **Matter pairing code**, below **MQTT server password**. The numeric code appears automatically when the device is ready to pair.
4. To scan a QR code, click the orange **Show QR code** button next to **Reset pairing**. The QR code is hidden by default. Click **Hide QR code** to close it.

<img width="400" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/matter_pairing.jpg?raw=true">

The Matter controls appear on firmware builds with Matter support. You can view the codes without the OTA password. The numeric code also appears in the board's native USB serial monitor under `Matter pairing code:`.

Glow Worm pairs over its existing Wi-Fi connection. Keep Glow Worm, your phone, and the Matter controller or hub on the same local network with IPv6 and mDNS available. If the pairing window closes before setup finishes, restart the unpaired device and reopen **Set settings**.

### Matter Pair with Home Assistant

1. Set up Home Assistant's [Matter integration](https://www.home-assistant.io/integrations/matter/).
2. In the Home Assistant Companion app, open **Settings → Connectivity → Matter → Add device** and choose **No. It's new**.
3. Scan the QR code displayed in the Glow Worm Web UI, or choose the manual setup option and enter the numeric code. Follow the app's instructions.

### Matter Pair with Google Home

This experimental firmware uses **Matter test attestation credentials** with **VID `0xFFF1`** and **PID `0x8000`**. The Google account used to pair the device must have access to a development integration with those IDs. See [Google's pairing restrictions](https://developers.home.google.com/matter/integration/pair#pairing-restrictions).

1. Open the [Google Home Developer Console](https://console.home.google.com/) with the Google account you use in Google Home. Create or open a developer project.
2. Add a **Matter** integration with device type **Light**. Select **Test VID `0xFFF1`** and enter **PID `0x8000`**. Avoid duplicate integrations with the same VID/PID in your projects.
3. Save the configuration and restart your Matter-compatible Google Home hub, such as a **Nest Audio**. See [Google's device setup guide](https://developers.home.google.com/codelabs/matter-device-virtual).
4. In Google Home, select the home containing that hub and add a **Matter device**. Scan the QR code from **Show QR code**, or choose **Use setup code** and enter the numeric code. If Glow Worm is already paired to a Matter controller, use the sharing flow below.

If Google Home keeps searching, check that the pairing window is open, IPv6 and mDNS work on the local network, and the hub is in the selected Google Home. See [Google's troubleshooting guide](https://developers.home.google.com/matter/troubleshooting).

### Matter Reset pairing

Click **Reset pairing** in the Glow Worm Web UI to remove **all Matter associations** and restart the device. If you set an OTA password, sign in as `admin` with that password to authorize the reset.

After the device reconnects, the page displays the newly generated numeric code. Click **Show QR code** to display the new QR code.

---

## Google Home integration via HA
Please configure [Google Home with Home Assistant](https://www.home-assistant.io/integrations/google_assistant),  
then adapt this example in your `configuration.yaml`, replacing the entity ID and room with your own:

```yaml
google_assistant:
  expose_by_default: false
  entity_config:
    light.glowworm:
      name: "glowworm"
      room: 'Roomname'
```
Be sure that your `ESP` is connected to WiFi/MQTT network, [quick guide here](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access).