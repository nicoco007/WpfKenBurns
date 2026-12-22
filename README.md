# WpfKenBurns
[![Latest Release](https://img.shields.io/github/v/release/nicoco007/WpfKenBurns?style=flat-square)](https://github.com/nicoco007/WpfKenBurns/releases/latest)
[![Build Status](https://img.shields.io/github/actions/workflow/status/nicoco007/WpfKenBurns/build.yml?branch=main&style=flat-square)](https://github.com/nicoco007/WpfKenBurns/actions)
[![License](https://img.shields.io/github/license/nicoco007/WpfKenBurns?style=flat-square)](https://github.com/nicoco007/WpfKenBurns/blob/main/LICENSE)

A simple, no-nonsense image screensaver for Windows inspired by macOS's Ken Burns screensaver.

## Features
* Smooth panning, zooming, and crossfading between randomly ordered images
* Images from any number of folders, with or without their subfolders
* Adjustable timing, movement, zoom, and scaling quality
* Multi-monitor support, including high DPI and hotplugging

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/configuration-dark.png">
  <img src="docs/configuration-light.png" alt="Ken Burns screensaver configuration window" width="516">
</picture>

## Installing
Download the ZIP file from [the latest release](https://github.com/nicoco007/WpfKenBurns/releases/latest) and copy `Ken Burns.scr` into `C:\Windows\System32` to install it system-wide. You will need to install the [.NET Desktop Runtime 10](https://aka.ms/dotnet/10.0/windowsdesktop-runtime-win-x64.exe) if you do not already have it.

To enable and configure the screensaver, open the Settings app, navigate to _Personalization_ > _Lock Screen_, and select _Screen Saver_ in the additional settings section. In the Screen Saver Settings window that opens, choose "Ken Burns" from the drop-down list and press "Settings&hellip;" to configure the screensaver.
