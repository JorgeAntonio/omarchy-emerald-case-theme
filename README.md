<h1 align="center">
  <img src="https://raw.githubusercontent.com/JorgeAntonio/omarchy-emerald-case-theme/main/docs/assets/banner.jpg" alt="Emerald Case" width="100%">
</h1>

<p align="center">
  <a href="https://github.com/omacom/omarchy-theme-registry/pull/87"><img src="https://img.shields.io/badge/Omarchy_Theme_Registry-listed-2fe07b?labelColor=0d110e&style=flat-square" alt="Listed in the Omarchy Theme Registry"></a>
</p>

**Emerald Case** is a dark theme for [Omarchy](https://omarchy.org) built around rural cosmic noir: black skies, empty roads, weathered surfaces, dusty earth tones, and a single restrained emerald light.

Most of the desktop stays charcoal, near-black, and desaturated gray-green. Emerald is kept for the things that deserve attention (focus, selection, active states, success) so it reads as light cutting through darkness rather than a neon wash.

![Emerald Case running on Omarchy](preview.png)

<sub>Real 2560×1440 screenshot on Omarchy 4.6.1 with only the files a marketplace install receives: <code>colors.toml</code> and the wallpapers. There are no shell overrides or extras, and the prompt is Omarchy's default Starship.</sub>

## Highlights

- **Native palette.** A complete `colors.toml` from which Omarchy generates the terminal, Hyprland, editor, browser and other app colors.
- **Emerald focus, not emerald everything.** Gradient active borders (`#2fe07b → #12633d`), with accent color reserved for state.
- **A livelier terminal.** The ANSI palette is more colorful than the shell surfaces: steel-teal directories, emerald executables, cyan links, amber warnings, muted red errors.
- **Tuned shell surfaces.** Hand-tuned overrides for the top bar, launcher, menus, notifications, popups, tooltips, controls, lock screen, authentication dialogs and image picker.
- **Four original wallpapers** in the same rural cosmic-noir world.

## Screenshots

Every image below is an unedited capture of Emerald Case running on Omarchy 4.6.1, scaled down for the page. They show the full theme as installed from the repository URL, so they include extras that a marketplace install does not have; each caption names them.

| | |
| --- | --- |
| ![Omarchy menu](https://raw.githubusercontent.com/JorgeAntonio/omarchy-emerald-case-theme/main/docs/assets/screenshots/menu.jpg) | ![App launcher](https://raw.githubusercontent.com/JorgeAntonio/omarchy-emerald-case-theme/main/docs/assets/screenshots/launcher.jpg) |
| **Omarchy menu** · uses `shell.menu.toml` | **App launcher** · uses `shell.launcher.toml` |
| ![Wallpaper picker](https://raw.githubusercontent.com/JorgeAntonio/omarchy-emerald-case-theme/main/docs/assets/screenshots/wallpaper-picker.jpg) | ![Terminal palette](https://raw.githubusercontent.com/JorgeAntonio/omarchy-emerald-case-theme/main/docs/assets/screenshots/terminal.png) |
| **Wallpaper picker** · uses `shell.image-picker.toml` | **Foot** with the optional Starship prompt from `extras/starship.toml` |

## Palette

![Emerald Case palette](https://raw.githubusercontent.com/JorgeAntonio/omarchy-emerald-case-theme/main/docs/assets/palette.svg)

| Role | Key | Hex |
| --- | --- | --- |
| Background | `background` | `#0d110e` |
| Dark background | `dark_background` | `#090c0a` |
| Deepest background | `darker_background` | `#050706` |
| Raised surface | `lighter_background` | `#161d18` |
| Selection | `selection` | `#193827` |
| Foreground | `foreground` | `#c9d2cc` |
| Muted | `muted` | `#5d6b62` |
| Accent | `accent` | `#2fe07b` |
| Bright emerald | `bright_green` | `#49f397` |
| Cyan · links | `cyan` | `#55a89b` |
| Lantern teal · directories | `blue` | `#4f8f83` |
| Amber · warnings | `yellow` | `#d2ad5d` |
| Red · errors | `red` | `#cf666b` |

The full set of 25 keys lives in [`colors.toml`](colors.toml). Every foreground and ANSI color clears a 4.5:1 contrast ratio against `background`; only `muted` and `brown`, which are meant for secondary text, sit lower.

## Wallpapers

| | |
| --- | --- |
| ![Rural Sky](https://raw.githubusercontent.com/JorgeAntonio/omarchy-emerald-case-theme/main/docs/assets/wallpapers/01-rural-sky.jpg) | ![Lonely Road](https://raw.githubusercontent.com/JorgeAntonio/omarchy-emerald-case-theme/main/docs/assets/wallpapers/02-lonely-road.jpg) |
| **01 · Rural Sky** | **02 · Lonely Road** |
| ![Investigation](https://raw.githubusercontent.com/JorgeAntonio/omarchy-emerald-case-theme/main/docs/assets/wallpapers/03-investigation-ring.jpg) | ![Dashboard](https://raw.githubusercontent.com/JorgeAntonio/omarchy-emerald-case-theme/main/docs/assets/wallpapers/04-dashboard-ring.jpg) |
| **03 · Investigation** | **04 · Dashboard** |

Full-resolution files are in [`backgrounds/`](backgrounds). They are 1672×941 PNGs: sharp on 1080p displays, softer when scaled up to 1440p or 4K. Provenance is documented in [MEDIA.md](https://github.com/JorgeAntonio/omarchy-emerald-case-theme/blob/main/MEDIA.md).

## Install

Install from the GitHub repository:

```bash
omarchy theme install https://github.com/JorgeAntonio/omarchy-emerald-case-theme
```

Then pick **Emerald Case** in Omarchy's theme picker, or apply it directly:

```bash
omarchy theme set emerald-case
```

Installing from the repository URL clones the whole theme, including the shell overrides and the Chromium tint. This is the only install method in Omarchy 4.6.1.

### Omarchy Theme Registry and marketplace

Emerald Case was accepted into the official [Omarchy Theme Registry](https://github.com/omacom/omarchy-theme-registry) as `emerald-case` ([submission](https://github.com/omacom/omarchy-theme-registry/issues/86), [merged entry](https://github.com/omacom/omarchy-theme-registry/pull/87)). Being in the registry means the theme passed its automated checks and is part of the catalog the Omarchy marketplace is built from. It does not, on its own, mean that a public marketplace listing exists yet. This README will link to the listing once it does.

Installing by name (`omarchy theme install emerald-case`) requires an Omarchy release with marketplace support. Omarchy 4.6.1 accepts repository URLs only. According to the registry's documentation, a marketplace install checks out only the files every theme shares: `colors.toml`, `backgrounds/`, `preview.png`, `README.md` and `LICENSE`. In that case the tuned `shell.*.toml` surfaces and `chromium.theme` are not installed, and Omarchy generates those colors from `colors.toml` instead. The palette, wallpapers, borders and accent all carry over; the hand-tuned shell details do not. To get the full theme, install from the repository URL above.

## Compatibility

- **Omarchy 4.x.** The shell overrides use Omarchy's `shell.<section>.toml` format, which merges each file into the generated `shell.toml`. Every key was checked against the shell template that ships with Omarchy 4.6.1.
- **Dark mode only.** `colors.toml` declares `mode = "dark"`.
- **No scripts are required.** The theme is configuration and images only. Nothing runs at install time or when you switch themes.

### What the theme ships

| File | Purpose | Installed from URL | Installed from marketplace |
| --- | --- | --- | --- |
| `colors.toml` | Palette that every app's colors are generated from | Yes | Yes |
| `backgrounds/*.png` | Four wallpapers | Yes | Yes |
| `preview.png` | Theme picker and marketplace preview | Yes | Yes |
| `shell.*.toml` | Bar, launcher, menu, notification, popup, tooltip, controls, lock, polkit, image picker and border tuning | Yes | No: generated from `colors.toml` |
| `chromium.theme` | Deep charcoal-green tint for Chromium, Brave and Chrome | Yes | No: generated from `colors.toml` |
| `extras/` | Optional add-ons, applied by hand | Cloned, never applied | No |
| `LICENSE` | Standard MIT text for configuration, code, scripts and docs | Yes | Yes |
| `ARTWORK-CC-BY-4.0.txt` | Full CC BY 4.0 text for the artwork | Yes | No: this README carries the artwork notice and the official link |

## Optional extras

The [`extras/`](https://github.com/JorgeAntonio/omarchy-emerald-case-theme/tree/main/extras) folder holds opt-in add-ons that live outside Omarchy's theme pipeline. None of them is needed for the theme to work, and none is applied automatically.

- **Starship prompt** (`extras/starship.toml`): teal paths, emerald repository roots, semantic Git colors.
- **ble.sh highlighting** (`extras/blerc`): command-line syntax colors that match the palette.
- **App sync helper** (`extras/sync-apps.sh`): re-applies the theme and syncs Zed through Omazed when it is installed. The registry flags it as `NON_THEME_PAYLOAD`, which is expected: it stays in the repository, and marketplace installs never download it.

Setup and removal steps are in [extras/README.md](https://github.com/JorgeAntonio/omarchy-emerald-case-theme/blob/main/extras/README.md). Notes on Zed, Neovim, Foot and Chromium-family browsers are in [extras/APPS.md](https://github.com/JorgeAntonio/omarchy-emerald-case-theme/blob/main/extras/APPS.md).

## Inspiration and disclaimer

The atmosphere is inspired by grounded, small-town detective noir in the spirit of *Lanterns*. The palette and artwork are original. Emerald Case is an unofficial fan-made project and is not affiliated with or endorsed by HBO, DC Studios, Warner Bros. Discovery, or Omarchy.

## Contributing and issues

Found a color that looks off, or a surface the theme does not cover? [Open an issue](https://github.com/JorgeAntonio/omarchy-emerald-case-theme/issues/new/choose). Please include your Omarchy version, how you installed the theme (repository URL or marketplace) and a screenshot. Pull requests are welcome; please keep the restrained emerald direction described above.

## License

Emerald Case uses two licenses:

| What | License |
| --- | --- |
| Theme configuration, source code, scripts and documentation | [MIT](LICENSE) |
| Wallpapers, `preview.png`, screenshots and the images in `docs/assets/`, to the extent they are protected by copyright | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ([full text](https://github.com/JorgeAntonio/omarchy-emerald-case-theme/blob/main/ARTWORK-CC-BY-4.0.txt)) |

Attribution for the artwork: **Jorge Antonio Del Aguila — Emerald Case (2026)**.

The wallpapers were generated with OpenAI image generation (ChatGPT) specifically for Emerald Case, under the creative direction of Jorge Antonio Del Aguila, and keep their C2PA content credentials. No exclusive rights are claimed in elements that are not protected by copyright. Third-party trademarks, logos, icons, typefaces and interface elements, including those visible in screenshots, are covered by neither license. `LICENSE` holds only the standard MIT text so that GitHub and the theme registry recognize it; this README, which every install includes, carries the artwork notice. Provenance details are in [MEDIA.md](https://github.com/JorgeAntonio/omarchy-emerald-case-theme/blob/main/MEDIA.md), and changes are tracked in [CHANGELOG.md](https://github.com/JorgeAntonio/omarchy-emerald-case-theme/blob/main/CHANGELOG.md).
