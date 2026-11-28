# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.3] - 2026-11-28

### Fixed

- The evolved Pokémon stayed a white silhouette at the end of the animation on iPhone and iPad.

## [1.0.2] - 2026-11-28

### Fixed

- The site is online on Vercel. The 1.0.1 release failed to deploy.

## [1.0.1] - 2026-11-24

### Added

- The site is online on Vercel, deployed from each release.

## [1.0.0] - 2026-11-24

### Added

- Trade evolutions for generations I to V: Red, Blue, Yellow, Gold, Silver, Crystal, Ruby, Sapphire,
  Emerald, FireRed, LeafGreen, Diamond, Pearl, Platinum, HeartGold, SoulSilver, Black, White, Black 2
  and White 2.
- Party and PC box Pokémon, with held item requirements, the Everstone, nickname, ability, stats, HP
  and Pokédex updates.
- Checks before editing (checksums, encryption round trip, party stats) and after editing (checksums,
  no changes outside the evolved Pokémon and the Pokédex).
- Raw `.sav` and `.dsv` files, DeSmuME footers and emulator clock bytes.
- Step-by-step help for exporting and importing saves with Delta.

[Unreleased]: https://github.com/paolospoto/tradeback/compare/v1.0.3...HEAD
[1.0.3]: https://github.com/paolospoto/tradeback/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/paolospoto/tradeback/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/paolospoto/tradeback/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/paolospoto/tradeback/releases/tag/v1.0.0
