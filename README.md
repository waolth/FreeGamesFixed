# MoreGames / FreeGames (Geode v6.1.0 Fork)

> **Unofficial fork** updated for **Geode v6.1.0** and **Geometry Dash 2.2091** by **[waolth](https://github.com/waolth)**.
>
> All credit for the original mod goes to **BitZ** ([iArtie/FreeGames](https://github.com/iArtie/FreeGames)).

Play Geometry Dash Meltdown, World, and SubZero levels directly inside the full game.

## What's Changed in This Fork

- Full migration from **Geode v4.1.2 (GD 2.2074)** to **Geode v6.1.0 (GD 2.2091)**.
- Updated to C++23, `asp::fs::Path`, `std::string`, non-templated `geode::Popup`, `NineSlice`, and the 2.2091 `PlayLayer::scene` signature.
- Replaced the removed `MenuLayer::onMoreGames` hook with a dedicated More Games button on `MenuLayer`.
- Added universal macOS (`arm64` + `x86_64`) support alongside Windows and Android.

## Compatibility

- **Geometry Dash**: `2.2091`
- **Geode**: `v6.1.0`
- **Supported Platforms**: Windows, macOS (Apple Silicon & Intel), Android (32-bit & 64-bit) *(iOS unavailable: `LevelTools::getLevel` is missing from Geode 6.1.0 iOS bindings)*

## Installation (All Platforms)

The single `waolth.moregames.geode` file in [Releases](https://github.com/waolth/FreeGames-2.2091/releases/latest) contains binaries for all supported platforms.

Before installing on any platform:
1. Make sure you have **Geometry Dash 2.2091** and **Geode v6.1.0+** installed.
2. Download `waolth.moregames.geode` from the [Releases](https://github.com/waolth/FreeGames-2.2091/releases/latest) page.
3. Remove any older `bitz.moregames.geode` from your Geode `mods` folder to avoid duplicate hooks or conflicts.

### Windows
1. Copy `waolth.moregames.geode` into your Geode mods folder:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Geometry Dash\geode\mods\
   ```
2. Launch (or restart) Geometry Dash.

### macOS (Apple Silicon & Intel)
1. Open Geode in-game and click **Open Mods Folder** (or open `~/Library/Application Support/Steam/steamapps/common/Geometry Dash/Geometry Dash.app/Contents/geode/mods/`).
2. Drop `waolth.moregames.geode` into that folder and restart Geometry Dash.

### Android (32-bit & 64-bit)
1. Open the Geode Launcher, go to **Installed -> Install from File**, and select `waolth.moregames.geode` (or copy it into `Android/media/com.geode.launcher/game/geode/mods/`).
2. Restart Geometry Dash.

## Building from Source

Make sure you have the [Geode CLI](https://docs.geode-sdk.org/getting-started/geode-cli/) and **Geode SDK v6.1.0** installed, then run:

```bash
geode build
```

## Issues

For bugs related to this fork, please open an issue on [waolth/FreeGames-2.2091/issues](https://github.com/waolth/FreeGames-2.2091/issues).

## Credits

- **Original Author**: **BitZ** - [iArtie/FreeGames](https://github.com/iArtie/FreeGames)
- **Geode v6.1.0 / GD 2.2091 Fork Maintainer**: **[waolth](https://github.com/waolth)**
- Built with the [Geode SDK](https://geode-sdk.org/)
