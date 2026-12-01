Install **Firefly Luciferin** on the PC or Raspberry Pi that captures the image, and **Glow Worm Luciferin** firmware on the controller connected to your LED strip.

For PC gaming, run Firefly directly on your gaming PC and capture its screen. For a TV, console, or TV stick, a Raspberry Pi can capture HDMI through a splitter and USB capture card, so you do not need a PC beside the TV. See [Quick start](https://github.com/sblantipodi/firefly_luciferin/wiki/Quick-start) for the connection diagrams.

## Firefly Luciferin application

Download the installer for your operating system and architecture from the [Firefly Luciferin releases](https://github.com/sblantipodi/firefly_luciferin/releases).

| System | Architecture | Installer |
| --- | --- | --- |
| Windows | x86-64 | `.exe` |
| Linux PC | x86-64 | `FireflyLuciferinLinux.deb` or `FireflyLuciferinLinux.rpm` |
| Raspberry Pi or another ARM Linux host | ARM64 | `FireflyLuciferinLinux_arm64.deb` or `FireflyLuciferinLinux_arm64.rpm` |

Choose **DEB** for Debian based distributions and **RPM** for distributions using RPM packages.  
ARM64 builds require a **64-bit operating system** and an ARM compatible device like the Raspberry Pi.

<img width="450" alt="Firefly Luciferin installer" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/setup.png?raw=true">

### Windows Package Manager

You can also install Firefly with:

```powershell
winget install luciferin
```

### Linux stores

Choose the package that fits your Linux distribution and CPU architecture. Prefer Flatpak or Snap when available for your architecture. Both run Firefly in a sandbox and provide many of the libraries it needs through the package and its runtime. This reduces installation and startup errors caused by missing libraries or incompatible versions on the host.

<a href="https://flathub.org/apps/org.dpsoftware.FireflyLuciferin"><img width="150" alt="Download on Flathub" src="data/img/flathub-badge-en.svg"></a>   <a href="https://snapcraft.io/fireflyluciferin"><img width="150" alt="Download on Snap Store" src="data/img/snap-badge.svg"></a>

Use a [native DEB or RPM package](https://github.com/sblantipodi/firefly_luciferin/releases) if you prefer to install Firefly through your distribution's package manager. Your distribution supplies the system dependencies for these packages.

The Arch Linux [AUR package](https://aur.archlinux.org/packages/firefly-luciferin-git) is built from the official sources but is not an officially supported package.

For installation commands, capture options, and desktop integration, see [Linux support](https://github.com/sblantipodi/firefly_luciferin/wiki/Linux-support).

### Raspberry Pi: with or without a desktop

Firefly automatically detects how to start:

- **With a desktop:** use the dedicated desktop interface or the web interface.
- **Without a desktop:** control Firefly through the web interface from your phone or another computer.

The web interface is available in both cases. If your Raspberry Pi has limited RAM, an installation without a desktop leaves more memory available for capture. With enough RAM, a desktop also gives you access to additional customization options through the dedicated interface.

There is no separate application version to choose for these two modes. See [Remote Access](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access) to connect from your browser.

## Glow Worm Luciferin Firmware

The controller needs Glow Worm firmware to receive colors from Firefly and drive the LED strip.

The Luciferin Web Installer  
[![Web Installer](https://img.shields.io/website/https/sblantipodi.github.io/glow_worm_luciferin.svg?label=Web%20Installer&down_color=red&down_message=offline&up_color=4bc51d&up_message=online&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAAIAAAACACAMAAAD04JH5AAAAD1BMVEUAAAD%2F%2F%2F%2F%2F%2F%2F%2F%2FVyL%2F%2F%2F8bK2t7AAAAA3RSTlMAARYXuUDOAAAAhklEQVR42u3WyQ2AMAwEQAz9lxxCCRCuONHse2XPy3JsS98EAAAAAAAAQDpAfLywAgAADAuoJ716dw4AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAMAwgLcCAACQH%2FB3AAAAAAAAAPoDWovrxYdjBwAAmA7QerAKAADANICnD0sBAADIDjgAPijZuQgZskEAAAAASUVORK5CYII%3D)](https://sblantipodi.github.io/glow_worm_luciferin)

provides a guided installation over USB. 

For manual flashing, download the binaries from [Glow Worm Luciferin releases](https://github.com/sblantipodi/glow_worm_luciferin/releases) and follow the [esptool guide](https://github.com/sblantipodi/firefly_luciferin/wiki/How-to-flash-Glow-Worm-Luciferin-firmware-via-esptool).

After installation, follow [Quick start](https://github.com/sblantipodi/firefly_luciferin/wiki/Quick-start) to configure capture and your LEDs, or [Remote Access](https://github.com/sblantipodi/firefly_luciferin/wiki/Remote-Access) to set up the controller's network connection.