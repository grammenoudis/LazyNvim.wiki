## Installation

### Automatic

To **Install** neovim run this command:
(make sure you have git and bash installed before running)

```bash
curl -s https://raw.githubusercontent.com/grammenoudis/LazyNvim/main/install.sh | bash -s
```

### Manual

Install it manually by:

-Optional: Backup existing nvim config

```bash
mv $HOME/.config/nvim $HOME/.config/nvim.old
```

-Mandatory

1. Cloning the repository

```bash
git clone https://github.com/grammenoudis/LazyNvim.git $HOME/.config/nvim
```

2. Installing the Plugins

```bash
nvim +PackerSync
```