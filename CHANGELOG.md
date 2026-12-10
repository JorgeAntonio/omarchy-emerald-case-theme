# Changelog

Notable changes to Emerald Case. The Omarchy marketplace follows this repository's default branch, so every change merged to `main` reaches the catalog at its next refresh.

## Unreleased

### Changed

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
