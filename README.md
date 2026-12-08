<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset=".github/banner/banner-light.png" />
    <img src=".github/banner/banner-dark.png" />
  </picture>
</p>
<h1 align="center">
  <span>Aero10 / Aero10.1</span>
</h1>
<p align="center">
  <span align="center">A collection of custom themes that brings 'Windows Aero' appearance from various eras to the modern version of Windows</span>
</p>
<h3 align="center">
  <a href="#compatibility">Compatibility</a>
  <span>•</span>
  <a href="#Installation">Installation</a>
  <span>•</span>
  <a href="#credits">Credits</a>
</h3>

## Aero10.1

Aero10.1 themes are targeting to be work on **Windows 10/11** with Start menu and Taskbar theming support (requires Explorer7 or ExplorerEx-Vista as a shell)

### Aero10.1: Seven

A full port of Windows 7 theme.

<details>
<summary>Aero10.1: Seven screenshot</summary>
<img src=".github/screenshots/a10p1-seven.png" />
</details>

### Gray7

A full dark mode theme based on Windows 7 appearance 

<details>
<summary>Gray7 screenshot</summary>
<img src=".github/screenshots/gray7.png" />
</details>

### Aero10.1: Vista

A full port of Windows Vista theme.

<details>
<summary>Aero10.1: Vista screenshot</summary>
<img src=".github/screenshots/a10p1-vista.png" />
</details>

#### [Get the latest Aero10.1 themes in GitHub Releases](https://github.com/vaporvance/aero10/releases/)

## Aero10

Aero10 themes are targeting to be work on **Windows 10 Only**.

> [!WARNING]
> Do not expect any Aero10 update in the future except for critical update as my computer is not capable for Windows 10 anymore. Decided to upload it here just for archival purpose in case if DeviantArt goes wrong.

#### [Aero10 archive in GitHub Releases](https://github.com/vaporvance/aero10/releases/tag/a10-archive)

## Compatibility
**Aero10** is designed to be working on following Windows 10 version 

- Windows 10 version 1903-22H2

**Aero10.1** is designed to be working on following Windows 11 version

- Windows 10 version 1903-22H2
- Windows 11 version 22H2-26H2
  
<small>**Windows on ARM never been tested*</small>

## Installation

1. Patch your system to enable custom theme working **(Choose only one)** with 
    - [UltraUXThemePatcher](https://mhoefs.eu/software_uxtheme.php?lang=en)
    - [SecureUxTheme](https://github.com/namazso/SecureUxTheme)
    - [UXTheme hook](https://windhawk.net/mods/uxtheme-hook) Windhawk mod
2. Extract the downloaded zip and place the contents in C:\Windows\Resources\Themes
3. Apply the theme through Windows Settings > Personalization > Themes page

The theme should apply now, if the theme is not  working, check if your system have been patched correctly
### Things to do after applying the theme
<details ><summary>Windows Vista-styled theme setup</summary>

4. Enable Aero glass and Windows Vista title bar button style by installing [OpenGlass](https://github.com/ALTaleX531/OpenGlass) or [OpenGlass fork with frame highlights](https://github.com/Win10to7/OpenGlass-10to7/releases) and a Windows Vista preset
5. Install [Windhawk](https://windhawk.net) with these following mods
    - <b>You need to read every mod's readme carefully to get it installed correctly, not just click install</b>
    - (Windows 10 only) Aerexplorer. Need further tweaks in mod settings. Windows 11 user see below
    - Eradicate Immersive Menu
    - UIFILE Override
    - Windows 7/8.x Alt+Tab Loader
    - Other mods can be installed depend on your needs
6. Taskbar and Start Menu
    - StartIsBack++ or StartAllBack (paid)
    - [Explorer7](https://github.com/world-windows-federation/explorer7) for taskbar
    - RetroBar + OpenShell with your preferred theme
7. Restart Windows Explorer once to prevent any error
</details>
<details ><summary>Windows 7-styled theme setup</summary>

4. Enable Aero glass and Windows 7 title bar button style by installing [OpenGlass](https://github.com/ALTaleX531/OpenGlass) or [OpenGlass fork with frame highlights](https://github.com/Win10to7/OpenGlass-10to7/releases) and a Windows 7 preset
5. Install [Windhawk](https://windhawk.net) with these following mods
    - <b>You need to read every mod's readme carefully to get it installed correctly, not just click install</b>
    - (Windows 10 only) Aerexplorer. Need further tweaks in mod settings. Windows 11 user see below
    - Eradicate Immersive Menu
    - UIFILE Override
    - Windows 7/8.x Alt+Tab Loader
    - Other mods can be installed depend on your needs
6. Taskbar and Start Menu
    - StartIsBack++ or StartAllBack (paid)
    - [Explorer7](https://github.com/world-windows-federation/explorer7)
    - RetroBar + OpenShell with your preferred theme
    - (Windows 11 only) [Windows 11 Taskbar Styler](https://windhawk.net/mods/windows-11-taskbar-styler) Windhawk mod with 'Windows 7' option in mod settings
7. Restart Windows Explorer once to prevent any error
</details>

<details><summary>Windows 8-styled theme setup</summary>

4. Enable Windows 8 title bar style by installing [OpenGlass](https://github.com/ALTaleX531/OpenGlass) or [OpenGlass fork with frame highlights](https://github.com/Win10to7/OpenGlass-10to7/releases) and a Windows 8 preset
5. Install [Windhawk](https://windhawk.net) with these following mods
    - <b>You need to read every mod's readme carefully to get it installed correctly, not just click install</b>
    - (Windows 10 only) Aerexplorer. Need further tweaks in mod settings. Windows 11 user see below
    - Eradicate Immersive Menu
    - UIFILE Override
    - Windows 7/8.x Alt+Tab Loader
    - Other mods can be installed depend on your needs
6. Taskbar and Start Menu
    - StartIsBack++ or StartAllBack (paid)
    - [Explorer7](https://github.com/world-windows-federation/explorer7) for taskbar
    - RetroBar + OpenShell with your preferred theme
7. Restart Windows Explorer once to prevent any error
</details>

### Windows 11-specific setup
<details ><summary>21H2-24H2 Command bar-styled setup</summary>

- To get Aerexplorer working, you need to replace explorerframe.dll with the one from build 21332 and use [this fork of Aerexplorer](ss)
</details>

<details ><summary>25H2++ Command bar-styled setup</summary>

- Replacing explorerframe.dll with 21332 one cause Explorer to crash. to prevent crashing, install "Legacy Search Bar" Windhawk mod before replacing explorerframe.

</details>


## Credits
<!--
- [sdasfasfasf](test) for a Windows 7 OpenGlass preset
- [sdasfasfasf](test) for a Windows 8 OpenGlass preset
- [sdasfasfasf](test) for a Windows Vista OpenGlass preset
- [sdasfasfasf](test) for an Aerexplorer fork for Windows 11  -->
- Microsoft for original themes, wallpapers from Windows Vista, Windows 7 and Windows 8/8.1
- [ojask](https://github.com/ojask) for Aero10: Vista Control Panel Sidebar idea
	
## Licensing
This project distributed under Creative Commons Attribution-NonCommercial-ShareAlike 4.0 License, See License tab for more information.

Windows Vista, Windows 7, Windows 8, Windows logo are trademarks/registered trademarks of Microsoft.

## In case if you want to buy me some coffee

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/vaporvance)