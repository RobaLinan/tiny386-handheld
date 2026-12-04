# Tiny386

## Introduction
Tiny386 is an x86 PC emulator written in C99. The highlight of the project is its portability. It now boots Windows 9x/NT on MCU such as ESP32-S3.

The core of the project is a built-from-scratch, simple and stupid i386 cpu emulator. Some features are missing, e.g. debugging, hardware tasking and some permission checks, but it should be able to run most 16/32 bit software. To boot modern linux kernel and windows, some 486 and 586 instrutions are added. The cpu emulator is kept in ~6K LOC. There is also an optional x87 fpu emulator.

To assemble a complete PC system, we have ported many peripherals from TinyEMU and QEMU, it now includes:
 - 8259 PIC
 - 8254 PIT
 - 8042 Keyboard Controller
 - CMOS RTC
 - ISA VGA with Bochs VBE
 - IDE Disk Controller
 - NE2000 ISA Network Card
 - 8257 ISA DMA
 - PC Speaker
 - Adlib OPL2 (optional)
 - SoundBlaster 16

For firmware, the BIOS/VGABIOS comes from seabios. Tiny386 also supports booting linux kernel directly, without traditional BIOS. The idea comes from JSLinux, and it uses a small stub code called linuxstart.

By default the directly booted kernel gets an 80x25 text console. With `vga=<mode>` in its command line (VESA mode number + 0x200, as with other boot loaders, e.g. `vga=0x303` for 800x600 with 256 colours, `0x314` with 16-bit colour, `0x305`/`0x317` for 1024x768), linuxstart sets that graphics mode and describes the linear frame buffer to the kernel, for its VESA frame buffer driver (`CONFIG_FB_VESA`, with `CONFIG_FRAMEBUFFER_CONSOLE` for a console). The mode has to fit the `[display]` size and `vga_mem_size`; otherwise text mode stays.

Tiny386 now supports i686, MMX, SSE (up to SSSE3) and amd64 (64bit long mode only). As these features are optional, they may be safely disregarded if not required.

## Demo
See [here](https://hchunhui.github.io/tiny386)

## Build

The project is designed with simplicity in mind. Just run `gcc -O3 *.c -o tiny386_headless -lm`, and you will get a "headless" executable without any optional features.

To build with display and sound:
- Linux (with rawdraw): Install `libslirp`, `libx11`, and `libasound2` first, then run `make`.
- Linux (with SDL): Install `libslirp` `SDL1.2` (or `sdl12-compat`) first, then run `make USE_SDL=y`.
- Windows: Install `mingw-w64` first, then run `make win32`.
- WebAssembly: Install `clang` first, then run `cd wasm; make`.

For details, please refer to `.github/workflows/build.yml` and `Makefile`.

`make USE_FAST=y` builds the CPU with a fast path (in `fast/`): common instructions run there, and the rest goes to the interpreter one instruction at a time. `make USE_FAST=pd` also decodes hot code once into blocks, which is faster but needs more memory. It's portable C (GCC/clang: computed goto) for little-endian hosts, as `i386.c`; on hosts without unaligned loads, build with `-DI386_ALIGNED_ONLY` as for `i386.c`. For the ESP32 build, compile `fast/fast.c` instead of `i386.c` with `-DUSE_FAST`.

Options (`CFLAGS`):
- `-DFAST_PD`: pre-decoding (`USE_FAST=pd`).
- `-DFAST_PD_SIZE=<bytes>`: memory for decoded blocks, default 2 MB. Pre-decoding also needs RAM/32 bytes (RAM/16 on 64-bit hosts) for its tables. If any of it can't be allocated, the fast path runs without pre-decoding.
- `-DFAST_VERIFY`: redo every instruction in the interpreter and compare (slow; for testing).

Pre-built binaries: [here](https://github.com/hchunhui/tiny386/releases)

## Usage

- Prepare an ini file
```ini
[pc]
; set path to BIOS and VGA BIOS
bios = bios.bin
vga_bios = vgabios.bin

; set memory size and VGA memory size
mem_size = 32M
vga_mem_size = 2M

; fda/fdb for floppy disks (optional)
fda = floppy.img

; hda/hdb/hdc/hdd for hard disks (optional)
; cda/cdb/cdc/cdd for CD-ROM disks (optional)
hda = win95.img
cdb = win95_cd.iso

; "fill_cmos" fixes "MS-DOS compatibility mode" in win9x, but it breaks winNT...
fill_cmos = 1

; force 8-dot mode (640 pixel wide in text mode) if set to 1
vga_force_8dm = 0

[display]
width = 720
height = 480

[cpu]
; gen = 3/4/5/6, for 386/486/586/686
gen = 3
; fpu = 0/1, to disable/enable x87
fpu = 0
```
- Run
```sh
./tiny386 config.ini
./tiny386 -kvm config.ini  # run with KVM (build with `make USE_CPUABS=y`)
```

For rawdraw and SDL port:
Press "Ctrl + ]" to grab/ungrab the keyboard and mouse. Press "Ctrl + [" to show/hide OSD (On Screen Display). In OSD mode, the floppy/CD-ROM disk can be changed on the fly.

## ESP32 port
Supported boards:

With ESP-IDF 5.2.x:
- JC3248W535 (ESP32-S3, 480x320)
- [Elecrow CrowPanel Advance 7.0" HMI](https://github.com/Elecrow-RD/CrowPanel-Advance-HMI-ESP32-AI-Display) (ESP32-S3, 800x480)

With ESP-IDF 6.0.x (experimental):
- JC4880P443 (ESP32-P4 Rev1.3 360MHz, 800x480)

### Build and Flash
You can find the pre-built flash image `esp/flash_image_JC3248W535.bin` from [here](https://github.com/hchunhui/tiny386/releases).
The pre-built image can be flashed directly to offset 0.

Online flasher for esp chips: https://espressif.github.io/esptool-js

To build and flash manually:
```sh
scripts/build.sh patch_idf  # apply patches to ESP-IDF 5.2.x
#scripts/build.sh patch_idf_60  # apply patches to ESP-IDF 6.0.x
make prepare
cd esp
idf.py -DBOARD=jc3248w535 update-dependencies build  # or -DBOARD=elecrow7s3
idf.py flash
```

### Configure
All files should be put in a SD card with FAT/exFAT file system. The ini file should be `tiny386.ini` and put in the root directory.
Please refer to `esp/tiny386.ini`.

Alternative usage: `bios.bin` `vgabios.bin` `vmlinux.bin` and `linuxstart.bin` can be put in corresponding flash partition. Other files can be put in the `storage` flash partition. Please refer to `esp/partition.csv`.

### Keyboard/Mouse Input

- Forward over WIFI

`wifikbd` is used to forward keyboard/mouse events to the dev board over WIFI:
```
(ESP32-S3 board: listen on TCP port 9999) <--- WIFI ---> AP <--- WIFI/Wire ---> (PC: ./wifikbd esp_board_addr 9999)
```

- USB hid (experimental)

Add the following config:
```
[esp]
enable_usb = 1
```

Note: DO NOT enable USB and WIFI at the same time on ESP32-S3, due to insufficient memory.

More info, see [here](https://github.com/hchunhui/tiny386/pull/4).

## Troubleshooting

### "0 bytes of memory" during Windows 95 setup
Use "setup /im" to bypass memory check.

### "protection error" during Windows 95 startup
Use [patcher9x](https://github.com/JHRobotics/patcher9x).

### NE2000 doesn't work
Manually set the IRQ to 9(or 2).

### freeze during Windows NT4/2000/XP startup
Use `fill_cmos = 0` in the config ini file.

## ESP32 handheld ports

This tree is based on [Tiny386](https://github.com/hchunhui/tiny386) (BSD-3-Clause)
with bare-metal ESP32 handheld ports added for running MS-DOS games from an SD card:

| Board | SoC | Display | Notes |
|---|---|---|---|
| `jc4880p443` | ESP32-P4 rev v3.x | 800×480 ST7701, 2-lane MIPI DSI | 16 MB flash, SDMMC TF card, USB-Serial/JTAG keyboard |
| `jc4827w543` | ESP32-S3-N4R8 | 480×272 QSPI NV3041A | 4 MB flash, SD over SPI3, boots from SD only |
| `xiao` | ESP32-S3 | serial terminal | bench/debug |
| `jc3248w535`, `elecrow7s3` | ESP32-S3 | esp_lcd panels | upstream boards |

The carrier PCB (3x4 key matrix + joystick header), the full P1/JP1 pinout and
the FreeCAD/3MF case are in [hardware/README.md](hardware/README.md).

Photos (assembled unit, the touch menu with the battery reading in the status
line, and the internals running a game):

![Assembled handheld](hardware/photos/assembled.jpg)

| Boot menu | Inside |
|---|---|
| ![Boot menu](hardware/photos/boot-menu.jpg) | ![Inside](hardware/photos/internals.jpg) |

Build (ESP32-P4, ESP-IDF 6.0):

```sh
source ~/esp/esp-idf-6.0/export.sh
cd esp
idf.py -DBOARD=jc4880p443 build
```

The P4 port needs the IDF patch in `esp/esp-idf-6.0.patch`
(`IDF_PATH=... scripts/build.sh patch_idf_60`). ESP32-S3 boards build with IDF 5.x
using `esp/esp-idf.patch`.

P4-specific notes:

- Chips from rev v3.0 need `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=n` and a minimum
  revision of v3.1. The v1-era configuration crashes the second-stage bootloader
  with an illegal instruction on rev v3.2.
- The DSI PHY reference clock must use the rev3 default (`phy_clk_src = 0`).
  The legacy `MIPI_DSI_PHY_CLK_SRC_DEFAULT` maps to PLL_F20M, which the rev3 HAL
  rejects with `abort()`.
- DOS/VGA pictures are 640×400 (text mode 3 is forced to 8-dot cells; mode 13h is
  320×200 doubled). `LCD_FILL_PPA` stretches the picture to the portrait 480×800
  panel with the PPA scaler. The PPA scale step is 1/16, so the 640→800 stretch
  is 1.1875 (475 of 480 columns), leaving a few black columns at the right edge.
- The SD card holds `bios.bin`, `vgabios.bin`, `tiny386.ini` and the disk images.
- At boot, a missing `cdb = /sdcard/paldos.iso` is inserted into `[pc]`;
  every other key and comment is left untouched, and the pre-edit file is
  saved as `tiny386.cdb.bak`.
- While the boot menu is visible, a small file console is available on
  USB-Serial/JTAG. From the host run `tools/sdctl.py ls /`,
  `tools/sdctl.py get /tiny386.ini tiny386.ini`,
  `tools/sdctl.py put tiny386.ini /tiny386.ini`, or `cat`/`rm`/`free`/
  `reboot`. The console is stopped when a game starts, so edit at the menu
  and reboot to apply. Close `idf.py monitor` first (the script needs the
  port); it needs `pyserial`.
- The WiFi web-UI code is present but disabled (`web = 0` in `[esp]`) on
  this board: the ESP32-C6 hosted link passes ARP/DHCP but not unicast
  ICMP/TCP, so the AP starts but `http://192.168.4.1` is unreachable.
  Set `web = 1` only after fixing the C6/host data path.
- A small `N FPS` counter is drawn in the top-left corner of the picture
  (LCD_FPS_OVERLAY), updated once per second.
- In game, a vertical swipe on the right half of the screen changes the volume
  by 10% per swipe (up = louder); the left half does the same for the backlight
  (10-100%). No on-screen indicator. Default volume is 50%.
- Serial keyboard: type into `idf.py monitor`. DOS has a 15-character keyboard
  buffer, so enter `D:\PAL.BAT` rather than a longer path. Injected keys are held
  down for 80 ms before the break is sent; games that watch a make/break flag
  instead of polling the BIOS buffer (PAL) need this.
- Touch boot menu (GT911 on I2C0, SDA 7/SCL 8): choose PAL or FD2. Once DOS
  shows `C:\>`, the firmware types `D:\PAL.BAT` or `D:\FD2` for the selected
  game. Those batch files live on the games disk image.
- Power and battery: a 1S Li-ion feeds the IP5306 charger + 5V boost. The third
  key (SW3, IP5306 KEY) is the power key: short press on, hold ~10 s off; any
  USB connection keeps the board powered, so unplug both Type-C ports first.
  `battery.c` samples a 10k/10k divider on GPIO51/ADC2_CH2 and draws the charge
  percentage at the top-right of the picture (green >= 50%, yellow 20-49%,
  red < 20%). The boot menu status line shows the same reading as `BAT nn%`.
- Gamepad: the 3x4 matrix (Up/Down/Left/Right, A/B/C/D, Select/OK/L2/R2) and a
  M5Stack Unit Joystick2 hall-effect stick feed the PS/2 keyboard. The stick is
  an I2C device (`0x63`) on the shared ES8311/GT911 bus, wired to P1 pin 23
  (SDA/GPIO7) and pin 25 (SCL/GPIO8) and powered from 5V; pinout and carrier
  PCB are in [hardware/README.md](hardware/README.md). Defaults are D-pad and
  stick = arrow keys, A = Enter, B = Esc, C = Space, D = Ctrl, Select = F1,
  OK = Enter, L2 = Shift, R2 = Tab. Holding a key repeats it. With
  `Mouse = 1` the stick moves the PS/2 mouse instead; `MouseL`/`MouseR`
  choose the click buttons (default OK/L2, which then stop sending their
  keyboard key), and the D-pad still sends arrows. With `ShopCycle = 1`,
  holding the stick button walks through Shift/Ctrl/Alt + F1..F10 (~200 ms per
  combo) for keyboard-only hidden shops.
  The schematic labels A/B/X/Y, where X/Y are C/D here.
  In the boot menu, D-pad left/right or the stick's left/right scrolls the
  cards, and any action button starts the centered game; touch still works.
  The stick uses a 4% radial deadzone with the module's factory 12-bit
  calibration (raw 16-bit readout fallback).
- The game list comes from `/sdcard/menu.ini` (built-in PAL/FD2 entries are
  used when the file is missing):

  ```ini
  [game1]
  title = PAL
  cmd = D:\PAL.BAT
  thumb = /sdcard/menu/pal_thumb.raw
  ; gamepad overrides; every entry is optional and defaults to these values
  ; Mouse = 0
  ; ShopCycle = 0
  ; Up = Up
  ; Down = Down
  ; Left = Left
  ; Right = Right
  ; A = Enter
  ; B = Esc
  ; C = Space
  ; D = Ctrl
  ; Select = F1
  ; OK = Enter
  ; L2 = Shift
  ; R2 = Tab
  ; MouseL = OK
  ; MouseR = L2

  [game2]
  title = FD2
  cmd = D:\FD2
  thumb = /sdcard/menu/fd2_thumb.raw

  [gamepad]
  ; Unit Joystick2 reads 0/0 on this board; set 1 to flip an axis
  ; InvertX = 0
  ; InvertY = 0
  ; radial deadzone, percent of full scale (0-50)
  ; Deadzone = 4
  ```

  `cmd` is typed once DOS shows its prompt (Enter is appended). Adding a game
  needs one `[gameN]` block plus a thumbnail; no firmware change. Key values
  accept `Enter`, `Esc`, `Space`, `Ctrl`, `Shift`, `Alt`, `Tab`, `F1`-`F12`,
  letters/digits, `Up`/`Down`/`Left`/`Right`, `Home`/`End`/`PgUp`/`PgDn`/
  `Ins`/`Del`, punctuation, `None`, or a raw PS/2 set-1 scancode (`0x1C`).
  Alongside C/D, the schematic names X/Y and L1/R1 are accepted.
  `ShopCycle = 1` makes the stick's push button walk through
  Shift+F1..F10, Ctrl+F1..F10 then Alt+F1..F10 while held (release stops it);
  per-game key remaps and `Mouse = 1` work as usual. The global `[gamepad]`
  section also takes `Deadzone` (radial, percent of full scale, 0-50, default
  4) and `InvertX`/`InvertY`.
- Each card shows the title above a scaled thumbnail; the cards scroll
  horizontally with drag, fling and snap. The
  strip is pre-rendered in PSRAM once, so a scroll frame is a single DMA
  blit and stays smooth with many games. Put a 380x214 RGB565 thumbnail at
  `/sdcard/menu/<name>_thumb.raw`, written by `scripts/menu_bg.py <image>
  <out.raw>` (the script also writes a full 800x480 background, unused by
  the scrolling menu).

`esp/main/fb_dos.img` (a built-in bootable DOS disk used by some S3 boards) is not
distributed with this repository; without it those boards build with SD-only boot.

Attribution:

- `esp/main/fb_bios.bin` / `fb_vga.bin` are SeaBIOS/VGABIOS builds (LGPL-3), built
  with the scripts in this repository.
- The ST7701 init sequence is based on
  [csvke/esp32_p4_jc4880p433c_bsp](https://github.com/csvke/esp32_p4_jc4880p433c_bsp)
  (Apache-2.0) and Espressif's `esp_lcd`; the NV3041A init table comes from the
  JC4827W543N factory firmware.
- The emulator core and the rest of the project remain BSD-3-Clause, see `LICENSE`.

## License
The cpu emulator and the project as a whole are both licensed under the BSD-3-Clause license.

Adlib emulation is an optional part of the project, and it requires the library fmopl which is licensed under the LGPL.
Use `make USE_FMOPL=n` to build without adlib emulation.

SeaBIOS is distributed under the GNU LGPL-3 license.

Some parts ported from QEMU/TinyEMU are under the MIT license.
