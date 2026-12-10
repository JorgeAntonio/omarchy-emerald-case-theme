# Changelog

Notable changes to Emerald Case. The Omarchy marketplace follows this repository's default branch, so every change merged to `main` reaches the catalog at its next refresh.

## Unreleased

### Changed

- Replaced `preview.png` with a new real screenshot on Omarchy 4.6.1 that shows the terminal, editor and prompt alongside the wallpaper.
- Added a gallery of real screenshots of the menu, app launcher, wallpaper picker and terminal palette.
- Rewrote the README in English for the marketplace launch: banner, palette sheet, wallpaper gallery, install and compatibility notes, and a clear distinction between the registry entry and a public marketplace listing.
- Documented which files a marketplace install receives, and how the theme falls back to colors generated from `colors.toml` when the shell overrides are not installed.
- Documented the optional extras, including `sync-apps.sh`, as opt-in and outside the theme pipeline.
- Updated `MEDIA.md` with actual wallpaper dimensions and the provenance of the documentation artwork.

### Removed

- `scrim` and `scrim-alpha` from `shell.image-picker.toml`. Omarchy's image picker does not read them, so this changes nothing on screen.

## Registry release — 2026-10-03

- Accepted into the Omarchy Theme Registry as `emerald-case` ([omacom/omarchy-theme-registry#87](https://github.com/omacom/omarchy-theme-registry/pull/87)).
- Native `colors.toml` palette, four wallpapers, real-desktop `preview.png`.
- Shell surface overrides for the bar, launcher, menu, notifications, popups, tooltip, controls, lock screen, polkit dialogs and image picker.
- Chromium-family browser tint.
- Optional extras: Starship prompt, ble.sh highlighting, app sync helper.
