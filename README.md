# TahsinCr Homebrew Tap

Official Homebrew tap for [SiopeChat](https://github.com/TahsinCr/siopechat).

## Install

```sh
brew install TahsinCr/tap/siopechat
```

## Run

```sh
siopechat
```

## Upgrade

```sh
brew update
brew upgrade TahsinCr/tap/siopechat
```

## Uninstall

```sh
brew uninstall siopechat
brew untap TahsinCr/tap
```

## Notes

- **Python 3.10+**: Uses an existing Python 3.10+ installation on your system if available; otherwise Homebrew installs `python@3.10` automatically.
- **No Rust / `uv` build toolchain required**: Installs directly into an isolated virtual environment via `pip`.
