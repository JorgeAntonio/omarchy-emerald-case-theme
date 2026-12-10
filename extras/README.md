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

Starship reads `~/.config/starship.toml`, which Omarchy sets up for you. The install below:

- checks that `$EXTRAS/starship.toml` exists and is readable before touching anything;
- does nothing if the Emerald Case prompt is already installed, so running it twice is safe;
- if you have a prompt, copies it to a new, uniquely named backup, refuses to overwrite any existing file, and verifies the copy;
- stops without changing your prompt if the backup cannot be created or verified;
- works when you have no prompt yet;
- restarts the shell only after everything succeeded.

```bash
(
  set -eu
  fail() { echo "Emerald Case: $*" >&2; exit 1; }
  src="${EXTRAS:-}/starship.toml"
  dest="$HOME/.config/starship.toml"

  [ -n "${EXTRAS:-}" ] || fail "EXTRAS is not set. See 'Where the files are' above."
  [ -f "$src" ] && [ -r "$src" ] || fail "cannot read $src. Check EXTRAS."

  if [ -f "$dest" ] && cmp -s "$src" "$dest"; then
    echo "Emerald Case: the prompt is already installed. Nothing changed."
    exit 0
  fi

  mkdir -p "$HOME/.config" || fail "cannot create $HOME/.config."

  if [ -e "$dest" ] || [ -L "$dest" ]; then
    base="$dest.emerald-case-backup-$(date +%Y%m%d-%H%M%S)"
    backup="$base"; n=1
    while [ -e "$backup" ] || [ -L "$backup" ]; do backup="$base-$n"; n=$((n + 1)); done
    # Write and verify a private copy first, then link it into place:
    # ln never overwrites an existing file, and a bad copy is never kept.
    part=$(mktemp "$dest.emerald-case-partial.XXXXXX" 2>/dev/null) \
      || fail "could not create the backup in $HOME/.config. Your prompt was not changed."
    if ! cat "$dest" > "$part"; then
      rm -f "$part"; fail "could not create the backup $backup. Your prompt was not changed."
    fi
    if ! cmp -s "$dest" "$part"; then
      rm -f "$part"; fail "the backup does not match your prompt. Your prompt was not changed."
    fi
    if ! ln "$part" "$backup" 2>/dev/null; then
      rm -f "$part"; fail "could not create the backup $backup. Your prompt was not changed."
    fi
    rm -f "$part"
    echo "Emerald Case: your prompt was backed up to $backup"
  fi

  tmp="$dest.emerald-case-tmp.$$"
  cp "$src" "$tmp" && mv -f "$tmp" "$dest" \
    || { rm -f "$tmp"; fail "could not write $dest. Your backup, if any, is intact."; }
  cmp -s "$src" "$dest" || fail "$dest does not match $src after copying."
  echo "Emerald Case: prompt installed."
) && exec bash
```

Rollback restores your most recent backup or, if the install never made one, Omarchy's default prompt. It checks the result before restarting the shell and never deletes a backup:

```bash
(
  set -eu
  fail() { echo "Emerald Case: $*" >&2; exit 1; }
  dest="$HOME/.config/starship.toml"

  latest=$(ls -1d "$dest".emerald-case-backup-* 2>/dev/null | sort -V | tail -n 1 || true)
  restore="${latest:-${OMARCHY_PATH:-/usr/share/omarchy}/config/starship.toml}"
  [ -f "$restore" ] && [ -r "$restore" ] \
    || fail "no backup found and cannot read Omarchy's default prompt at $restore."

  mkdir -p "$HOME/.config" || fail "cannot create $HOME/.config."
  tmp="$dest.emerald-case-tmp.$$"
  cp "$restore" "$tmp" && mv -f "$tmp" "$dest" \
    || { rm -f "$tmp"; fail "could not write $dest. $restore is untouched."; }
  cmp -s "$restore" "$dest" \
    || fail "$dest does not match $restore after restoring. $restore is untouched."
  echo "Emerald Case: restored $restore"
) && exec bash
```

Backups are named `starship.toml.emerald-case-backup-<date>-<time>` and are never removed automatically. Delete old ones yourself when you no longer need them.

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
