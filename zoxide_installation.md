# zoxide Installation

Official pages:

- <https://github.com/ajeetdsouza/zoxide>

`zoxide` is a smarter `cd` command that tracks your most-visited directories and lets you jump to them with a short fuzzy abbreviation instead of a full path.

## Install from the official release

Do **not** use the Debian/Ubuntu `apt` package: on Debian 12 it is zoxide 0.4.3 from 2020 and lacks `z` Tab completion, `zoxide edit`, the doctor checks, and the improved `zi` picker. Install the upstream static binary into `~/.local/bin` instead. Re-running the same block later updates zoxide to the latest release.

```bash
set -e

case "$(uname -m)" in
  x86_64) target="x86_64-unknown-linux-musl" ;;
  aarch64|arm64) target="aarch64-unknown-linux-musl" ;;
  armv7l) target="armv7-unknown-linux-musleabihf" ;;
  *) echo "Unsupported architecture: $(uname -m)" >&2; exit 1 ;;
esac

# Remove the outdated distro package if present, so it can't shadow the new binary.
if dpkg -s zoxide >/dev/null 2>&1; then
  sudo apt remove -y zoxide
fi

tmpdir="$(mktemp -d)"
trap 'rm -rf "$tmpdir"' EXIT

tag="$(curl -fsSL https://api.github.com/repos/ajeetdsouza/zoxide/releases/latest | sed -n 's/.*"tag_name": *"\([^"]*\)".*/\1/p' | head -n1)"
asset="zoxide-${tag#v}-${target}.tar.gz"
curl -fL "https://github.com/ajeetdsouza/zoxide/releases/download/${tag}/${asset}" -o "$tmpdir/$asset"
tar -xzf "$tmpdir/$asset" -C "$tmpdir"

install -d "$HOME/.local/bin" "$HOME/.local/share/man/man1"
install -m 0755 "$tmpdir/zoxide" "$HOME/.local/bin/zoxide"
install -m 0644 "$tmpdir"/man/man1/*.1 "$HOME/.local/share/man/man1/"

hash -r
zoxide --version
```

`~/.local/bin` must be on `PATH`, as for the other tools in this repo that install there (zellij, fzf, starship). An existing database in `~/.local/share/zoxide/db.zo` from an older version is picked up automatically. Back it up first if you want to be safe:

```bash
cp ~/.local/share/zoxide/db.zo ~/.local/share/zoxide/db.zo.bak
```

## Shell integration

Add the following to `~/.zshrc` (with the other tool `eval`s):

```zsh
eval "$(zoxide init zsh)"
```

This creates the `z` command (and optionally `zi` for interactive mode) and hooks into `cd` to track visited directories.

## Basic usage

```zsh
z foo          # jump to the highest-ranked directory matching "foo"
z foo bar      # jump to highest-ranked match for both "foo" and "bar"
z -            # jump to the previous directory
zi             # open an interactive fzf picker over your history
```

`z` replaces `cd` for navigation — use it exactly like `cd` but with fuzzy abbreviations.

## Interactive picker (`zi`)

`zi` opens an [fzf](fzf_installation.md)-powered picker over your directory history. Requires `fzf` 0.51 or newer.

```zsh
zi             # pick a directory interactively
z foo<Space><Tab>   # same picker, filtered by "foo", from Tab completion
```

## How ranking works

zoxide scores directories based on **frecency** (frequency × recency). The more often and more recently you visit a directory, the higher it ranks. Rankings update automatically every time you `cd` into a directory.

## Useful extras

```zsh
zoxide query foo        # show what z foo would jump to, without jumping
zoxide query -l foo     # list all matches ranked
zoxide remove /path     # remove a directory from the database
zoxide edit             # interactively raise/lower/delete entries
```

## Verify

```bash
zoxide --version
```

After a few `cd` commands in a new shell, test:

```bash
z <partial-directory-name>
```
