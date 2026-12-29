# TahsinCr Homebrew Tap

Official Homebrew tap for [SiopeChat](https://github.com/TahsinCr/siopechat) and [SiopeChat MCP](https://github.com/TahsinCr/siopechat-mcp).

## Install

```sh
brew install TahsinCr/tap/siopechat
brew install TahsinCr/tap/siopechat-mcp
```

## Run

```sh
siopechat
siopechat-mcp --help
```

## Upgrade

```sh
brew update
brew upgrade TahsinCr/tap/siopechat
brew upgrade TahsinCr/tap/siopechat-mcp
```

## Uninstall

```sh
brew uninstall siopechat siopechat-mcp
brew untap TahsinCr/tap
```

## Notes

- **Python 3.10+**: Uses an existing Python 3.10+ installation (with `venv` and `ensurepip`) if available; otherwise Homebrew installs `python@3.13` automatically for `siopechat` (`python@3.10` for `siopechat-mcp`).
- **No Rust / `uv` build toolchain required**: Installs directly into an isolated virtual environment via `pip` (preferring prebuilt binary wheels).
