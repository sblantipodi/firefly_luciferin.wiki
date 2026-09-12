**Firefly Luciferin** has a complete Linux support.  
Install packages come in two flavours, **RPM** and **DEB**, but you can also get it sandboxed on Flathub and Snap Store.  

Due to dependencies, using sandboxed versions like Flatpak or Snap is recommended on Linux.

The supported architectures are `x86-64` and `ARM64`.

![Linux UI](https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/linux_ui.png?raw=true)

**Install via RPM:**
```
rpm -Uvh FireflyLuciferinLinux.rpm
```

**Install via DEB:**
```
dpkg -i FireflyLuciferinLinux.deb
```

Once installed you can find the executable binary in:
/opt/FireflyLuciferin/bin

**Install via Flathub:**

<a href='https://flathub.org/apps/org.dpsoftware.FireflyLuciferin'><img width='196' alt='Download on Flathub' src='data/img/flathub-badge-en.svg'/></a>

**Install via Snap Store:**

<a href='https://snapcraft.io/fireflyluciferin'><img width='196' alt='Download on Snap Store' src='data/img/snap-badge.svg'/></a>

NOTE: Arch Linux [AUR package](https://aur.archlinux.org/packages/firefly-luciferin-git) is built from official sources but it's not an official supported package.

---

## How to configure Luciferin autostart

If you are a Gnome user, you can start `Luciferin` after login / boot with a few clicks. The simplest way to run programs on startup is to use
the gnome-tweaks tool.

<img width="700" src="data/img/gnome-tweaks.png">

You can simply install it using apt with the following command:

```
~ » sudo apt install gnome-tweaks 
```

- Configure `Luciferin` and ensure to enable `Turn LED ON`

<img width="400" src="data/img/autostart-capture.png">

- Start gnome-tweaks and navigate to `Startup Applications`
- Click the large "+"-Button and search for `Firefly Luciferin`

<img width="700" src="data/img/gnome-tweaks-autostart.png">

- Click add and close gnome-tweaks

On the next login / boot `Luciferin` will start automatically

<sub>(Thanks to @patrick-blom for this Wiki page)</sub>

---

## Firewall
If you are using the full firmware, Luciferin uses various ports for devices auto discovery.  
If Firefly Luciferin does not find your Glow Worm device, you may need to open this ports on your Firewall:
- 4210
- 5001
- 5002
- 5003

---

## Audio features
Audio features require audio capture. Be sure to select the correct audio device for recording in your audio mixer.

---

## Wayland support and Hardware Acceleration

If you use Wayland you must use the `PIPEWIREXDG` capture method.

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/linuxpipelines.jpg?raw=true">

The capture pipeline can run in two modes:

- **CPU (XIMAGESRC/PIPEWIRESRC):** all scaling and format conversion happens on the CPU, in system memory. This is the most portable mode, working on any hardware with no special requirements, at the cost of higher CPU load.

- **GPU (PIPEWIRESRC with OpenGL NVIDIA, AMD or Intel acceleration):** the frame is uploaded to GPU memory and all operations (scale, convert) happen directly there, in DMA (Direct Memory Access), without round tripping through system RAM between stages. This drastically reduces CPU load and improves efficiency, especially at higher resolutions/framerates but requires a GPU.

In short: CPU = universal compatibility, GPU = efficiency via DMA processing on the graphics card.

**If you have properly installed and fully working GPU drivers, you should prefer the GPU‑specific accelerated backend for your graphics card.**  
If you experience issues, switch to the generic OpenGL backend.  
If none of the GPU paths work, fall back to the CPU‑compatible version, which offers the highest level of reliability across all hardware.  

---

## NVIDIA CUDA optimizations

If you are using an `NVIDIA GPU` you can use the CUDA-specific pipeline implemented in the `XIMAGESRC (NVIDIA)` and `PIPEWIREXDG (NVIDIA)` capture methods.  
If you want to use NVIDIA CUDA you need to have a capable GPU and you need [additional libs from GStreamer](https://gstreamer.freedesktop.org/documentation/installing/on-linux.html?gi-language=c).

You need to install the [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda/toolkit) before proceeding. Flatpak version bundles the required CUDA libraries.

---

## AMD and Intel optimizations

If you are using an `AMD or Intel GPU/iGPU` you can use the `PIPEWIREXDG (AMD/INTEL)` capture methods.

You may need additionl libs for example:  
`sudo apt install --reinstall intel-media-va-driver libigdgmm12 libva2 libva-drm2 vainfo` for Intel or  
`sudo apt install --reinstall mesa-va-drivers libva2 libva-drm2 vainfo` for AMD
---

## OpenGL optimizations

If the other optimizations specific to your GPU don't work, you can try the OpenGL optimization instead.

## Native Tray Icon

Luciferin supports modern libraries for tray icons by creating a binding to them.  
Most Linux distributions bundle `libayatana-appindicator3` or `libappindicator3` libraries.  
If Luciferin detects either of these libraries, it automatically enables the tray icon feature.

![Linux UI](https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/libayatana_appindicator.png?raw=true)

---

## Native Notifications

Luciferin supports modern libraries for notifications by creating a binding to them.  
If your distribution bundles `libnotify`, Luciferin automatically enables non intrusive notifications.

![Linux UI](https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/libnotify.png?raw=true)
