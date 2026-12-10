# Conky Fedora

A dense Conky monitoring panel for **Fedora Rawhide + KDE Plasma (Wayland)**, in English with a small bitmap font, designed to fit entirely on a 1080p screen without clipping.

It covers the CPU (per-thread bars and power draw in watts), NVIDIA GPU, memory, VRM/motherboard, storage with the real disk models, wireless headset battery and a detailed network section.

It ships with a **tray icon** to start, stop and schedule the panel, with seven icon styles and nine color schemes.

![tray styles](assets/tray-styles.png)

```
fedora            Linux 7.3.0-0.rc0.260819gbd5f485f3f02.5.fc46 on x86_64
Fedora Linux 46                    up 1d 10h 21m            since 14:34
Tasks 450/0       Threads 1631     Pkgs 2995    Failed 0    KDE Wayland

CPU ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
AMD Ryzen 7 9800X3D                                          gov epp
Usage    1%   ▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
Freq     5.38 GHz    Boost 5.46 GHz    Temp 50°C    Fans 1510/1500
Ctx/s    19214       Intr/s 7717       Power 37.3W  Load 0.12 0.93 0.98
[  CPU usage graph, purple gradient                                  ]
00▓▓░ 01▓░░ 02▓▓░ 03░░░ 04▓░░ 05░░░ 06▓░░ 07░░░
08░░░ 09▓░░ 10░░░ 11▓▓░ 12░░░ 13▓░░ 14░░░ 15░░░
By CPU            PID       CPU%     MEM%      RES
...
```

## Installation

### Fedora / Fedora KDE, Nobara and other RPM distros

```bash
sudo dnf install ./conky-fedora-panel-1.2.0-1.fc46.noarch.rpm
systemctl --user enable --now conky-panel-tray
```

### Arch, CachyOS, EndeavourOS, Manjaro

```bash
sudo pacman -U ./conky-fedora-panel-1.2.0-1-any.pkg.tar.zst
systemctl --user enable --now conky-panel-tray
```

Or build from the recipe, the canonical route on Arch:

```bash
cd packaging/arch && makepkg -si
```

The packages do **not** enable themselves: they are per-user session units. Start the tray with the line above and turn the panel on from its menu, or, if you'd rather skip the tray:

```bash
systemctl --user enable --now conky-fedora-panel
```

### Without a package: install from source

```bash
./install.sh              # installs into ~/.config and ~/.local, no root
./install.sh --remove
```

### Updating

The tray menu has **Check for updates**. When a new version is out it becomes
**Update to X**: one click downloads it, checks its SHA256, installs it and
restarts the app. It also looks once a day, which the menu can turn off.

### Building the packages

```bash
./packaging/build-packages.sh     # writes dist/*.rpm and dist/*.pkg.tar.zst
```

The RPM needs `rpmbuild`. The Arch package is assembled with `bsdtar` + `zstd` so it can be built on a non-Arch machine; the `PKGBUILD` remains the official recipe.

## The tray icon

| | |
|---|---|
| **Panel** | turns it on and off; the icon reflects the state (in the wave styles the line goes flat when stopped) |
| **Restart panel** | after editing the config |
| **Start at login** | two separate switches, one for the panel and one for the tray itself |
| **Icon** | seven styles: wave, card, gauge, bars, chip, pulse, dot |
| **Color** | nine schemes |
| **Edit config** | opens `~/.config/conky/pride/pride.conf` in your editor |
| **Restore config** | goes back to the packaged version, keeping yours as `.bak` |
| **Enable CPU power readings** | installs the RAPL udev rule via `pkexec` (only shown when missing) |

The config is copied to `~/.config/conky/pride/` on first run and is **never overwritten** by package updates. The copy in `/usr/share/conky-fedora-panel/` stays untouched and is only used for restoring.

The tray also notices a conky running your config **outside the service** (an old autostart, or launched by hand) and warns you; turning the panel on from the menu takes over control.

## Requirements

| | |
|---|---|
| `conky` | ≥ 1.10 (Lua syntax); tested on 1.24 |
| `python3-pyside6` | only for the tray icon |
| Font | Terminus TTF (`ax86-terminus-ttf-fonts` on Fedora) |
| `lm_sensors` | motherboard temperatures, fan RPM and voltages |
| `nvidia-smi` | the GPU section, if you have NVIDIA |
| Tray | any tray that speaks StatusNotifierItem: KDE and most Wayland bars |

## Documentation (in Portuguese)

1. **[Building from scratch](docs/01-construindo-do-zero.md)**: step by step from an empty window to the full panel: syntax, pixel alignment, bars, graphs and how to check that it fits on screen.
2. **[What to collect and where from](docs/02-o-que-coletar.md)**: catalog of data sources: what conky reads by itself and what needs a script.
3. **[Pitfalls](docs/03-armadilhas.md)**: the real problems that came up while building this, with the diagnosis and fix for each one. This is the part that saves the most time.
4. **[The tray icon](docs/04-tray.md)**: how it controls the panel, and how to draw icons that read well at 22px.

## This panel assumes specific hardware

It is calibrated for the machine it was built on. The spots to change are listed in [docs/01](docs/01-construindo-do-zero.md#adaptando-para-outro-hardware):

- AMD CPU (`k10temp` sensor) with 16 threads
- NVIDIA GPU (via `nvidia-smi`)
- `nct6799` Super I/O (motherboard temperatures and fan RPM)
- network interface `enp7s0`
- mounts `/`, `/boot`, `/mnt/samsung-980pro`, `/mnt/ssd-kingston`
- Corsair VOID headset (`hid-corsair-void` driver, kernel ≥ 6.13)

None of it is mandatory: each section is independent and can be removed from the config without breaking the rest.

## License

MIT.
