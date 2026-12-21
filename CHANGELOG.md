# Changelog

## Unreleased

- The licence is now [MITNC-1.0](LICENSE) (MIT-style terms for everyone except
  Anthropic). Releases up to and including 1.1.0 stay under MIT.

## 1.1.0

- Works with **Pokopia 3.0.0** (build `24b7f2793553d9d274609fdd0db4b90f`) as well
  as 2.0.1, on Recompia 0.25.4 and later. The hook addresses moved in 3.0.0, so
  this is a new release; the 2.0.1 ones stay in the package under the same hook
  names. After installing, press **Set up** in Recompia once.
- Adds **Linux arm64** and **Android arm64** builds, next to Windows x64 and
  Linux x64. Only the Windows build has been tested.
- The hook names are now shared between game versions (`cost_ok`,
  `has_materials`, `force_fill`, `force_qty`).
- No changes to how the mod behaves.
- The 3.0.0 addresses match the ones published in
  [LeinHeart's fork](https://github.com/LeinHeart/pokocraft); each was checked
  again against the 3.0.0 game code.

## 1.0.1

- Adds a Linux x64 build, for Recompia on Linux and Steam Deck.
- No changes to how the mod behaves.

## 1.0.0

First public release.

- Crafting never consumes materials.
- **Bypass Requirements** setting (default on): craft with an empty bag and pick
  any quantity up to 99. When off, the game checks your bag as usual.
- Nothing is added to the player's bag, and no game files are included.
