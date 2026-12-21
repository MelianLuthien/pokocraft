<div align="center">

# PokoCraft

**Craft anything in Pokopia without spending materials,<br>and, if you want, without having them at all.**

[![Latest release](https://img.shields.io/github/v/release/MelianLuthien/pokocraft?style=flat-square&color=f2a30f)](https://github.com/MelianLuthien/pokocraft/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/MelianLuthien/pokocraft/total?style=flat-square&color=3a3fb5)](https://github.com/MelianLuthien/pokocraft/releases)
![Pokopia 3.0.0 and 2.0.1](https://img.shields.io/badge/Pokopia-3.0.0%20%7C%202.0.1-5aa02c?style=flat-square)
![Windows, Linux and Android](https://img.shields.io/badge/Windows%20%7C%20Linux%20%7C%20Android-555555?style=flat-square)
[![MITNC-1.0 licence](https://img.shields.io/badge/licence-MITNC--1.0-777777?style=flat-square)](LICENSE)

[**Download**](https://github.com/MelianLuthien/pokocraft/releases/latest) ·
[Install guide](docs/INSTALL.md) ·
[Changelog](CHANGELOG.md) ·
[Build from source](docs/BUILD.md)

<img src="docs/images/craft-without-materials.webp" alt="Crafting a Berry basket in Pokopia while four of its five berries are missing, ending with the message: You made 1 berry basket!" width="800">

<sub>A Berry basket crafted with four of its five berries missing.</sub>

</div>

## What it changes

With PokoCraft, a craft **never uses up materials**. One setting decides whether
you need to own them:

| Bypass Requirements | What happens |
|---|---|
| **On** (default) | Crafting ignores whether you have the materials. The quantity selector goes up to 99 per craft. |
| **Off** | The game checks your bag before crafting, as it normally would. |

PokoCraft changes crafting only. It does not add items to your bag, touch your
storage or edit recipe data, so recipes still list their usual ingredients.

## Install

You need **Recompia 0.25.4 or later** with **Modtopia**, and **Pokopia 3.0.0**
(build `24b7f2793553d9d274609fdd0db4b90f`) or **2.0.1** (build
`76a489f3bd3642fa5e18bd83d32c98ba`). One package covers **Windows x64, Linux x64
and arm64 (including Steam Deck) and Android arm64**. **Only the Windows build
has been tested**; reports from the other platforms are welcome in
[Issues](https://github.com/MelianLuthien/pokocraft/issues).

1. Download `pokocraft-1.1.0.pkmod` from the [latest release](https://github.com/MelianLuthien/pokocraft/releases/latest).
2. Copy it into Recompia's `mods` folder.
3. Press **Set up** in Recompia's launcher once, so it builds the hooks into the game, then start the game and set **Bypass Requirements** in the mod's settings.

No RomFS patch and no `pkp.ini` change are needed. The
[full guide](docs/INSTALL.md) covers checking the download's SHA-256,
uninstalling and troubleshooting.

## Good to know

> [!IMPORTANT]
> **PokoCraft is a cheat**, and says so (`tags = ["cheat"]` in `mod.toml`).
> Modtopia keeps shared achievements off while it is enabled.

- **Single-player only.** It runs on your machine, does not connect to the
  internet and does not touch online or shared features.
- **Game builds 3.0.0 and 2.0.1.** A game update moves the hook addresses and
  needs a new release.
- **Construction and building costs** are not covered yet.
- **The Expansion Pass (DLC)** should work in theory, because the mod changes
  the game's crafting code rather than recipe data. This has **not been tested**
  with the DLC.
- **No game files** are included, copied or patched by the mod.

## Licence

The code and documentation are under the
[MIT + No Claude licence (MITNC-1.0)](LICENSE): MIT-style terms for everyone
except Anthropic. It is source-available, not an OSI-approved open source
licence. Releases up to and including 1.1.0 were published under the MIT
licence and stay available under it.

The clip in `docs/images` shows Pokémon Pokopia. The game and its artwork
belong to their respective owners and are **not** covered by this licence.
This is an unofficial fan project, not affiliated with or endorsed by Nintendo
or The Pokémon Company.
