# Changelog

Notable changes to Emerald Case. The Omarchy marketplace follows this repository's default branch, so every change merged to `main` reaches the catalog at its next refresh.

## Unreleased

Nothing yet.

## [1.0.0](https://github.com/JorgeAntonio/omarchy-emerald-case-theme/releases/tag/v1.0.0) — 2026-12-10

First stable release.

### Added

- Dual licensing. MIT continues to cover the configuration, code, scripts and documentation. `ARTWORK-CC-BY-4.0.txt` adds CC BY 4.0 for the wallpapers and Emerald Case's own graphics, to the extent rights exist. Attribution: Jorge Antonio Del Aguila — Emerald Case (2026). The CC BY 4.0 text lives in `ARTWORK-CC-BY-4.0.txt`, deliberately not named `LICENSE-*`: GitHub treats any root file with "license" in its name as a second license and stops reporting MIT.
- `LICENSE` stays the unmodified MIT text, so GitHub and the theme registry keep detecting MIT. The README, which marketplace installs include, carries the artwork notice and the official CC BY 4.0 link.

### Changed

- The extras' Starship install now checks the source, writes and verifies a uniquely named backup before touching your prompt, never overwrites existing backups or leaves a bad one behind, aborts cleanly on failure, and does nothing if the prompt is already installed. Rollback verifies the restored file before restarting the shell.
- `README.md` and `MEDIA.md` explain the dual license, the use of OpenAI image generation, and what neither license covers.
- Replaced `preview.png` with a real Omarchy 4.6.1 screenshot taken with only the files a marketplace install receives: Neovim with sample code and a terminal showing the ANSI palette over *Lonely Road*.
- Added a gallery of real screenshots of the full theme, captioned with the overrides and extras each one uses.
- Made the extras' Starship and ble.sh instructions safe to repeat: timestamped backups that never overwrite existing ones, support for users without a previous Starship config, and clear paths.
- README: accessible H1 on the banner, absolute links for documentation that marketplace installs do not include, a note that installing by name needs an Omarchy release with marketplace support, and a clear statement of what the MIT License covers.
- Rewrote the README in English for the marketplace launch: banner, palette sheet, wallpaper gallery, install and compatibility notes, and a clear distinction between the registry entry and a public marketplace listing.
- Documented which files a marketplace install receives, and how the theme falls back to colors generated from `colors.toml` when the shell overrides are not installed.
- Documented the optional extras, including `sync-apps.sh`, as opt-in and outside the theme pipeline.
- Updated `MEDIA.md` with actual wallpaper dimensions and the provenance of the documentation artwork.

### Removed

- `scrim` and `scrim-alpha` from `shell.image-picker.toml`. Omarchy's image picker does not read them, so this changes nothing on screen.

## Registry release — 2026-12-10

- Submitted to the Omarchy Theme Registry on 2026-10-03 ([omacom/omarchy-theme-registry#86](https://github.com/omacom/omarchy-theme-registry/issues/86)).
- Accepted as `emerald-case`: the registry entry was merged on 2026-12-10 at 02:04 UTC, which is the evening of 2026-12-09 in Peru (UTC−5) ([omacom/omarchy-theme-registry#87](https://github.com/omacom/omarchy-theme-registry/pull/87)).
- Native `colors.toml` palette, four wallpapers, real-desktop `preview.png`.
- Shell surface overrides for the bar, launcher, menu, notifications, popups, tooltip, controls, lock screen, polkit dialogs and image picker.
- Chromium-family browser tint.
- Optional extras: Starship prompt, ble.sh highlighting, app sync helper.
