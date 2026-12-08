# ☆ Status Monitor Overlay (HOS 16.0.0+)

[![platform](https://img.shields.io/badge/platform-Switch-898c8c?logo=C++.svg)](https://gbatemp.net/forums/nintendo-switch.283/?prefix_id=44)
[![language](https://img.shields.io/badge/language-C++-ba1632?logo=C++.svg)](https://github.com/topics/cpp)
[![GPLv2 License](https://img.shields.io/badge/license-GPLv2-189c11.svg)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)
[![Latest Version](https://img.shields.io/github/v/release/ppkantorski/Status-Monitor-Overlay?label=latest&color=blue)](https://github.com/ppkantorski/Status-Monitor-Overlay/releases/latest)
[![GitHub Downloads](https://img.shields.io/github/downloads/ppkantorski/Status-Monitor-Overlay/total?color=6f42c1)](https://somsubhra.github.io/github-release-stats/?username=ppkantorski&repository=Status-Monitor-Overlay&page=1&per_page=300)
[![GitHub issues](https://img.shields.io/github/issues/ppkantorski/Status-Monitor-Overlay?color=222222)](https://github.com/ppkantorski/Status-Monitor-Overlay/issues)
[![GitHub stars](https://img.shields.io/github/stars/ppkantorski/Status-Monitor-Overlay)](https://github.com/ppkantorski/Status-Monitor-Overlay/stargazers)

**Status Monitor** shows your Switch's hardware in real time, on top of any game: CPU, GPU and RAM clocks and load, temperatures, battery and power, FPS and resolution. It's a fork of [masagrator's Status Monitor](https://github.com/masagrator/Status-Monitor-Overlay), rebuilt on [libultrahand](https://github.com/ppkantorski/libultrahand) and opened from [Ultrahand](https://github.com/ppkantorski/Ultrahand-Overlay).

---

## Features

### Modes

| Mode | What it shows |
|---|---|
| **Full** | Everything, in sections: Game, CPU, GPU, RAM, SD Card, Board and Temperatures |
| **Mini** | A compact panel with the stats you choose, anywhere on the screen |
| **Micro** | One line at the top or bottom of the screen |
| **FPS Graph** | The game's FPS as a graph, with its average behind it |
| **FPS Counter** | The game's FPS as a single number |
| **Game Resolutions** | The resolutions a game renders at, to find its internal resolution |

The **Other** pages hold **Battery/Charger** (capacity, age, temperature, voltage, current, power flow, time left, and the charger's type and limits) and **Miscellaneous** (NVDEC, NVENC and NVJPG clocks, DSP usage, the network type, and the Wi-Fi password with `Y`).

### Full Mode
- **Game:** the resolution in the title (or only the primary one), then FPS, PFPS and read speed
- **CPU / GPU / RAM:** the real clock in the title, then the target clock and the difference between them. Per-core load bars, GPU load, RAM load split into its CPU and GPU parts, and the RAM table (Total, Application, Applet, System, System Unsafe)
- **SD Card:** the bus mode and clock (`SDR104`, `DDR200`...), read live, and the used / total space. Every [emummc-overclocking](https://github.com/dominatorul/emummc-overclocking) build is named (`DDR250`, `DDR200`, `DDR166`, `SDR250`, `SDR204`, `SDR166`, `SDR142`)
- **Board:** the power mode sys-clk uses (`Handheld`, `Docked`, `Charging`...), the power flow, battery and fan
- **Temperatures:** CPU, GPU, RAM, SOC, PCB and Skin, with `Cold`, `Cool`, `Warm` or `Hot` in the title, colored as the hottest reading. On OLED units the PCB is left out of that while the battery charges (`↑`) and while it cools down after (`↓`), since its sensor sits by the charging circuit
- **Elements:** turn sections on or off and reorder them. `Auto-Hide Game` leaves out Game while no game runs
- Switch it between the left and right of the screen with a swipe, or by holding `PLUS` and using the left stick

### Mini and Micro
- Choose and order the elements: `DTC` (date and time), `BAT`, `CPU`, `GPU`, `RAM`, `MEM`, `SOC`, `TMP`, `READ`, `RES`, `FPS`
- Real or target clocks, real voltages, per-component temperatures, RAM bandwidth and VDD2 / VDDQ, stacked layouts, and the FPS as a small graph
- Move them by touch (hold, then drag) or by holding `PLUS` and using the left stick (Micro: top or bottom)

### Look
- **Configurator** (`Y` on a mode): toggles, colors, font sizes, paddings, position, refresh and sample rates, and a launch combo for each mode
- **Frosted Glass** in every mode: a blurred live view of the game behind the panel, with blur, darkness and color settings. Full color with a heap above 8 MB
- Switch 2 style borders with animated color wheels (Mini, FPS Counter, FPS Graph, Game Resolutions)
- Sharp text at 1080p when docked (Mini, Micro, FPS Graph, FPS Counter, Game Resolutions)
- Dynamic colors for temperatures, and a focus color while `PLUS` is held
- Its own theme, wallpaper (still `.rgba` or animated `.uaw`) and translations in `/config/status-monitor/`, separate from Ultrahand's

### Data Sources
- or **[sys-clk-hoc](https://github.com/ppkantorski/Horizon-OC/releases/latest), or **[hoc-clk](https://github.com/Horizon-OC/Horizon-OC/releases/latest), or **[sys-clk](https://github.com/retronx-team/sys-clk)**:** real clocks, RAM load and the power mode
- **[SaltyNX](https://github.com/masagrator/SaltyNX/releases):** FPS, PFPS, resolutions and read speed, and the FPS Graph, FPS Counter and Game Resolutions modes. Its version is shown in the main menu while it runs
- Everything else (CPU and GPU load, RAM use, temperatures, battery, fan, SD bus) is read directly, with nothing else needed

---

## Installation

### Quick Install (Recommended)

1. Install [Ultrahand Overlay](https://github.com/ppkantorski/Ultrahand-Overlay/releases/latest) by extracting its `sdout.zip` to the root of your SD card.
2. Download `Status-Monitor-Overlay.ovl` from the [latest release](https://github.com/ppkantorski/Status-Monitor-Overlay/releases/latest) and put it in `/switch/.overlays/`.
3. Optional: install [SaltyNX](https://github.com/masagrator/SaltyNX/releases) for FPS and resolutions, and [sys-clk-hoc](https://github.com/ppkantorski/Horizon-OC/releases/latest), [hoc-clk](https://github.com/Horizon-OC/Horizon-OC/releases/latest), or [sys-clk](https://github.com/retronx-team/sys-clk/releases/latest) for real clocks and RAM load.
4. Reboot, then open Status Monitor from Ultrahand.

Settings are saved to `/config/status-monitor/config.ini` as you change them in the Configurator, so no file is needed to start.

---

## Navigation

### Main Menu

| Input | Action |
|---|---|
| `A` | Open a mode or page |
| `Y` | Configure a mode |
| `B` | Go back |

### In a Mode

| Input | Action |
|---|---|
| Ultrahand's key combo | Close the mode |
| The mode's own combo | Back to the menu |
| Hold `PLUS` + left stick | Move the panel (Full: switch sides) |
| Touch hold, then drag | Move the panel (Mini, Micro) |
| Swipe in from the edge | Switch sides (Full) |

Each mode can get its own launch combo in the Configurator, to open it straight from anywhere.

---

## File Layout

```
sdmc:/
├── switch/
│   └── .overlays/
│       └── Status-Monitor-Overlay.ovl
└── config/
    └── status-monitor/
        ├── config.ini                  ← settings (written by the Configurator)
        ├── theme.ini                   ← optional: the overlay's own theme
        ├── wallpaper.rgba              ← optional: the overlay's own still wallpaper
        ├── wallpaper.uaw               ← optional: the overlay's own animated wallpaper
        └── lang/
            └── *.json                  ← optional: translations
```

---

## Building from Source

### Prerequisites

- [devkitPro](https://devkitpro.org) with `devkitA64` and `libnx`
- `switch-curl`, `switch-zlib`, `switch-mbedtls`

### 1. Clone

`libultrahand` and `Atmosphere-libs` are submodules, so clone with `--recurse-submodules`:

```sh
git clone --recurse-submodules https://github.com/ppkantorski/Status-Monitor-Overlay
cd Status-Monitor-Overlay
```

### 2. Build

```sh
export DEVKITPRO=/opt/devkitpro
make
```

It targets C++23 and ARMv8-A. The output is `Status-Monitor-Overlay.ovl`, also copied to `out/switch/.overlays/`.

---

## Contributing

Contributions are welcome. Open an [issue](https://github.com/ppkantorski/Status-Monitor-Overlay/issues/new/choose) or send a [pull request](https://github.com/ppkantorski/Status-Monitor-Overlay/compare).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/X8X3VR194) [![sponsor](https://github.com/ppkantorski/ppkantorski/raw/refs/heads/main/.pics/sponsor-icon.png)](https://github.com/sponsors/ppkantorski)

---

## Credits

- **[masagrator](https://github.com/masagrator)**: the original [Status Monitor Overlay](https://github.com/masagrator/Status-Monitor-Overlay), and [SaltyNX](https://github.com/masagrator/SaltyNX)
- **[ppkantorski](https://github.com/ppkantorski)**: this fork, on [libultrahand](https://github.com/ppkantorski/libultrahand)
- **[CTCaer](https://github.com/CTCaer)**: [Hekate](https://github.com/CTCaer/hekate), the source of `max17050.h` and the battery formulas, and the Skin temperature explanation
- **KazushiMe**: the code reading the max17050 fuel gauge registers
- **RetroNX** channel: help with the code
- **SunTheCourier**: sys-clk-Overlay, which the original learned from
- **Herbaciarz**: screenshots from an HDMI grabber
- **ChanseyIsTheBest**: testing the Game Resolutions mode

---

## License

Licensed under [GPLv2](LICENSE).
