# Media provenance

Emerald Case is distributed publicly as an Omarchy theme. This file records where every image in the repository comes from.

## Release artwork policy

Wallpapers included in the public repository should:

- be original or AI-assisted artwork created specifically for Emerald Case;
- avoid official HBO/DC/Warner Bros. logos and title treatments;
- avoid character likenesses and copied production stills;
- avoid reproducing distinctive franchise props as the primary subject;
- carry the rural cosmic-noir direction through lighting, composition, color, weather, roads, fields and environmental storytelling.

## Wallpapers (`backgrounds/`)

| File | Size | Source |
| --- | --- | --- |
| `01-rural-sky.png` | 1672×941 | Generated for this project with OpenAI image generation under the author's direction |
| `02-lonely-road.png` | 1672×941 | Same |
| `03-investigation-ring.png` | 1672×941 | Same |
| `04-dashboard-ring.png` | 1672×941 | Same |

The wallpapers keep their embedded C2PA content credentials, which identify them as AI-generated; keep them when re-encoding. They contain no location data or personal metadata.

## Preview (`preview.png`)

A real 2560×1440 screenshot of Emerald Case running on Omarchy 4.6.1, captured with `grim`. To match what a marketplace install delivers, it was taken with a theme folder that held only `colors.toml`, the wallpapers, `preview.png`, `README.md` and `LICENSE`: no `shell.*.toml`, no `chromium.theme`, no extras, and Omarchy's default Starship prompt. It shows Neovim with an original Lua sample and Foot printing the ANSI palette over `02-lonely-road.png`. No hostname, username, Git history, branch names or personal windows are in view. It is not a mockup. Omarchy's theme picker and the theme registry both show this file, so a replacement must also be a real screenshot of the theme.

## Documentation artwork (`docs/assets/`)

Used only by the README and the GitHub social preview. None of these files are installed with the theme.

| File | How it was made |
| --- | --- |
| `banner.jpg` | Crop of `02-lonely-road.png` with the Emerald Case wordmark set in Noto Serif Light and JetBrains Mono |
| `social-preview.jpg` | 1280×640 version of the banner for GitHub's social preview |
| `palette.svg` | Generated from the values in `colors.toml` |
| `wallpapers/*.jpg` | 800 px wide thumbnails of the files in `backgrounds/` |
| `screenshots/*` | Real `grim` captures of the full theme (URL install) on Omarchy 4.6.1, resized or cropped, otherwise unedited. The terminal capture uses `extras/starship.toml` |

Noto Serif and JetBrains Mono are licensed under the SIL Open Font License; the wordmark is rendered to pixels and no font files are redistributed.

## License

Emerald Case uses two licenses:

- **MIT** ([`LICENSE`](LICENSE)) covers the theme configuration, source code, scripts and documentation.
- **CC BY 4.0** ([`ARTWORK-CC-BY-4.0.txt`](ARTWORK-CC-BY-4.0.txt), [official page](https://creativecommons.org/licenses/by/4.0/)) covers the wallpapers in `backgrounds/`, `preview.png`, the screenshots and the images in `docs/assets/`, to the extent they are protected by copyright.

Attribution: **Jorge Antonio Del Aguila — Emerald Case (2026)**.

### AI-generated wallpapers

The four wallpapers were generated with OpenAI image generation (ChatGPT) specifically for Emerald Case, under the creative direction of Jorge Antonio Del Aguila. Their embedded C2PA content credentials stay in the files and must not be stripped.

AI-generated images may not be protected by copyright in every jurisdiction. No exclusive rights are claimed in any element that is not protected; CC BY 4.0 applies only to the extent rights exist.

### Not covered

Neither license extends to third-party trademarks, logos, names, icons, typefaces, user-interface elements or software. That includes the Omarchy, Hyprland and Neovim interfaces and the application icons visible in screenshots, the fonts used in the banner, and any franchise referenced in the README.

Marketplace installs include `LICENSE` and `README.md` but not `ARTWORK-CC-BY-4.0.txt`. `LICENSE` keeps only the standard MIT text, so that GitHub and the theme registry keep recognizing it as MIT. The README's License section therefore carries the artwork notice, the attribution and the official CC BY 4.0 link.

## Checklist for new images

Before adding or replacing an image, check:

- dimensions and file size (the registry warns above 8 MB per wallpaper and 25 MB in total);
- how it crops on 16:9 and 16:10 displays;
- metadata and privacy;
- whether it can be redistributed;
- how well it matches the active palette.
