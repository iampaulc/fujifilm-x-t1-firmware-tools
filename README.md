# fujifilm-x-t1-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T1** (`FWUP0005.DAT`, v5.82).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T1** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0005.DAT` (v5.82, 42.60 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `4cf56ba6abb4298a844422c016289228bb0acce0a2ae2c6755c05fffb38e92db` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x780400` | `0x86f3b4` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x38025c.bin` | `0x38025c` | 32-bit | `0xeff120` | `0x10bb158` | 1 | `decompiled/stream_01_0x38025c.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0005.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0005.DAT
node open-camera-firmware.mjs unpack FWUP0005.DAT unpacked/
```
