Firefly Luciferin supports **x86-64 and ARM64 Linux**, including Raspberry Pi with a 64-bit operating system. It can capture a Linux desktop or video from a USB capture card connected to an HDMI source.

## Choose an installation method

Choose the package that fits your Linux distribution and CPU architecture. Prefer Flatpak or Snap when available for your architecture. Both run Firefly in a sandbox and provide many of the libraries it needs through the package and its runtime. This reduces installation and startup errors caused by missing libraries or incompatible versions on the host.

<a href="https://flathub.org/apps/org.dpsoftware.FireflyLuciferin"><img width="150" alt="Download on Flathub" src="data/img/flathub-badge-en.svg"></a>   <a href="https://snapcraft.io/fireflyluciferin"><img width="150" alt="Download on Snap Store" src="data/img/snap-badge.svg"></a>

Use a [native DEB or RPM package](https://github.com/sblantipodi/firefly_luciferin/releases) if you prefer to install Firefly through your distribution's package manager. Your distribution supplies the system dependencies for these packages.

The Arch Linux [AUR package](https://aur.archlinux.org/packages/firefly-luciferin-git) is built from the official sources but is not an officially supported package.

## Desktop or browser control

Firefly automatically detects whether a desktop is available. With a desktop, you can use the **dedicated desktop interface** as well as the **web interface**. Without a desktop, use the web interface from another device.

On the host, open `http://localhost:8091`. From your phone or another computer on the same network, use the host's IP address, for example `http://192.168.1.50:8091`. Browser control requires the **Web / MCP server** setting to remain enabled.

![Firefly desktop interface on Linux](https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/linux_ui.png?raw=true)

For a Raspberry Pi with limited RAM, using an operating system without a desktop leaves more resources available for capture. A desktop can offer additional customization options when memory permits. See [Remote Access](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access) for browser controls.

## Wayland support and Hardware Acceleration

On Wayland, Firefly uses PipeWire and the desktop's screen sharing portal for desktop capture. **AUTO** selects the appropriate capture method; approve the screen sharing prompt if your desktop presents one.

Hardware acceleration reduces the CPU work needed to prepare frames for the LEDs. The available paths depend on your capture source, GPU, drivers, and installed media libraries. A CPU fallback is available when an accelerated path cannot be used.

<img width="450" alt="Linux capture backend selection" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/linuxpipelines.png?raw=true">

<!-- Replace with a current capture-method screenshot showing AUTO and the available GPU options. -->

Start with **AUTO**. If you need to troubleshoot or compare performance, select one of the available methods manually. Options include **NVIDIA GPU**, **AMD/NVIDIA HIP GPU**, **AMD/INTEL GPU**, **OpenGL GPU**, and **CPU only**; the list changes with the selected source and desktop session.

### NVIDIA CUDA optimizations

The **NVIDIA GPU** methods use CUDA acceleration for supported capture paths, including X11 desktop capture, Wayland capture, and USB video.

Use a compatible GPU and working NVIDIA drivers. Native installations may also need the CUDA runtime and suitable [GStreamer plugins](https://gstreamer.freedesktop.org/documentation/installing/on-linux.html?gi-language=c). The Flatpak package bundles CUDA libraries; compatible host drivers are still needed.

You may find useful to install the following libraries:  
`cuda-nvrtc-dev-13-3 cuda-cudart-dev-13-3` or newer

### AMD and Intel optimizations

The **AMD/INTEL GPU** methods accelerate supported Wayland and USB capture paths. Install the appropriate graphics drivers and video acceleration libraries for your distribution.

Where supported, **AMD/NVIDIA HIP GPU** provides an additional acceleration path. Leave selection on **AUTO** unless you need to choose a specific backend.

You may find it useful to install the following libraries:  
`mesa-va-drivers intel-media-va-driver-non-free gstreamer1.0-vaapi gstreamer1.0-plugins-base gstreamer1.0-plugins-good`

### OpenGL/Vulkan optimizations

**OpenGL GPU** is another option for supported Wayland and USB capture sources. If GPU methods do not work on your system, try **CPU only**.

You may find it useful to install the following libraries:  
`mesa-va-drivers mesa-vulkan-drivers gstreamer1.0-vaapi vainfo`

## How to configure Luciferin autostart

For a desktop setup, configure Firefly to start **after login** using your desktop's startup applications settings. On GNOME versions that provide this feature in **GNOME Tweaks**:

1. Install GNOME Tweaks if needed. On Debian based systems:

```bash
sudo apt install gnome-tweaks
```

<img width="700" alt="GNOME Tweaks" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/gnome-tweaks.png?raw=true">

2. Configure Firefly and enable **Turn LED ON** if you want lighting to start with the application.

<img width="400" alt="Enable lighting on startup" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/autostart-capture.png?raw=true?raw=true">

3. Open **Startup Applications**, click **+**, select **Firefly Luciferin**, and add it.

<img width="700" alt="Add Firefly to GNOME startup applications" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/gnome-tweaks-autostart.png?raw=true">

Firefly will start the next time you log in. Other desktops have their own startup application settings.

For HDMI capture on a host without a desktop, follow [Start Firefly as a user service](https://github.com/sblantipodi/firefly_luciferin/wiki/Start-without-a-desktop-(systemd)). This configures startup without requiring a graphical login.

<sub>Thanks to @patrick-blom for the original GNOME startup guide.</sub>

## Firewall

If controller discovery, streaming, or browser access does not work, check the host's firewall rules for the local network.

| Port | Protocol | Purpose |
| --- | --- | --- |
| 4210 | UDP | Send LED colors to the controller |
| 5001, 5002, 5003 | UDP | Device discovery and broadcasts |
| 8091 | TCP | Firefly web interface |
| 8092 | TCP | Live preview WebRTC signaling |
| 50000–50010 | UDP | Live preview WebRTC video and ICE connectivity checks |

For live preview access with UFW, allow the following incoming traffic on the PC running Firefly Luciferin. Replace `192.168.1.0/24` with your local subnet:

```bash
sudo ufw allow proto tcp from 192.168.1.0/24 to any port 8091:8092
sudo ufw allow proto udp from 192.168.1.0/24 to any port 50000:50010
```

The fixed UDP range requires a Firefly build that includes this change. Earlier builds use dynamically assigned WebRTC ports.

MQTT uses your broker's configured port and is only needed if you enable MQTT.

## Audio features

Music effects require audio capture. Select the correct recording source in your system's audio mixer. To react to audio playing on the host, select a suitable playback monitor or loopback source rather than a microphone.

## Native Tray Icon

Firefly automatically uses `libayatana-appindicator3` or `libappindicator3` when available. Your desktop environment must also support application indicators for the tray icon to appear.

![Firefly Linux tray integration](https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/libayatana_appindicator.png?raw=true)

## Native Notifications

When `libnotify` is available, Firefly uses the desktop's native notifications.

![Firefly Linux notifications](https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/libnotify.png?raw=true)