# Nikon D7500 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Gen 2 container decryption (`0x20` digest + `0x20` spaces + 3-table XOR), CRC-16 (`0x1021`) verification, and **Ghidra 12.2 C decompilation (15273 functions)** for the **Nikon D7500** (`D7500_0112.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **PARTIAL (READ-ONLY)** — Gen 2 (`0x00..0x20` header digest unverified for re-signing)
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `D7500_0112.bin` (24.85 MB)
- **SHA-256**: `47e795e1164d4fcd45d53db48d618979053b57d757ec5d213e1bb211809ba0ee`
- **Package CRC-16**: `0x637d` (OK)
- **Modules**: `a1450_011100.bin`, `_wma_ver01.11.00`, `b1450_112.bin`
- **Ghidra 12.2 Decompilation**: **15273 functions** exported (`decompiled/b1450_112.c.gz`).

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (`b1450_112.c.gz` + `functions_index.txt`) |
| `README.md` | Firmware summary, module map, and quick usage |

## Quick Usage

```bash
node open-camera-firmware.mjs info D7500_0112.bin
node open-camera-firmware.mjs unpack D7500_0112.bin unpacked/
```
