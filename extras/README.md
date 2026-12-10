# Emerald Case extras

These files are optional local enhancements. Emerald Case works fully without them.

- `omarchy theme install <repository URL>` clones this folder but never applies anything in it.
- A marketplace install by name (`omarchy theme install emerald-case`) does not download it at all.

Everything below is opt-in, with a matching way to undo it.

| File | What it does |
| --- | --- |
| `starship.toml` | Emerald Case Starship prompt |
| `blerc` | ble.sh command-line highlighting |
| `sync-apps.sh` | Re-applies the theme and syncs Zed through Omazed |
| `APPS.md` | Notes on Chromium-family browsers, Zed, Neovim and Foot |

## Where the files are

The commands below read the extras from `EXTRAS`. Set it once per shell:

```bash
# Installed from the repository URL: Omarchy keeps the clone here.
EXTRAS=~/.config/omarchy/themes/emerald-case/extras

# Installed from the marketplace, or not installed: clone the repository first.
# git clone https://github.com/JorgeAntonio/omarchy-emerald-case-theme ~/src/emerald-case
# EXTRAS=~/src/emerald-case/extras
```

## Starship prompt

`starship.toml` adds an Emerald Case prompt with:

- teal paths;
- bright emerald repository roots;
- cool cyan Git branches;
- semantic Git status colors;
- an emerald core + chevron prompt;
- a red failure state;
- no redundant clean-state checkmark.

Starship reads `~/.config/starship.toml`, which Omarchy sets up for you. Install the Emerald Case prompt, keeping a timestamped copy of your current one. Existing backups are never overwritten, and running it again does not back up the Emerald Case prompt itself:

```bash
mkdir -p ~/.config
if [ -f ~/.config/starship.toml ] && ! cmp -s ~/.config/starship.toml "$EXTRAS/starship.toml"; then
  cp -n ~/.config/starship.toml ~/.config/starship.toml.emerald-case-backup-$(date +%Y%m%d-%H%M%S)
fi
cp "$EXTRAS/starship.toml" ~/.config/starship.toml
exec bash
```

Rollback:

```bash
# Restore your most recent backup, if the install made one…
latest=$(ls -t ~/.config/starship.toml.emerald-case-backup-* 2>/dev/null | head -n 1)
if [ -n "$latest" ]; then
  cp "$latest" ~/.config/starship.toml
else
  # …otherwise go back to Omarchy's default prompt.
  cp "${OMARCHY_PATH:-/usr/share/omarchy}/config/starship.toml" ~/.config/starship.toml
fi
exec bash
```

## ble.sh command highlighting

`blerc` colors the command line while you type:

- external commands such as `git` → bright emerald;
- shell builtins → cool cyan;
- aliases → teal;
- options such as `--short` → cyan;
- quoted strings → amber;
- directories → steel-blue;
- executable paths → emerald;
- comments → muted gray-green;
- invalid arguments → urgent red.

It needs [ble.sh](https://github.com/akinomyoga/ble.sh) to already be installed and loaded by your shell. It adds one `source` line to `~/.blerc` (created if missing) instead of replacing your configuration, and running it twice does not add the line again.

Install:

```bash
mkdir -p ~/.config/emerald-case
cp "$EXTRAS/blerc" ~/.config/emerald-case/blerc
grep -qxF 'source ~/.config/emerald-case/blerc' ~/.blerc 2>/dev/null || \
  echo 'source ~/.config/emerald-case/blerc' >> ~/.blerc
exec bash
```

Remove:

```bash
[ -f ~/.blerc ] && sed -i '\|^source ~/.config/emerald-case/blerc$|d' ~/.blerc
rm -f ~/.config/emerald-case/blerc
exec bash
```

## App sync helper

`sync-apps.sh` is a convenience wrapper. It runs `omarchy theme set emerald-case` and, if Omazed is installed, `omazed sync` so Zed picks up the palette. It changes no files of its own and makes no network requests.

```bash
bash "$EXTRAS/sync-apps.sh"
```

The theme registry reports this file as `NON_THEME_PAYLOAD`. That is expected: scripts stay in the repository, and marketplace installs never download them.
