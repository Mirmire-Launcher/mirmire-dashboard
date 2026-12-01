<p align="center"><img src="logo.png" width="160" height="160" alt="Mirmire Dashboard"></p>

# Mirmire Dashboard

A light dashboard and home screen for Android: your homelab at a glance, in widgets. Think Homarr, on a phone, a
tablet on the wall, or a TV box.

It's the widget board from [Mirmire](https://github.com/Mirmire-Launcher/mirmire) on its own, without the games.

<p align="center"><a href="https://github.com/Mirmire-Launcher/mirmire-dashboard/releases/latest"><b>⬇️ Download the latest APK</b></a></p>

![A tablet dashboard: Sky Clock with Tokyo's weather, Uptime Kuma with one monitor down and two up, the Vitals device monitor, and links to Jellyfin, Home Assistant, Pi-hole and Plex with each one's own icon](screenshots/board.jpg)

| On a phone | One tap from the plugin catalog |
|:-:|:-:|
| <img src="screenshots/phone.jpg" width="360" alt="The same board on a phone held upright, two widgets wide"> | <img src="screenshots/catalog.jpg" width="360" alt="The plugin catalog's Home server plugins: Ad blocker, Home Assistant, Jellyfin, NAS, OpenWrt, Plex and Tailscale"> |

## Download

Get the latest APK from [Releases](https://github.com/Mirmire-Launcher/mirmire-dashboard/releases/latest) and
install it. Android 8.0 or newer. Android may ask you to allow installs from your browser or file manager the first
time.

**Updating:** install the newer APK over the one you have; your widgets, plugins and settings stay. It installs beside
[Mirmire](https://github.com/Mirmire-Launcher/mirmire) and doesn't share data with it.

## Getting started

1. Open **Mirmire Dashboard**. It starts with a clock and a weather widget: tap the weather to choose your city.
2. Press the **settings** button, then **Browse plugins**, and pick a widget for one of your services. It shows what
   the plugin can do before it installs, then puts it on the board. Select the new widget to connect it to your server.
3. **Long-press** any widget to edit the board: drag widgets to move them, drag their edges to resize them, select one
   for its options, or press **Add widget**.
4. To make it your home screen, open **Settings › Use as the home screen** and choose Mirmire Dashboard. The **apps**
   button in the top bar lists every app on the device.

For Home Assistant widgets, connect once in **Settings › Home Assistant** with your server's address and a
long-lived access token (in Home Assistant: your profile › Security).

## What it does

- **Widgets from the Mirmire plugin catalog**, installed in a tap: Uptime Kuma, Pi-hole and AdGuard Home, Jellyfin,
  Plex, OpenWrt, NAS, Tailscale, Home Assistant, a device monitor (Vitals) and more. Each one asks only for what it
  needs, and reaches your servers on the local network, including ones with a certificate they made themselves.
- **Built-in widgets**: a clock, the weather (Open-Meteo, no account or location permission) and service links that
  open your apps in the browser, each with the icon the service itself shows in a browser tab.
- **Android widgets** from the apps on your device.
- **Pages** you swipe through, or that turn by themselves on a wall tablet. Drag widgets to move them, drag their
  edges to resize them.
- **Home Assistant**: connect once; plugins use the connection without ever seeing your token.
- **A home screen**: choose it as your home app and the app drawer is a tap away.
- Light and dark themes, an accent color, keep the screen on, and saving the board to a file.

## Screenshots

| Long-press to edit | Every app, for a home screen |
|:-:|:-:|
| ![Edit mode: each widget with a remove button and resize handles, and Add widget and Done below](screenshots/edit.jpg) | ![The app drawer: a search field above every app on the device](screenshots/apps.jpg) |

| Mirmire's First Light colors, or your own |
|:-:|
| <img src="screenshots/settings.jpg" width="800" alt="Settings: Dark, Light or Auto, seven accent colors, and pages side by side"> |

## Writing a widget

Widgets are small web pages with a `plugin.json`, the same as Mirmire's: see
[Make plugins](https://github.com/Mirmire-Launcher/mirmire/blob/main/docs/PLUGINS.md) and the
[plugin catalog](https://github.com/Mirmire-Launcher/mirmire-plugins). Plugins that only use `internet`, `system` or
`homeassistant` run in both apps; [Plugins in Mirmire Dashboard](https://github.com/Mirmire-Launcher/mirmire/blob/main/docs/PLUGINS.md#plugins-in-mirmire-dashboard)
has the details. Plugins that need Mirmire's game library (`library`, `achievements`, `ai`, `emulators`, `romm`) and
Big Picture styles are Mirmire only.

## Source

The app is built from the Mirmire source repository; this repository holds its releases.
