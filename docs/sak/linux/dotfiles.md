# Personal Dotfiles & Desktop Configurations

This page documents the configurations, themes, and automation scripts I use to bootstrap and maintain my Linux environment. My setup is optimized for speed, terminal efficiency, and a clean minimalist dark layout.

---

## 💻 Environment Specs

| Component | Choice | Configuration Focus |
|---|---|---|
| **OS / Base** | Arch Linux / Fedora | Lightweight, rolling release |
| **Desktop / WM** | KDE Plasma | Highly customized lockscreens, clean layout |
| **Terminal** | Alacritty / WezTerm | GPU-accelerated rendering |
| **Shell** | Zsh (with Starship) | Custom aliases, neon lime prompt indicators |
| **Text Editor** | Neovim | Custom IDE-like LSP setup |

---

## 🛠️ Bootstrapping & Setup

To deploy my configuration on a clean Linux installation, I run my automated bootstrap script. This script installs required dependencies, symlinks configurations using `stow`, and sets up my defaults.

```bash
# Clone my dotfiles repository and run the setup script
git clone https://github.com/cernusak/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
./bootstrap.sh
