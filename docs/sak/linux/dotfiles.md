Dotfiles & Configuration Management
My system configurations are managed via a private GitHub repository (`cernusak/dotfiles`) using GNU Stow to safely symlink dotfiles into the home directory.
---
📁 1. The Stow Repository Structure (`~/.dotfiles`)
```text
~/.dotfiles/
├── home/
│   ├── .bashrc
│   ├── .config/
│   │   ├── alacritty/
│   │   └── fastfetch/
│   └── .icons/
│       └── WinSur-green/       # Green cursors
└── kde/                        # KDE raw config files (copied, not symlinked)
```
---
⚙️ 2. Active Synchronization System (`dotsave.sh`)
To bypass KDE's lock on active symlinks, configurations are safely synced from runtime to git using a custom backup automation engine:
```bash
#!/usr/bin/env bash
# ~/.dotfiles/scripts/dotsave.sh
# Backup system state and push updates securely to private Git remote.

# 1. Copy active KDE configs to repository staging area
cp ~/.config/kdeglobals ~/.dotfiles/kde/
cp ~/.config/kglobalshortcutsrc ~/.dotfiles/kde/

# 2. Commit and Push
cd ~/.dotfiles || exit
git add .
git commit -m "System state update: $(date +'%Y-%m-%d %H:%M:%S')"
git push origin main
```
---
📥 3. System Restoration Routine
To deploy this environment layout onto a clean system installation:
Install essential system fonts (GeistMono Nerd Font) and packages (`stow`, `alacritty`, `fastfetch`).
Clone the secure repository:
```bash
   git clone git@github.com:cernusak/dotfiles.git ~/.dotfiles
   ```
Move default files aside to prevent Stow conflicts, then apply symlinks:
```bash
   cd ~/.dotfiles
   stow -t ~ home
   ```
Restore desktop parameters:
```bash
   cp kde/* ~/.config/
   ```
Restart the display manager / log out to apply all changes.
