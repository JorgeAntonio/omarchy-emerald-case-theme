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

## Starship prompt

`starship.toml` adds an Emerald Case prompt with:

- teal paths;
- bright emerald repository roots;
- cool cyan Git branches;
- semantic Git status colors;
- an emerald core + chevron prompt;
- a red failure state;
- no redundant clean-state checkmark.

To try it safely:

```bash
cp ~/.config/starship.toml ~/.config/starship.toml.backup
cp extras/starship.toml ~/.config/starship.toml
exec bash
```

Rollback:

```bash
mv ~/.config/starship.toml.backup ~/.config/starship.toml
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

It is designed to be sourced from your existing `~/.blerc` instead of replacing it.

Install:

```bash
mkdir -p ~/.config/emerald-case
cp extras/blerc ~/.config/emerald-case/blerc
grep -qxF 'source ~/.config/emerald-case/blerc' ~/.blerc 2>/dev/null || \
  echo 'source ~/.config/emerald-case/blerc' >> ~/.blerc
exec bash
```

Remove:

```bash
sed -i '\|source ~/.config/emerald-case/blerc|d' ~/.blerc
rm -f ~/.config/emerald-case/blerc
exec bash
```

## App sync helper

`sync-apps.sh` is a convenience wrapper. It runs `omarchy theme set emerald-case` and, if Omazed is installed, `omazed sync` so Zed picks up the palette. It changes no files of its own and makes no network requests.

If you installed the theme from the repository URL, Omarchy keeps the clone in `~/.config/omarchy/themes/emerald-case`:

```bash
bash ~/.config/omarchy/themes/emerald-case/extras/sync-apps.sh
```

The theme registry reports this file as `NON_THEME_PAYLOAD`. That is expected: scripts stay in the repository, and marketplace installs never download them.
