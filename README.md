<p align="center">
  <img src="https://pokeauto-website-206.pages.dev/assets/pokeauto-emblem.png" alt="PokeAuto" width="180">
</p>

<h1 align="center">PokeAuto</h1>

<p align="center">
  <strong>Live Pokémon team overlays for OBS and Twitch.</strong><br>
  A lightweight Windows companion that reads your game and turns your party into a stream-ready overlay and viewer experience.
</p>

<p align="center">
  <a href="https://pokeauto-website-206.pages.dev/">Official Website</a> •
  <a href="https://github.com/abugyi08-rgb/PokeAuto/releases/latest">Download Latest Release</a> •
  <a href="https://pokeauto-website-206.pages.dev/getting-started.html">Getting Started</a> •
  <a href="https://pokeauto-website-206.pages.dev/support.html">Support</a>
</p>

<p align="center">
  <img src="https://pokeauto-website-206.pages.dev/assets/screenshots/config.png" alt="PokeAuto config screen" width="900">
</p>

## What is PokeAuto?

PokeAuto is a Windows companion app for Pokémon streamers. It connects to your emulator session, tracks your party, and powers a clean OBS browser-source overlay with optional Twitch integration.

Built for streamers who want a polished, viewer-friendly setup without hand-updating team graphics.

## Features

- **Live party overlay** — show your current Pokémon team in OBS with a browser source.
- **Automatic updates** — party changes are reflected as your run progresses.
- **Simple local setup** — run the companion on Windows, add the overlay URL to OBS, and go live.
- **Twitch integration** — pair your own Twitch account for the PokeAuto viewer/extension experience.
- **Portable or installer** — choose a standard Windows install or a no-install portable ZIP.
- **Privacy-minded** — PokeAuto does not distribute ROMs, save files, or personal account data.

## Supported Games

PokeAuto 2.0.6 is currently tested with:

| Game | Adapter | Status |
|---|---|---|
| Pokémon Modern Emerald 3.0 | mGBA Lua Bridge | Tested |
| Pokémon Royal Sapphire v1.6 | Pokélink | Tested |

See the full compatibility notes on the [Supported Games page](https://pokeauto-website-206.pages.dev/supported-games.html).

## Screenshots

<p align="center">
  <img src="https://pokeauto-website-206.pages.dev/assets/screenshots/viewer.png" alt="PokeAuto viewer preview" width="420">
  <img src="https://pokeauto-website-206.pages.dev/assets/screenshots/team.png" alt="PokeAuto team preview" width="420">
</p>

<p align="center">
  <img src="https://pokeauto-website-206.pages.dev/assets/screenshots/overlay-neon.png" alt="PokeAuto overlay preview" width="900">
</p>

## Download

**Latest release:** [PokeAuto v2.0.6](https://github.com/abugyi08-rgb/PokeAuto/releases/tag/v2.0.6)

| Package | Best for | Download |
|---|---|---|
| Windows Installer | Most users | [PokeAuto-Setup-2.0.6.exe](https://github.com/abugyi08-rgb/PokeAuto/releases/download/v2.0.6/PokeAuto-Setup-2.0.6.exe) |
| Portable ZIP | No-install / separate test folder | [PokeAuto-Portable-2.0.6.zip](https://github.com/abugyi08-rgb/PokeAuto/releases/download/v2.0.6/PokeAuto-Portable-2.0.6.zip) |
| Checksums | Verify your download | [SHA256SUMS.txt](https://github.com/abugyi08-rgb/PokeAuto/releases/download/v2.0.6/SHA256SUMS.txt) |

### Verify checksums (PowerShell)

```powershell
Get-FileHash .\PokeAuto-Setup-2.0.6.exe -Algorithm SHA256
Get-FileHash .\PokeAuto-Portable-2.0.6.zip -Algorithm SHA256
```

Expected SHA256:
- `PokeAuto-Setup-2.0.6.exe`: `559667a40c7ab8bf15a7a1345ed49a15e187548c6fe48192653ac7d678f9c3e4`
- `PokeAuto-Portable-2.0.6.zip`: `266cd6e6196a33f8865fc2fb7c31c4ec8ab1a90a85de967f06eb4a8214d604cb`

## Installation

### Installer (recommended)
1. Download `PokeAuto-Setup-2.0.6.exe` from the [latest release](https://github.com/abugyi08-rgb/PokeAuto/releases/latest).
2. Verify the SHA256 checksum (optional but recommended).
3. Run the installer and launch **PokeAuto Companion**.
4. Follow the [Getting Started guide](https://pokeauto-website-206.pages.dev/getting-started.html) to connect your game and add the overlay to OBS.

### Portable
1. Download `PokeAuto-Portable-2.0.6.zip`.
2. Extract it to a folder you control.
3. Run `PokeAuto.exe`.
4. Follow the [Getting Started guide](https://pokeauto-website-206.pages.dev/getting-started.html).

> **Upgrading from an older v1 build:** PokeAuto 2.0.6 intentionally does not restore legacy v1 Twitch sessions. After updating, sign in with Twitch again.

## Support

- [Getting Started](https://pokeauto-website-206.pages.dev/getting-started.html)
- [FAQ](https://pokeauto-website-206.pages.dev/faq.html)
- [Support page](https://pokeauto-website-206.pages.dev/support.html)
- [GitHub Releases](https://github.com/abugyi08-rgb/PokeAuto/releases)

## Safety & privacy

- Official downloads are published on the [GitHub Releases](https://github.com/abugyi08-rgb/PokeAuto/releases) page.
- PokeAuto does not distribute ROMs or save files.
- Do not download PokeAuto from unofficial mirrors.

## Not affiliated

PokeAuto is an independent fan project and is not affiliated with, endorsed by, or sponsored by Nintendo, Game Freak, The Pokémon Company, or Twitch.

## License

Source and release materials in this repository are provided for the PokeAuto project. Pokémon and related names are trademarks of their respective owners.
