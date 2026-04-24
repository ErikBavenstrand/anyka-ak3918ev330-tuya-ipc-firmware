# Anyka AK3918EV330 Tuya IPC Firmware — Local RTSP Mod

Patched firmware for a Tuya-based peephole camera that enables local-only RTSP streaming without cloud dependency. Insert an SD card, power on, and the camera streams locally — no Tuya account or internet required.

## Hardware

| Property | Value |
|----------|-------|
| SoC | Anyka AK3918EV330 (ARM926EJ-S, 708MHz) |
| RAM | 64MB DDR2 |
| Flash | 8MB SPI NOR |
| Sensor | SmartSens SC2336 (1920x1080, MIPI 2-lane) |
| WiFi | Altobeam ATBM6031 (USB, 802.11b/g/n) |
| Firmware | WZ132-IPC, Tuya IoT SDK v5.3.41 |
| Kernel | Linux 4.4.192 |

## What It Does

The stock firmware requires a Tuya cloud connection before starting the RTSP video stream. This mod patches the `anyka_ipc` binary to:

1. **Skip the cloud wait loop** — RTSP starts immediately without waiting for Tuya MQTT
2. **Skip Tuya P2P streaming init** — avoids crashes from uninitialized cloud ring buffers
3. **Block Tuya DNS** — sinkhole prevents any cloud communication
4. **Preserve all local features** — RTSP, ONVIF, video, IR day/night switching

## Stream URLs

```
Main (1080p): rtsp://<camera-ip>:8554/stream0
Sub (360p):   rtsp://<camera-ip>:8554/stream1
```

## Installation

1. Format a microSD card as **FAT32**
2. Copy the contents of `sdcard/` to the root of the SD card
3. Insert into the camera
4. Power cycle

The camera exploits a factory test mode: `cmd_serverd` detects `tuya_test_wifi.txt` on the SD card and runs our launcher script instead of the stock `anyka_ipc`.

**To revert**: remove the SD card and reboot. Original firmware runs normally.

## Repository Structure

```
├── README.md
└── sdcard/                          ← copy contents to FAT32 SD card
    └── tuya_test/
        ├── tuya_test_wifi.txt       ← empty flag file (triggers test mode)
        └── code/
            ├── anyka_ipc            ← patched binary
            ├── anyka_ipc.c          ← Ghidra decompiled source (reference)
            └── tuya_test_ipc        ← launcher script
```

## Binary Patches

Two patches applied to the original `anyka_ipc` (2,545,560 bytes, MD5: `45c1036d`):

### Patch 1: Skip network wait loop

```
Address:     0x0007e4d0
File offset: 0x0006e4d0
Original:    0a (beq — skip loop only if connected)
Patched:     ea (b — always skip loop)
```

The stock firmware blocks here until Tuya MQTT connects:
```c
while (DAT_0028d1ac != 1) {
    sleep(1);
    printf("net is not connect\n");
}
```

### Patch 2: Skip Tuya cloud streaming init

```
Address:     0x0007e4f4
File offset: 0x0006e4f4
Original:    e3a00000 (mov r0, #0)
Patched:     ea000031 (b 0x0007e5c0 — jump to rtsp_start)
```

Skips `tuya_ipc_ring_buffer_open`, `pwl_av_start_video` (cloud path), P2P transfer, cloud storage, and jumps directly to `rtsp_start()` and `CreateOnvif()`.

## Launcher Script

`tuya_test_ipc` does:
1. Sets up DNS sinkhole (bind-mounts `/tmp/hosts` over `/etc/hosts`)
2. Runs the patched `anyka_ipc` from SD card
3. Starts the watchdog daemon
4. Starts WiFi driver and network management

## Boot Sequence

```
1. Power on → U-Boot → Kernel
2. main.sh: loads kernel modules, starts FTP/telnet
3. cmd_serverd: finds tuya_test_wifi.txt on SD → creates /tmp/tuya_test_wifi.txt
4. service.sh: sees flag → mounts SD → runs /mnt/tuya_test/code/tuya_test_ipc
5. tuya_test_ipc: DNS sinkhole → patched anyka_ipc → daemon → WiFi
6. anyka_ipc: video init → skips cloud wait → rtsp_start() → ONVIF
7. RTSP available on port 8554
```

## Security Notes

- **RTSP is unauthenticated** — the Anyka SDK RTSP server has no auth support. Isolate the camera on a VLAN.
- **Telnet/FTP** use root password (default: `cloud`). Change with `passwd` via telnet.
- **ONVIF** uses credentials from `/etc/config/anyka_cfg.ini` (`user`/`secret`, default: `admin`/`admin`).
- **Speaker volume** can be lowered via `play_vol` in `/etc/config/bwl.conf`.

## Disclaimer

This repository documents firmware modification of a personally-owned device for enabling local-only operation. For authorized use only.
