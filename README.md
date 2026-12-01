# Mirmire Dashboard

A light dashboard and home screen for Android: your homelab at a glance, in widgets. Think Homarr, on a phone, a
tablet on the wall, or a TV box.

It's the widget board from [Mirmire](https://github.com/Mirmire-Launcher/mirmire) on its own, without the games.

## Download

Get the latest APK from [Releases](https://github.com/Mirmire-Launcher/mirmire-dashboard/releases/latest) and
install it. Android 8.0 or newer.

## What it does

- **Widgets from the Mirmire plugin catalog**, installed in a tap: Uptime Kuma, Pi-hole and AdGuard Home, Jellyfin,
  Plex, OpenWrt, NAS, Tailscale, Home Assistant, a device monitor (Vitals) and more. Each one asks only for what it
  needs, and reaches your servers on the local network, including ones with a certificate they made themselves.
- **Built-in widgets**: a clock, the weather (Open-Meteo, no account or location permission) and service links that
  open your apps in the browser.
- **Android widgets** from the apps on your device.
- **Pages** you swipe through, or that turn by themselves on a wall tablet. Drag widgets to move them, drag their
  edges to resize them.
- **Home Assistant**: connect once; plugins use the connection without ever seeing your token.
- **A home screen**: choose it as your home app and the app drawer is a tap away.
- Light and dark themes, an accent color, keep the screen on, and saving the board to a file.

## Writing a widget

Widgets are small web pages with a `plugin.json`, the same as Mirmire's: see
[Creating plugins](https://github.com/Mirmire-Launcher/mirmire/blob/main/docs/PLUGINS.md) and the
[plugin catalog](https://github.com/Mirmire-Launcher/mirmire-plugins). Plugins that only use `internet`, `system` or
`homeassistant` run in both apps.

## Source

The app is built from the Mirmire source repository; this repository holds its releases.
