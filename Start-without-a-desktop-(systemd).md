Run Firefly as a **user service** when you want HDMI capture to start on a Linux host without logging into a desktop. This suits a Raspberry Pi beside the TV, controlled through Firefly's web interface.  
For PC screen capture, use [desktop autostart](https://github.com/sblantipodi/firefly_luciferin/wiki/Linux-support#how-to-configure-luciferin-autostart) instead: capturing a desktop requires an active graphical session.

> NOTE: Headless mode requires FULL firmware.

## Choose an installation method

Choose the package that fits your Linux distribution and CPU architecture. Prefer Flatpak or Snap when available for your architecture. Both run Firefly in a sandbox and provide many of the libraries it needs through the package and its runtime. This reduces installation and startup errors caused by missing libraries or incompatible versions on the host.

<a href="https://flathub.org/apps/org.dpsoftware.FireflyLuciferin"><img width="150" alt="Download on Flathub" src="data/img/flathub-badge-en.svg"></a>   <a href="https://snapcraft.io/fireflyluciferin"><img width="150" alt="Download on Snap Store" src="data/img/snap-badge.svg"></a>

Use a [native DEB or RPM package](https://github.com/sblantipodi/firefly_luciferin/releases) if you prefer to install Firefly through your distribution's package manager. Your distribution supplies the system dependencies for these packages.

The Arch Linux [AUR package](https://aur.archlinux.org/packages/firefly-luciferin-git) is built from the official sources but is not an officially supported package.

## Install and first launch in headless mode

**Native DEB/RPM installation method**

Download the package for your architecture from [GitHub Releases](https://github.com/sblantipodi/firefly_luciferin/releases). Run the matching command from the download directory.

```bash
# Debian, Ubuntu and similar
sudo apt install ./FireflyLuciferinLinux.deb
```
```bash
# Fedora and similar
sudo dnf install ./FireflyLuciferinLinux.rpm
```

On ARM64 or Raspberry Pi, use `FireflyLuciferinLinux_arm64.deb` or `FireflyLuciferinLinux_arm64.rpm`.

```bash
# Once installed via DEB/RPM, start Firefly Luciferin
/opt/fireflyluciferin/bin/FireflyLuciferin
```

**Flatpak installation method**
```bash
# Install via Flatpak instllation method
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo;
flatpak install --user flathub org.dpsoftware.FireflyLuciferin;
```
```bash
# Once installed via Flatpak, start Firefly Luciferin
flatpak run org.dpsoftware.FireflyLuciferin
```

**Snap installation method**

```bash
# Install via Snap instllation method
sudo snap install fireflyluciferin
```
```bash
# Once installed via Snap, start Firefly Luciferin
snap run fireflyluciferin
```

Run these commands on the host without a desktop session. Firefly automatically enables headless mode when no desktop environment is detected; no extra option is required.

At first launch, Firefly creates the corresponding user service in `~/.config/systemd/user`. You do not need to write a `.service` file manually.

| Installation | Service name |
| --- | --- |
| Native DEB/RPM | `luciferin.service` |
| Flatpak | `luciferin_flatpak.service` |
| Snap | `luciferin_snap.service` |

Existing service files are preserved. The installation must allow Firefly to write to the host's user service directory.

Once Firefly has started and created the service, stop the manually launched instance with `Ctrl+C` before starting it through systemd.

## Start through systemd

Using systemd is recommended when you intend to run Luciferin in headless mode.

Reload the user service definitions, then start the service for your installation:

```bash
systemctl --user daemon-reload
systemctl --user start luciferin.service
```

In this and all subsequent `systemctl` and `journalctl` commands, replace `luciferin.service` with `luciferin_flatpak.service` for Flatpak or `luciferin_snap.service` for Snap.

Firefly automatically uses headless mode when started without a desktop. The service runs under your account and uses your Firefly configuration. It needs access to the USB capture device and any audio source you intend to use.

## Enable startup without login

Before enabling the service for boot, enable lingering **once** for the service user. This starts their service manager at boot and keeps it active after logout:

```bash
sudo loginctl enable-linger "$USER"
systemctl --user enable --now luciferin.service
```

Use the corresponding service name for Flatpak or Snap. `enable --now` enables startup at boot and starts the service immediately. If lingering is already enabled for this user, you do not need to enable it again.

## Control and inspect the service

```bash
systemctl --user status luciferin.service
journalctl --user -u luciferin.service -b
```

To stop or restart it:

```bash
systemctl --user stop luciferin.service
systemctl --user restart luciferin.service
```

From your phone or another computer on the same network, open `http://HOST_IP:8091`. If it does not open, check the service logs and the [firewall ports](https://github.com/sblantipodi/firefly_luciferin/wiki/Linux-support#firewall).

## Disable the service

```bash
systemctl --user disable --now luciferin.service
```

If no other user services need to run without login, you can also disable lingering:

```bash
sudo loginctl disable-linger "$USER"
```

