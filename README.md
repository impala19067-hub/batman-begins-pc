# Batman Begins — PC Edition

A standalone, pre-configured PC package for **Batman Begins** (`SLES-53387`), featuring native mouse camera look, full keyboard & mouse controls, 4K UHD upscaling, PC key prompts, and automatic save states.

## Features
- **4K UHD Graphics (`6x` Native):** Pre-configured with `upscale_multiplier = 6` (adjustable `1x`–`6x` in `BatmanBegins_KeyMapper.exe`), `16x` Anisotropic Filtering, FidelityFX CAS sharpening (`80`), FXAA, and 16:9 widescreen patches.
- **Native Mouse Camera Look:** Uses PCSX2's native relative `Pointer-0` input for smooth 360° camera control.
- **PC Key Prompts & HUD Bar:** Replaces PlayStation button icons in menus and tutorials with PC key badges (`T`, `H`, `SPC`, `E`, `R`, `SHF`, `C`, `Q`, `ESC`, `TAB`) synced to `pc_keybinds.ini`, plus a live bottom Keyboard Bar.
- **Auto-Save & Quick Save/Load:** Automatically saves your progress to Slot 1 every ~45 seconds (and on tray exit), with instant **`F5`** Quick Save and **`F9`** Quick Load.
- **Embedded PS2 BIOS:** Ready to play out of the box with no external BIOS setup required.

## Quick Start
1. Download every `BatmanBegins-PC.zip.partNN` file from the [latest release](https://github.com/impala19067-hub/batman-begins-pc/releases/latest) into the same folder.
2. In Command Prompt, join the parts in order:
   ```cmd
   copy /b BatmanBegins-PC.zip.part01+BatmanBegins-PC.zip.part02+BatmanBegins-PC.zip.part03 BatmanBegins-PC.zip
   ```
3. Extract `BatmanBegins-PC.zip` to a folder (e.g. `C:\Games\BatmanBegins-PC`).
4. Run **`BatmanBegins.exe`** to play, or **`BatmanBegins_KeyMapper.exe`** to customize keybinds, mouse sensitivity, and internal resolution.

## Controls & Hotkeys

| Action | Default Key |
| :--- | :--- |
| Move / Steer | `W` `A` `S` `D` (or Arrow Keys) |
| Camera Look | Mouse / Trackpad (`C` to Center) |
| Punch / Kick | `T` / `H` |
| Jump / Glide / Confirm | `Space` |
| Grapple / Action / Back | `E` / `Backspace` |
| Block / Dodge Roll | `Left Shift` |
| Stealth Mode | `Left Control` |
| Use Gadget / Batarang | `Q` / `R` |
| Quick Save / Quick Load | `F5` / `F9` |
| Cycle HUD Overlay | `Insert` |
| Borderless Fullscreen | `F11` or `Alt + Enter` |
| Screenshot | `F12` or `PrintScreen` |
| Unlock / Lock Mouse | `Left Alt` |

## Hardware Requirements
- **Minimum (720p–1080p):** Windows 10/11 (64-bit), 4+ core CPU with AVX2 (Intel Core i5 / Ryzen 5), Vulkan 1.2+ GPU with 4 GB VRAM (GTX 1650 / RX 580), 8 GB RAM, 5 GB free SSD space.
- **Recommended (4K UHD `6x` @ 50/60 FPS):** Windows 11 (64-bit), 8-core CPU (Core i7 / Core Ultra 7 / Ryzen 7), NVIDIA RTX 3060 / RTX 4050 / RTX 5050+ (6–8 GB VRAM), 16 GB RAM, NVMe SSD.
