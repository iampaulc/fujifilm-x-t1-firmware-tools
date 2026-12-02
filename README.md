# Fujifilm X-T1 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-T1** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FWUP0005.DAT` (v5.82, 42.60 MB)
- **SHA-256**: `4cf56ba6abb4298a844422c016289228bb0acce0a2ae2c6755c05fffb38e92db`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x780400` | `0x86f3b4` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x38025c.bin` | `0x38025c` | 32-bit | `0xeff120` | `0x10bb158` | 1 | `decompiled/stream_01_0x38025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0005.DAT
node open-camera-firmware.mjs unpack FWUP0005.DAT unpacked/
```
