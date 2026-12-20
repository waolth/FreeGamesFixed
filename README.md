# MoreGames (FreeGames) (Geode v6.1.0 Fork)

> **Unofficial fork** updated for **Geode v6.1.0** and **Geometry Dash 2.2091** by **[waolth](https://github.com/waolth)**.
>
> All credit for the original mod goes to **BitZ** ([iArtie/FreeGames](https://github.com/iArtie/FreeGames)).

Brings all 3 playable Geometry Dash spinoffs (Meltdown, World, and SubZero) directly into Geometry Dash.

## What's Changed in This Fork

- Playable Geometry Dash Meltdown, World, and SubZero menus and levels.
- Full Geode v4 -> v5 -> v6 migration (`asp::fs`, C++23, `geode::Popup`, `NineSlice`, 2.2091 `PlayLayer::scene`).
- Adds a dedicated More Games button on `MenuLayer` since RobTop replaced the vanilla button in 2.2091.

## Compatibility

- **Geometry Dash**: `2.2091`
- **Geode**: `v6.1.0`
- **Prebuilt Release**: Windows (`waolth.moregames.geode`)

## Installation (Windows)

1. Make sure you have **Geometry Dash 2.2091** and **Geode v6.1.0** (or newer 6.x) installed.
2. Download `waolth.moregames.geode` from the [Releases](https://github.com/waolth/FreeGamesFixed/releases/latest) page.
3. Remove any older `bitz.moregames.geode` from your mods folder to avoid duplicate hooks or conflicts.
4. Copy `waolth.moregames.geode` into your Geode mods folder:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Geometry Dash\geode\mods\
   ```
5. Launch (or restart) Geometry Dash.

## Building from Source

Make sure you have the [Geode CLI](https://docs.geode-sdk.org/getting-started/geode-cli/) and **Geode SDK v6.1.0** installed, then run:

```bash
geode build
```

## Issues

For bugs related to this fork, please open an issue on [waolth/FreeGamesFixed/issues](https://github.com/waolth/FreeGamesFixed/issues).

## Credits

- **Original Author**: **BitZ** — [iArtie/FreeGames](https://github.com/iArtie/FreeGames)
- **Geode v6.1.0 / GD 2.2091 Fork Maintainer**: **[waolth](https://github.com/waolth)**
- Built with the [Geode SDK](https://geode-sdk.org/)
