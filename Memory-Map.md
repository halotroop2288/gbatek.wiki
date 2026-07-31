# Memory Map

## General Internal Memory

| Start Address | End Address  | Size         | Type                   | Description                                   |
| ------------- | ------------ | ------------ | ---------------------- | --------------------------------------------- |
| `0x00000000`  | `0x00003FFF` | `0x00004000` | `BIOS`                 | System ROM (16 KBytes)                        |
| `0x00004000`  | `0x01FFFFFF` | `0x01FFC000` | `[0x01_FFC000]u8`      |                                               |
| `0x02000000`  | `0x0203FFFF` | `0x00040000` | `WRAM`                 | On-board Work RAM (256 KBytes), 2 Wait        |
| `0x02040000`  | `0x02FFFFFF` | `0x00FC0000` | `[0x00_FC0000]u8`      |                                               |
| `0x03000000`  | `0x03007FFF` | `0x00008000` | `WRAM`                 | On-chip Work RAM (32 KBytes)                  |
| `0x03008000`  | `0x03FFFFFF` | `0x00FF8000` | `[0x00_FF8000]u8`      |                                               |
| `0x04000000`  | `0x04700003` | `0x07000004` | `I/O Registers`        | [I/O Registers](#io-map)                      |
| `0x04700405`  | `0x04FFFFFF` | `0x008FFBFC` | `[0x008FFBFC]u8`       |                                               |

## Internal Display Memory

| Start Address | End Address  | Size         | Type                   | Description                                   |
| ------------- | ------------ | ------------ | ---------------------- | --------------------------------------------- |
| `0x05000000`  | `0x050003FF` | `0x00000400` | `PaletteRAM`           | BG/OBJ Palette RAM (1 Kbyte)                  |
| `0x05000400`  | `0x05FFFFFF` | `0x00FFFC00` | `[0x00_FFFC00]u8`      |                                               |
| `0x06000000`  | `0x06017FFF` | `0x00018000` | `VRAM`                 | Video RAM (96 KBytes)                         |
| `0x06018000`  | `0x06FFFFFF` | `0x00FE8000` | `[0x00_FE8000]u8`      |                                               |
| `0x07000000`  | `0x070003FF` | `0x00000400` | `OAM`                  | OBJ Attributes (1 Kbyte)                      |
| `0x07000400`  | `0x07FFFFFF` | `0x00FFFC00` | `[0x00_FFFC00]u8`      |                                               |

## External Memory (Game Pak)

| Start Address | End Address  | Size         | Type                   | Description                                   |
| ------------- | ------------ | ------------ | ---------------------- | --------------------------------------------- |
| `0x08000000`  | `0x09FFFFFF` | `0x02000000` | `WSROM`                | Maximum 32MB, Wait State 0                    |
| `0x0A000000`  | `0x0BFFFFFF` | `0x02000000` | `WSROM`                | Maximum 32MB, Wait State 1                    |
| `0x0C000000`  | `0x0DFFFFFF` | `0x02000000` | `WSROM`                | Maximum 32MB, Wait State 2                    |
| `0x0E000000`  | `0x0E00FFFF` | `0x00010000` | `SRAM`                 | Maximum 64 KBytes, 8-bit Bus width            |
| `0x0E010000`  | `0x0FFFFFFF` | `0x01FF0000` | `[0x01_FF0000]u8`      |                                               |

## Unused Memory Area

| Start Address | End Address  | Size         | Type                   | Description                                   |
| ------------- | ------------ | ------------ | ---------------------- | --------------------------------------------- |
| `0x10000000`  | `0xFFFFFFFF` | `0xF0000000` | `[0xF000_0000]u8`      | upper 4 bits of address bus unused            |

# I/O Map

## [LCD I/O Registers](./LCD-IO-Register-Structs)

<details>
  <summary>LCD I/O Registers</summary>

| Start Address | End Address  | Size   | Type                   | Description                                  |
| ------------- | ------------ | ------ | ---------------------- | -------------------------------------------- |
| `0x04000000`  | `0x04000001` | `0x02` | [`DISPCNT` (`u16`)](./LCD-IO-Register-Structs#dispcnt-u16) | LCD Control |
| `0x04000002`  | `0x04000003` | `0x02` | [`GREEN_SWAP` (`u16`)](./LCD-IO-Register-Structs#green_swap-u16) | Undocumented - Green Swap |
| `0x04000004`  | `0x04000005` | `0x02` | [`DISPSTAT` (`u16`)](./LCD-IO-Register-Structs#dispstat-u16) | General LCD Status (STAT, LYC) |
| `0x04000006`  | `0x04000007` | `0x02` | [`VCOUNT` (`u16`)](./LCD-IO-Register-Structs#vcount-u16) | Vertical Counter (LY) |
| `0x04000008`  | `0x04000009` | `0x02` | [`BG0CNT` (`u16`)](./LCD-IO-Register-Structs#bg0cnt-bg1cnt-bg2cnt-bg3cnt-u16) | BG0 Control |
| `0x0400000A`  | `0x0400000B` | `0x02` | [`BG1CNT` (`u16`)](./LCD-IO-Register-Structs#bg0cnt-bg1cnt-bg2cnt-bg3cnt-u16) | BG1 Control |
| `0x0400000C`  | `0x0400000D` | `0x02` | [`BG2CNT` (`u16`)](./LCD-IO-Register-Structs#bg0cnt-bg1cnt-bg2cnt-bg3cnt-u16) | BG2 Control |
| `0x0400000E`  | `0x0400000F` | `0x02` | [`BG3CNT` (`u16`)](./LCD-IO-Register-Structs#bg0cnt-bg1cnt-bg2cnt-bg3cnt-u16) | BG3 Control |
| `0x04000010`  | `0x04000011` | `0x02` | [`BG0HOFS` (`u16`)](./LCD-IO-Register-Structs#bg0hofs-bg1hofs-bg2hofs-bg3hofs-u16) | BG0 X-Offset |
| `0x04000012`  | `0x04000013` | `0x02` | [`BG0VOFS` (`u16`)](./LCD-IO-Register-Structs#bg0vofs-bg1vofs-bg2vofs-bg3vofs-u16) | BG0 Y-Offset |
| `0x04000014`  | `0x04000015` | `0x02` | [`BG1HOFS` (`u16`)](./LCD-IO-Register-Structs#bg0hofs-bg1hofs-bg2hofs-bg3hofs-u16) | BG1 X-Offset |
| `0x04000016`  | `0x04000017` | `0x02` | [`BG1VOFS` (`u16`)](./LCD-IO-Register-Structs#bg0vofs-bg1vofs-bg2vofs-bg3vofs-u16) | BG1 Y-Offset |
| `0x04000018`  | `0x04000019` | `0x02` | [`BG2HOFS` (`u16`)](./LCD-IO-Register-Structs#bg0hofs-bg1hofs-bg2hofs-bg3hofs-u16) | BG2 X-Offset |
| `0x0400001A`  | `0x0400001B` | `0x02` | [`BG2VOFS` (`u16`)](./LCD-IO-Register-Structs#bg0vofs-bg1vofs-bg2vofs-bg3vofs-u16) | BG2 Y-Offset |
| `0x0400001C`  | `0x0400001D` | `0x02` | [`BG3HOFS` (`u16`)](./LCD-IO-Register-Structs#bg0hofs-bg1hofs-bg2hofs-bg3hofs-u16) | BG3 X-Offset |
| `0x0400001E`  | `0x0400001F` | `0x02` | [`BG3VOFS` (`u16`)](./LCD-IO-Register-Structs#bg0vofs-bg1vofs-bg2vofs-bg3vofs-u16) | BG3 Y-Offset |
| `0x04000020`  | `0x04000021` | `0x02` | [`BG2PA` (`u16`)](./LCD-IO-Register-Structs#bg2pa-bg3pa-u16) | BG2 Rotation/Scaling Parameter A (dx) |
| `0x04000022`  | `0x04000023` | `0x02` | [`BG2PB` (`u16`)](./LCD-IO-Register-Structs#bg2pb-bg3pb-u16) | BG2 Rotation/Scaling Parameter B (dmx) |
| `0x04000024`  | `0x04000025` | `0x02` | [`BG2PC` (`u16`)](./LCD-IO-Register-Structs#bg2pc-bg3pc-u16) | BG2 Rotation/Scaling Parameter C (dy) |
| `0x04000026`  | `0x04000027` | `0x02` | [`BG2PD` (`u16`)](./LCD-IO-Register-Structs#bg2pd-bg3pd-u16) | BG2 Rotation/Scaling Parameter D (dmy) |
| `0x04000028`  | `0x0400002B` | `0x04` | [`BG2X` (`u32`)](./LCD-IO-Register-Structs#bg2x-bg3x-u32) | BG2 Reference Point X-Coordinate |
| `0x0400002C`  | `0x0400002F` | `0x04` | [`BG2Y` (`u32`)](./LCD-IO-Register-Structs#bg2y