# CachyOS & KDE Plasma 6.8.4 Customization

A production-grade, keyboard-driven Linux environment built on **CachyOS (Arch-based)** and **KDE Plasma 6 (Wayland)**. The visual architecture is styled around a high-contrast near-black/matte-black aesthetic accented with classic hacking-green (`#9be95a`).

---

## 🖥️ System Hardware Specifications

| Component | Hardware Specification |
|:---|:---|
| **CPU** | AMD Ryzen 7 5800X3D (8 Cores / 16 Threads) |
| **GPU** | NVIDIA GeForce RTX 4070 Ti (Proprietary Drivers) |
| **Host** | `sak-pc` |
| **User** | `sak` |

---

## 🎨 Desktop Architecture & Visual Styling

### 1. Window Decorations (`LayanCustom`)
*   **Base Theme:** Layan Aurorae Theme.
*   **Modification:** Modified `decoration.svg` to swap out the default dark grey (`#31313a`) for raw matte black (`#000000`).
*   **Storage Location:** `home/.local/share/aurorae/themes/LayanCustom/`

### 2. Plasma Workspace Style (`MonochromeBlack`)
*   **Base Theme:** Monochrome.
*   **Modification:** Restyled theme colors to flat near-black-to-black elements.
*   **Storage Location:** `home/.local/share/plasma/desktoptheme/MonochromeBlack/`

### 3. Cursor Customization (`WinSur-green`)
*   **Generation:** Custom Python engine (`greencursor.py`) compiled to dynamically recolor WinSur cursor assets into `#9be95a` green.
*   **Installation:** Housed under `home/.icons/WinSur-green` for seamless KDE system integration.

---

## 💻 Terminal & Shell Configuration

### 1. Alacritty (GPU-Accelerated Terminal Emulator)
*   **Font:** GeistMono Nerd Font
*   **Styling:** 
    *   Zero window decorations (handled via KWin rules).
    *   Fixed launching dimensions.
    *   Semi-transparent background opacity.
    *   Palette overrides utilizing `#9be95a` as the primary green selector.

### 2. Bash Environment & Prompt Layout
*   **Command Prompt:** Styled in `#9be95a` green, with the active working directory isolated in flat white (`#ffffff`).
*   **Shell Hooks:** `fastfetch` executes on shell initialization.
*   **Fastfetch Recolor:** Uses a local Python wrapper (`recolor.py`) to parse and transform the standard ascii logo into matching green parameters (`ascii-green.txt`).

---

## 🚀 Application-Specific Overrides

### 💬 Claude Desktop Web App Integration
To run Claude as a distraction-free, standalone application window:
*   **Engine:** `brave-origin --app=https://claude.ai`
*   **Window Management:** Custom KWin rule enforces a "no titlebar" configuration.
*   **Launcher Asset:** Custom desktop entry (`claude.desktop`) mapping to a custom icon asset stored at `~/Pictures/icons/claude.png`.

### 🎵 Spotify Window Control
*   **Optimization:** Targeted KWin rule strips system window decorations for a borderless, cleaner visual layout.
