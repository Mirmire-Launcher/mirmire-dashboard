<p align="center"><img src="logo.png" width="160" height="160" alt="Mirmire Dashboard"></p>

<h1 align="center">Mirmire Dashboard</h1>

<p align="center"><b>Your homelab at a glance, in widgets: a light dashboard and home screen for Android.</b><br>
Think Homarr, on a phone, a tablet on the wall, or a TV box.</p>

<p align="center">
  <a href="https://github.com/Mirmire-Launcher/mirmire-dashboard/releases/latest"><img src="https://img.shields.io/github/v/release/Mirmire-Launcher/mirmire-dashboard?label=latest&color=FFB84D&labelColor=0B1326" alt="Latest release"></a>
  <a href="https://github.com/Mirmire-Launcher/mirmire-dashboard/releases"><img src="https://img.shields.io/github/downloads/Mirmire-Launcher/mirmire-dashboard/total?color=FF795D&labelColor=0B1326" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?labelColor=0B1326&logo=android&logoColor=white" alt="Android 8.0 or later">
</p>

<p align="center">
  <a href="https://github.com/Mirmire-Launcher/mirmire-dashboard/releases/latest"><b>⬇ Download</b></a>
  &nbsp;·&nbsp;
  <a href="https://mirmire-launcher.github.io/mirmire/catalog.html"><b>🧩 Plugin catalog</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Mirmire-Launcher/mirmire/blob/main/docs/PLUGINS.md"><b>🛠 Make a widget</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Mirmire-Launcher/mirmire"><b>🎮 Mirmire</b></a>
</p>

![Mirmire Dashboard: Sky Clock with the weather, the Vitals device monitor, and Uptime Kuma with eight monitors all up](screenshots/board.jpg)

| Pi-hole and Jellyfin | Proxmox, a Synology NAS and the weather |
|:-:|:-:|
| ![Pi-hole's queries and blocked queries over the last 24 hours, beside Jellyfin with two streams playing](screenshots/media.jpg) | ![Proxmox with its guests and an hour of CPU and memory, above a NAS and the weather](screenshots/servers.jpg) |

It's the widget board from [Mirmire](https://github.com/Mirmire-Launcher/mirmire), the retro game launcher, as an app of its own, without the games.

## What it does

| | |
|---|---|
| 🧩 **Widgets from the Mirmire plugin catalog** | Installed in a tap. Each one asks only for what it needs, and you see that before it installs. |
| 🏠 **Your servers on your network** | Widgets reach your servers directly on the local network, including ones with a certificate they made themselves. Nothing goes through a cloud. |
| 🕒 **Built-in widgets** | A clock, the weather (Open-Meteo, no account or location permission) and service links that open your apps in the browser, each with the icon the service itself shows in a browser tab. |
| 📱 **Android widgets** | From the apps on your device, on the same board. |
| 📄 **Pages** | Swipe through them, or let them turn by themselves on a wall tablet. Drag widgets to move them, drag their edges to resize them. |
| 🏡 **Home Assistant** | Connect once; plugins use the connection without ever seeing your token. |
| 🚀 **A home screen** | Choose it as your home app and every app on the device is a tap away. |
| 🎨 **Yours** | Light and dark themes, an accent color, keep the screen on, and saving the board to a file. |

## Widgets you can install

<p align="center">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/uptime-kuma/icon.png" width="48" height="48" alt="Uptime Kuma">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/ad-blocker/icon.png" width="48" height="48" alt="Ad blocker">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/home-assistant/icon.png" width="48" height="48" alt="Home Assistant">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/jellyfin/icon.png" width="48" height="48" alt="Jellyfin">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/plex/icon.png" width="48" height="48" alt="Plex">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/nas/icon.png" width="48" height="48" alt="NAS">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/proxmox/icon.png" width="48" height="48" alt="Proxmox">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/arr/icon.png" width="48" height="48" alt="Sonarr and Radarr">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/tailscale/icon.png" width="48" height="48" alt="Tailscale">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/openwrt/icon.png" width="48" height="48" alt="OpenWrt">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/vitals/icon.png" width="48" height="48" alt="Vitals">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/steam/icon.png" width="48" height="48" alt="Steam">
  <img src="https://raw.githubusercontent.com/Mirmire-Launcher/mirmire-plugins/main/plugins/sky-clock/icon.png" width="48" height="48" alt="Sky Clock">
</p>

| Widget | What it shows |
|---|---|
| **[Uptime Kuma](https://github.com/Mirmire-Launcher/mirmire-plugins#uptime-kuma)** | What's up and what's down, each monitor's last checks as bars, its uptime and response time, updated live |
| **[Ad blocker](https://github.com/Mirmire-Launcher/mirmire-plugins#ad-blocker)** | Pi-hole or AdGuard Home: queries and blocked queries today, the last 24 hours, and a button to pause blocking |
| **[Home Assistant](https://github.com/Mirmire-Launcher/mirmire-plugins#home-assistant)** | The lights, sensors, locks, doors, climate and media you pick, with a press to switch them |
| **[Jellyfin](https://github.com/Mirmire-Launcher/mirmire-plugins#jellyfin)** and **[Plex](https://github.com/Mirmire-Launcher/mirmire-plugins#plex)** | Who's watching what, direct or transcoding, what was added last and how big the library is |
| **[NAS](https://github.com/Mirmire-Launcher/mirmire-plugins#nas)** | Synology or TrueNAS: processor, memory and how full it is, the network as a graph, each drive's health and temperature |
| **[Proxmox](https://github.com/Mirmire-Launcher/mirmire-plugins#proxmox)** | One node or a cluster: CPU, memory and storage, and every virtual machine and container |
| **[Sonarr and Radarr](https://github.com/Mirmire-Launcher/mirmire-plugins#sonarr--radarr)** | What's downloading and when it's done, what's coming up, Jellyseerr requests, what was added and what's missing, with Lidarr, Prowlarr, qBittorrent and SABnzbd too |
| **[Tailscale](https://github.com/Mirmire-Launcher/mirmire-plugins#tailscale)** | Your Tailscale or Headscale devices: which are online, when the others were last seen, and keys about to expire |
| **[OpenWrt](https://github.com/Mirmire-Launcher/mirmire-plugins#openwrt)** | Your router: download and upload right now, whether the internet is up, and every device connected |
| **[Vitals](https://github.com/Mirmire-Launcher/mirmire-plugins#vitals)** | A live monitor of the device itself in four styles: processor, graphics, memory, storage and temperatures |
| **[Steam](https://github.com/Mirmire-Launcher/mirmire-plugins#steam)** | Your Steam profile: your level, what you're playing, your games and the hours in them |
| **[Sky Clock](https://github.com/Mirmire-Launcher/mirmire-plugins#sky-clock)** | A clock over the sky outside, with the forecast for up to three cities |

Every size of every widget is shown in the [plugin catalog](https://github.com/Mirmire-Launcher/mirmire-plugins#readme).

| On a phone | A widget can fill a page | One tap from the catalog |
|:-:|:-:|:-:|
| <img src="screenshots/phone.jpg" width="260" alt="The same board on a phone held upright"> | <img src="screenshots/phone-adblock.jpg" width="260" alt="The Pi-hole widget filling a page on a phone, with its 24-hour graph"> | <img src="screenshots/catalog.jpg" width="260" alt="The plugin catalog's Home server plugins"> |

## Download

Get the latest APK from [Releases](https://github.com/Mirmire-Launcher/mirmire-dashboard/releases/latest) and install it. Android 8.0 or newer. Android may ask you to allow installs from your browser or file manager the first time.

**Updating:** install the newer APK over the one you have; your widgets, plugins and settings stay. It installs beside [Mirmire](https://github.com/Mirmire-Launcher/mirmire) and doesn't share data with it.

## Getting started

1. Open **Mirmire Dashboard**. It starts with a clock and a weather widget: tap the weather to choose your city.
2. Press the **settings** button, then **Browse plugins**, and pick a widget for one of your services. It shows what the plugin can do before it installs, then puts it on the board. Select the new widget to connect it to your server.
3. **Long-press** any widget to edit the board: drag widgets to move them, drag their edges to resize them, select one for its options, or press **Add widget**.
4. To make it your home screen, open **Settings › Use as the home screen** and choose Mirmire Dashboard. The **apps** button in the top bar lists every app on the device.

For Home Assistant widgets, connect once in **Settings › Home Assistant** with your server's address and a long-lived access token (in Home Assistant: your profile › Security).

| Long-press to edit | Every app, for a home screen |
|:-:|:-:|
| ![Edit mode: each widget with a remove button and resize handles, and Add widget and Done below](screenshots/edit.jpg) | ![The app drawer: a search field above every app on the device](screenshots/apps.jpg) |

| Mirmire's First Light colors, or your own |
|:-:|
| <img src="screenshots/settings.jpg" width="800" alt="Settings: Dark, Light or Auto, seven accent colors, and pages side by side"> |

## Dashboard or Mirmire?

| | Mirmire Dashboard | [Mirmire](https://github.com/Mirmire-Launcher/mirmire) |
|---|:-:|:-:|
| Widget board with pages | ✅ | ✅ |
| Home server, device and clock plugins | ✅ | ✅ |
| Can be the home app | ✅ | ✅ |
| Game library, emulators, save sync | | ✅ |
| Game plugins (RomM, Play Calendar, EmuHub…) and Big Picture styles | | ✅ |
| Size | Light | The whole launcher |

They install side by side and don't share data.

## Writing a widget

Widgets are small web pages with a `plugin.json`, the same as Mirmire's: see [Make plugins](https://github.com/Mirmire-Launcher/mirmire/blob/main/docs/PLUGINS.md) and the [plugin catalog](https://github.com/Mirmire-Launcher/mirmire-plugins). Plugins that only use `internet`, `system` or `homeassistant` run in both apps; [Plugins in Mirmire Dashboard](https://github.com/Mirmire-Launcher/mirmire/blob/main/docs/PLUGINS.md#plugins-in-mirmire-dashboard) has the details. Plugins that need Mirmire's game library (`library`, `achievements`, `ai`, `emulators`, `romm`) and Big Picture styles are Mirmire only.

## Source

The app is built from the Mirmire source repository; this repository holds its releases.
