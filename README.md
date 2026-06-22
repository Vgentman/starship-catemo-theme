# Catppuccin × Emodipt — Starship Theme

A custom [Starship](https://starship.rs) prompt combining the color palette and icons of **Catppuccin** with the clean multi-line layout of **Emodipt**.

| Theme | Source |
|---|---|
| [Catppuccin for Starship](https://starship.rs/presets/catppuccin-powerline) | Colors, palette, OS/language icons |
| [Emodipt-Extend](https://github.com/JanDeDobbeleer/oh-my-posh/blob/main/themes/emodipt-extend.omp.json) (Oh My Posh) | Multi-line layout, plain style |


## Layout

![Prompt](Prompt.png)

- **Line 1** — time, OS icon, username, git branch/status, language versions, execution time (right-aligned)
- **Line 2** — current directory with icons
- **Line 3** — prompt character

## Installation

**1. Install [Starship](https://starship.rs/guide/#step-1-install-starship):**
```sh
curl -sS https://starship.rs/install.sh | sh
```

**2. Copy the config:**
```sh
cp catppuccin-emodipt.toml ~/.config/starship.toml
```

Or point Starship to the file directly via an environment variable (no copying needed):
```fish
# fish — ~/.config/fish/config.fish
set -x STARSHIP_CONFIG ~/path/to/catppuccin-emodipt.toml
```
```bash
# bash — ~/.bashrc / zsh — ~/.zshrc
export STARSHIP_CONFIG=~/path/to/catppuccin-emodipt.toml
```

**3. Add Starship to your shell** (if not already done):

```fish
# fish — ~/.config/fish/config.fish
starship init fish | source
```
```bash
# bash — ~/.bashrc
eval "$(starship init bash)"
```
```zsh
# zsh — ~/.zshrc
eval "$(starship init zsh)"
```

**4. Reload shell:**
```sh
exec fish   # or exec bash / exec zsh
```

> **Note:** Requires a [Nerd Font](https://www.nerdfonts.com) for icons to render correctly.

## Switching Palette

The theme ships with all four Catppuccin flavours. Change the active one in `catppuccin-emodipt.toml`:

```toml
palette = 'catppuccin_mocha'     # default, dark
# palette = 'catppuccin_macchiato'
# palette = 'catppuccin_frappe'
# palette = 'catppuccin_latte'   # light
```
