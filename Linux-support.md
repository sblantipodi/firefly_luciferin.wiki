**Firefly Luciferin** has a complete Linux support.
Install packages come in two flavours, **RPM** and **DEB**.  
`Firefly Luciferin` controls are accessed via tray icon, in recent releases `GNOME` removed this support, for this reason Linux version have an additional tab for controls.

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
```
/opt/FireflyLuciferin/bin
```
some distros requires the appropriate permissions on that folder.  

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

<sub>(Thanks to @patrick-blom for this Wiki page)</sup>

## Firewall
If you are using the full firmware, Luciferin uses various ports for devices auto discovery.
If Firefly Luciferin does not find your Glow Worm device, you may need to open this ports on your Firewall:
- 4210
- 5001
- 5002
- 5003

## Luciferin supports Wayland

If you use Wayland you must use the PIPEWIREXDG capture method,  
XIMAGESRC instead.

<img align="center" width="450" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/linuxpipelines.jpg?raw=true">  

## NVIDIA CUDA

If you are using an `NVIDIA GPU` you can use the CUDA specific pipeline implemented in the `XIMAGESRC (NVIDIA)` and `PIPEWIREXDG (NVIDIA)` capture methods.  
If you want to use NVIDIA CUDA you need to have a capable GPU and you need [additional libs from GStreamer](https://gstreamer.freedesktop.org/documentation/installing/on-linux.html?gi-language=c).

