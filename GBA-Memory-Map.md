# Memory Map

## General Internal Memory

| Start Address | End Address  | Size (bytes) | Type                   | Description                                   |
| ------------- | ------------ | -----------: | ---------------------- | --------------------------------------------- |
| `0x00000000`  | `0x00003FFF` | `0x00004000` | `BIOS`                 | System ROM (16 KBytes)                        |
| `0x00004000`  | `0x01FFFFFF` | `0x01FFC000` | `[0x01_FFC000]u8`      |                                               |
| `0x02000000`  | `0x0203FFFF` | `0x00040000` | `WRAM`                 | On-board Work RAM (256 KBytes), 2 Wait        |
| `0x02040000`  | `0x02FFFFFF` | `0x00FC0000` | `[0x00_FC0000]u8`      |                                               |
| `0x03000000`  | `0x03007FFF` | `0x00008000` | `WRAM`                 | On-chip Work RAM (32 KBytes)                  |
| `0x03008000`  | `0x03FFFFFF` | `0x00FF8000` | `[0x00_FF8000]u8`      |                                               |
| `0x04000000`  | `0x04700003` | `0x07000004` | `I/O Registers`        | [I/O Registers](#io-map)                      |
| `0x04700405`  | `0x04FFFFFF` | `0x008FFBFC` | `[0x008FFBFC]u8`       |                                               |

## Internal Display Memory

| Start Address | End Address  | Size (bytes) | Type                   | Description                                   |
| ------------- | ------------ | -----------: | ---------------------- | --------------------------------------------- |
| `0x05000000`  | `0x050003FF` | `0x00000400` | `PaletteRAM`           | BG/OBJ Palette RAM (1 Kbyte)                  |
| `0x05000400`  | `0x05FFFFFF` | `0x00FFFC00` | `[0x00_FFFC00]u8`      |                                               |
| `0x06000000`  | `0x06017FFF` | `0x00018000` | `VRAM`                 | Video RAM (96 KBytes)                         |
| `0x06018000`  | `0x06FFFFFF` | `0x00FE8000` | `[0x00_FE8000]u8`      |                                               |
| `0x07000000`  | `0x070003FF` | `0x00000400` | `OAM`                  | OBJ Attributes (1 Kbyte)                      |
| `0x07000400`  | `0x07FFFFFF` | `0x00FFFC00` | `[0x00_FFFC00]u8`      |                                               |

## External Memory (Game Pak)

| Start Address | End Address  | Size (bytes) | Type                   | Description                                   |
| ------------- | ------------ | -----------: | ---------------------- | --------------------------------------------- |
| `0x08000000`  | `0x09FFFFFF` | `0x02000000` | `WSROM`                | Maximum 32MB, Wait State 0                    |
| `0x0A000000`  | `0x0BFFFFFF` | `0x02000000` | `WSROM`                | Maximum 32MB, Wait State 1                    |
| `0x0C000000`  | `0x0DFFFFFF` | `0x02000000` | `WSROM`                | Maximum 32MB, Wait State 2                    |
| `0x0E000000`  | `0x0E00FFFF` | `0x00010000` | `SRAM`                 | Maximum 64 KBytes, 8-bit Bus width            |
| `0x0E010000`  | `0x0FFFFFFF` | `0x01FF0000` | `[0x01_FF0000]u8`      |                                               |

## Unused Memory Area

| Start Address | End Address  | Size (bytes) | Type                   | Description                                   |
| ------------- | ------------ | -----------: | ---------------------- | --------------------------------------------- |
| `0x10000000`  | `0xFFFFFFFF` | `0xF0000000` | `[0xF000_0000]u8`      | upper 4 bits of address bus unused            |

# I/O Map

## [LCD I/O Registers](./LCD-IO-Register-Structs)

<details>
  <summary>LCD I/O Registers</summary>

| Start Address | End Address  | Size (bytes) | Type                   | Description                                  |
| ------------- | ------------ | -----------: | ---------------------- | -------------------------------------------- |
| `0x04000000`  | `0x04000001` | `0x00000002` | [`DISPCNT` (`u16`)](./LCD-IO-Register-Structs#dispcnt-u16) | LCD Control |
| `0x04000002`  | `0x04000003` | `0x00000002` | [`GREEN_SWAP` (`u16`)](./LCD-IO-Register-Structs#green_swap-u16) | Undocumented - Green Swap |
| `0x04000004`  | `0x04000005` | `0x00000002` | [`DISPSTAT` (`u16`)](./LCD-IO-Register-Structs#dispstat-u16) | General LCD Status (STAT, LYC) |
| `0x04000006`  | `0x04000007` | `0x00000002` | [`VCOUNT` (`u16`)](./LCD-IO-Register-Structs#vcount-u16) | Vertical Counter (LY) |
| `0x04000008`  | `0x04000009` | `0x00000002` | [`BG0CNT` (`u16`)](./LCD-IO-Register-Structs#bg0cnt-bg1cnt-bg2cnt-bg3cnt-u16) | BG0 Control |
| `0x0400000A`  | `0x0400000B` | `0x00000002` | [`BG1CNT` (`u16`)](./LCD-IO-Register-Structs#bg0cnt-bg1cnt-bg2cnt-bg3cnt-u16) | BG1 Control |
| `0x0400000C`  | `0x0400000D` | `0x00000002` | [`BG2CNT` (`u16`)](./LCD-IO-Register-Structs#bg0cnt-bg1cnt-bg2cnt-bg3cnt-u16) | BG2 Control |
| `0x0400000E`  | `0x0400000F` | `0x00000002` | [`BG3CNT` (`u16`)](./LCD-IO-Register-Structs#bg0cnt-bg1cnt-bg2cnt-bg3cnt-u16) | BG3 Control |
| `0x04000010`  | `0x04000011` | `0x00000002` | [`BG0HOFS` (`u16`)](./LCD-IO-Register-Structs#bg0hofs-bg1hofs-bg2hofs-bg3hofs-u16) | BG0 X-Offset |
| `0x04000012`  | `0x04000013` | `0x00000002` | [`BG0VOFS` (`u16`)](./LCD-IO-Register-Structs#bg0vofs-bg1vofs-bg2vofs-bg3vofs-u16) | BG0 Y-Offset |
| `0x04000014`  | `0x04000015` | `0x00000002` | [`BG1HOFS` (`u16`)](./LCD-IO-Register-Structs#bg0hofs-bg1hofs-bg2hofs-bg3hofs-u16) | BG1 X-Offset |
| `0x04000016`  | `0x04000017` | `0x00000002` | [`BG1VOFS` (`u16`)](./LCD-IO-Register-Structs#bg0vofs-bg1vofs-bg2vofs-bg3vofs-u16) | BG1 Y-Offset |
| `0x04000018`  | `0x04000019` | `0x00000002` | [`BG2HOFS` (`u16`)](./LCD-IO-Register-Structs#bg0hofs-bg1hofs-bg2hofs-bg3hofs-u16) | BG2 X-Offset |
| `0x0400001A`  | `0x0400001B` | `0x00000002` | [`BG2VOFS` (`u16`)](./LCD-IO-Register-Structs#bg0vofs-bg1vofs-bg2vofs-bg3vofs-u16) | BG2 Y-Offset |
| `0x0400001C`  | `0x0400001D` | `0x00000002` | [`BG3HOFS` (`u16`)](./LCD-IO-Register-Structs#bg0hofs-bg1hofs-bg2hofs-bg3hofs-u16) | BG3 X-Offset |
| `0x0400001E`  | `0x0400001F` | `0x00000002` | [`BG3VOFS` (`u16`)](./LCD-IO-Register-Structs#bg0vofs-bg1vofs-bg2vofs-bg3vofs-u16) | BG3 Y-Offset |
| `0x04000020`  | `0x04000021` | `0x00000002` | [`BG2PA` (`u16`)](./LCD-IO-Register-Structs#bg2pa-bg3pa-u16) | BG2 Rotation/Scaling Parameter A (dx) |
| `0x04000022`  | `0x04000023` | `0x00000002` | [`BG2PB` (`u16`)](./LCD-IO-Register-Structs#bg2pb-bg3pb-u16) | BG2 Rotation/Scaling Parameter B (dmx) |
| `0x04000024`  | `0x04000025` | `0x00000002` | [`BG2PC` (`u16`)](./LCD-IO-Register-Structs#bg2pc-bg3pc-u16) | BG2 Rotation/Scaling Parameter C (dy) |
| `0x04000026`  | `0x04000027` | `0x00000002` | [`BG2PD` (`u16`)](./LCD-IO-Register-Structs#bg2pd-bg3pd-u16) | BG2 Rotation/Scaling Parameter D (dmy) |
| `0x04000028`  | `0x0400002B` | `0x00000004` | [`BG2X` (`u32`)](./LCD-IO-Register-Structs#bg2x-bg3x-u32) | BG2 Reference Point X-Coordinate |
| `0x0400002C`  | `0x0400002F` | `0x00000004` | [`BG2Y` (`u32`)](./LCD-IO-Register-Structs#bg2y-bg3y-u32) | BG2 Reference Point Y-Coordinate |
| `0x04000030`  | `0x04000031` | `0x00000002` | [`BG3PA` (`u16`)](./LCD-IO-Register-Structs#bg2pa-bg3pa-u16) | BG3 Rotation/Scaling Parameter A (dx) |
| `0x04000032`  | `0x04000033` | `0x00000002` | [`BG3PB` (`u16`)](./LCD-IO-Register-Structs#bg2pb-bg3pb-u16) | BG3 Rotation/Scaling Parameter B (dmx) |
| `0x04000034`  | `0x04000035` | `0x00000002` | [`BG3PC` (`u16`)](./LCD-IO-Register-Structs#bg2pc-bg3pc-u16) | BG3 Rotation/Scaling Parameter C (dy) |
| `0x04000036`  | `0x04000037` | `0x00000002` | [`BG3PD` (`u16`)](./LCD-IO-Register-Structs#bg2pd-bg3pd-u16) | BG3 Rotation/Scaling Parameter D (dmy) |
| `0x04000038`  | `0x0400003B` | `0x00000004` | [`BG3X` (`u32`)](./LCD-IO-Register-Structs#bg2x-bg3x-u32) | BG3 Reference Point X-Coordinate |
| `0x0400003C`  | `0x0400003F` | `0x00000004` | [`BG3Y` (`u32`)](./LCD-IO-Register-Structs#bg2y-bg3y-u32) | BG3 Reference Point Y-Coordinate |
| `0x04000040`  | `0x04000041` | `0x00000002` | [`WIN0H` (`u16`)](./LCD-IO-Register-Structs#win0h-win1h-u16) | Window 0 Horizontal Dimensions |
| `0x04000042`  | `0x04000043` | `0x00000002` | [`WIN1H` (`u16`)](./LCD-IO-Register-Structs#win0h-win1h-u16) | Window 1 Horizontal Dimensions |
| `0x04000044`  | `0x04000045` | `0x00000002` | [`WIN0V` (`u16`)](./LCD-IO-Register-Structs#win0v-win1v-u16) | Window 0 Vertical Dimensions |
| `0x04000046`  | `0x04000047` | `0x00000002` | [`WIN1V` (`u16`)](./LCD-IO-Register-Structs#win1v-win1v-u16) | Window 1 Vertical Dimensions |
| `0x04000048`  | `0x04000049` | `0x00000002` | [`WININ` (`u16`)](./LCD-IO-Register-Structs#winin-u16) | Inside of Window 0 and 1 |
| `0x0400004A`  | `0x0400004B` | `0x00000002` | [`WINOUT` (`u16`)](./LCD-IO-Register-Structs#winout-u16) | Inside of OBJ Window & Outside of Windows |
| `0x0400004C`  | `0x0400004D` | `0x00000002` | [`MOSAIC` (`u16`)](./LCD-IO-Register-Structs#mosaic-u16) | Mosaic Size |
| `0x0400004E`  | `0x0400004F` | `0x00000002` | `[0x0000_0002]u8` | |
| `0x04000050`  | `0x04000051` | `0x00000002` | [`BLDCNT` (`u16`)](./LCD-IO-Register-Structs#bldcnt-u16) | Color Special Effects Selection |
| `0x04000052`  | `0x04000053` | `0x00000002` | [`BLDALPHA` (`u16`)](./LCD-IO-Register-Structs#bldalpha-u16) | Alpha Blending Coefficients |
| `0x04000054`  | `0x04000055` | `0x00000002` | [`BLDY` (`u16`)](./LCD-IO-Register-Structs#bldy-u16) | Brightness (Fade-In/Out) Coefficient |
| `0x04000056`  | `0x0400005F` | `0x0000000A` | `[0x0000_000A]u8` | |

</details>

## Sound Registers

<details>
  <summary>Sound Registers</summary>

| Start Address | End Address  | Size (bytes) | Type                    | Description                                  |
| ------------- | -------------| -----------: | ----------------------- | -------------------------------------------- |
| `0x04000060`  | `0x04000061` | `0x00000002` | [`SOUND1CNT_L` (`u16`)](Sound-Register-Structs#sound1cnt_l-u16) | Channel 1 Sweep register (NR10) |
| `0x04000062`  | `0x04000063` | `0x00000002` | [`SOUND1CNT_H` (`u16`)](Sound-Register-Structs#sound1cnt_h-sound2cnt_h-u16) | Channel 1 Duty/Length/Envelope (NR11, NR12) |
| `0x04000064`  | `0x04000065` | `0x00000002` | [`SOUND1CNT_X` (`u16`)](Sound-Register-Structs#sound1cnt_x-sound2cnt_x-u16) | Channel 1 Frequency/Control (NR13, NR14)     |
| `0x04000066`  | `0x04000067` | `0x00000002` | `[0x0000_0002]u8`       | |
| `0x04000068`  | `0x04000069` | `0x00000002` | [`SOUND2CNT_L` (`u16`)](Sound-Register-Structs#sound1cnt_l-sound2cnt_l-u16) | Channel 2 Duty/Length/Envelope (NR21, NR22) |
| `0x0400006A`  | `0x0400006B` | `0x00000002` | `[0x0000_0002]u8` | |
| `0x0400006C`  | `0x0400006D` | `0x00000002` | [`SOUND2CNT_H` (`u16`)](Sound-Register-Structs#sound1cnt_h-sound2cnt_h-u16) | Channel 2 Frequency/Control (NR23, NR24) |
| `0x0400006E`  | `0x0400006F` | `0x00000002` | `[0x0000_0002]u8` | |
| `0x04000070`  | `0x04000071` | `0x00000002` | [`SOUND3CNT_L` (`u16`)](Sound-Register-Structs#sound3cnt_l-u16) | Channel 3 Stop/Wave RAM select (NR30) |
| `0x04000072`  | `0x04000073` | `0x00000002` | [`SOUND3CNT_H` (`u16`)](Sound-Register-Structs#soound3cnt_h-u16) | Channel 3 Length/Volume (NR31, NR32) |
| `0x04000074`  | `0x04000075` | `0x00000002` | [`SOUND3CNT_X` (`u16`)](Sound-Register-Structs#sound3cnt_x-u16) | Channel 3 Frequency/Control (NR33, NR34) |
| `0x04000076`  | `0x04000077` | `0x00000002` | `[0x0000_0002]u8` | |
| `0x04000078`  | `0x04000079` | `0x00000002` | [`SOUND4CNT_L` (`u16`)](Sound-Register-Structs#sound4cnt_l-u16) | Channel 4 Length/Envelope (NR41, NR42) |
| `0x0400007A`  | `0x0400007B` | `0x00000002` | `[0x0000_0002]u8` | |
| `0x0400007C`  | `0x0400007D` | `0x00000002` | [`SOUND4CNT_H` (`u16`)](Sound-Register-Structs#sound4cnt_h-u16) | Channel 4 Frequency/Control (NR43, NR44) |
| `0x0400007E`  | `0x0400007F` | `0x00000002` | `[0x0000_0002]u8`       |                                              |
| `0x04000080`  | `0x04000081` | `0x00000002` | [`SOUNDCNT_L` (`u16`)](Sound-Register-Structs#soundcnt_l-u16) | Control Stereo/Volume/Enable (NR50, NR51) |
| `0x04000082`  | `0x04000083` | `0x00000002` | [`SOUNDCNT_H` (`u16`)](Sound-Register-Structs#soundcnt_h-u16) | Control Mixing/DMA Control |
| `0x04000084`  | `0x04000085` | `0x00000002` | [`SOUNDCNT_X` (`u16`)](Sound-Register-Structs#soundcnt_x-u16) | Control Sound on/off (NR52) |
| `0x04000086`  | `0x04000087` | `0x00000002` | `[0x0000_0002]u8` | |
| `0x04000088`  | `0x04000089` | `0x00000002` | [`SOUNDBIAS` (`u16`)](Sound-Register-Structs#soundbias-u16) | Sound PWM Control                            |
| `0x0400008A`  | `0x0400008F` | `0x00000006` | `[0x0000_0006]u8` | |
| `0x04000090`  | `0x0400009F` | `0x00000010` | `[0x20]u8` | Channel 3 Wave Pattern RAM (2 banks!!) |
| `0x040000A0`  | `0x040000A3` | `0x00000004` | [`FIFO_A` (`u32`)](Sound-Register-Structs#fifo_a-u16) | Channel A FIFO, Data 0-3                     |
| `0x040000A4`  | `0x040000A7` | `0x00000004` | [`FIFO_B` (`u32`)](Sound-Register-Structs#fifo_b-u16) | Channel B FIFO, Data 0-3 |

</details>

## DMA Transfer Channels

<details>
  <summary>DMA Transfer Channels</summary>

| Start Address | End Address  | Size (bytes) | Type                    | Description                                  |
| ------------- | -------------| -----------: | ----------------------- | -------------------------------------------- |
| `0x040000A8`  | `0x040000AF` | `0x00000008` | `[0x0000_0008]u8`       |                                              |
| `0x040000B0`  | `0x040000B3` | `0x00000004` | `DMA0SAD` (`u32`)       | DMA 0 Source Address                         |
| `0x040000B4`  | `0x040000B7` | `0x00000004` | `DMA0DAD` (`u32`)       | DMA 0 Destination Address                    |
| `0x040000B8`  | `0x040000B9` | `0x00000002` | `DMA0CNT_L` (`u16`)     | DMA 0 Word Count                             |
| `0x040000BA`  | `0x040000BB` | `0x00000002` | `DMA0CNT_H` (`u16`)     | DMA 0 Control                                |
| `0x040000BC`  | `0x040000BF` | `0x00000004` | `DMA1SAD` (`u32`)       | DMA 1 Source Address                         |
| `0x040000C0`  | `0x040000C3` | `0x00000004` | `DMA1DAD` (`u32`)       | DMA 1 Destination Address                    |
| `0x040000C4`  | `0x040000C5` | `0x00000002` | `DMA1CNT_L` (`u16`)     | DMA 1 Word Count                             |
| `0x040000C6`  | `0x040000C7` | `0x00000002` | `DMA1CNT_H` (`u16`)     | DMA 1 Control                                |
| `0x040000C8`  | `0x040000CB` | `0x00000004` | `DMA2SAD` (`u32`)       | DMA 2 Source Address                         |
| `0x040000CC`  | `0x040000CF` | `0x00000004` | `DMA2DAD` (`u32`)       | DMA 2 Destination Address                    |
| `0x040000D0`  | `0x040000D1` | `0x00000002` | `DMA2CNT_L` (`u16`)     | DMA 2 Word Count                             |
| `0x040000D2`  | `0x040000D3` | `0x00000002` | `DMA2CNT_H` (`u16`)     | DMA 2 Control                                |
| `0x040000D4`  | `0x040000D7` | `0x00000004` | `DMA3SAD` (`u32`)       | DMA 3 Source Address                         |
| `0x040000D8`  | `0x040000DB` | `0x00000004` | `DMA3DAD` (`u32`)       | DMA 3 Destination Address                    |
| `0x040000DC`  | `0x040000DD` | `0x00000002` | `DMA3CNT_L` (`u16`)     | DMA 3 Word Count                             |
| `0x040000DE`  | `0x040000DF` | `0x00000002` | `DMA3CNT_H` (`u16`)     | DMA 3 Control                                |
| `0x040000E0`  | `0x040000FF` | `0x00000020` | `[0x0000_0020]u8`       |                                              |

</details>

#### Serial Communication (1)

<details>
  <summary>Serial Communication (1)</summary>

| Start Address | End Address  | Size (bytes) | Type                                   | Description                                                                                |
| ------------- | ------------ | -----------: | -------------------------------------- | ------------------------------------------------------------------------------------------ |
| `0x04000120`  | `0x04000123` | `0x00000004` | `union(SIODATA32, SIOMULTI0[2]) (u32)` | SIO Data (Normal-32bit Mode; shared with below)<br>SIO Data 0 (Parent) (Multi-Player Mode) |
| `0x04000122`  | `0x04000123` | `0x00000002` | `SIOMULTI1` (`u16`)                    | SIO Data 1 (1st Child) (Multi-Player Mode)                                                 |
| `0x04000124`  | `0x04000125` | `0x00000002` | `SIOMULTI2` (`u16`)                    | SIO Data 2 (2nd Child) (Multi-Player Mode)                                                 |
| `0x04000126`  | `0x04000127` | `0x00000002` | `SIOMULTI3` (`u16`)                    | SIO Data 3 (3rd Child) (Multi-Player Mode)                                                 |
| `0x04000128`  | `0x04000129` | `0x00000002` | `SIOCNT` (`u16`)                       | SIO Control Register                                                                       |
| `0x0400012A`  | `0x0400012B` | `0x00000002` | `union(SIOMLT_SEND, SIODATA8) (u16)`   | SIO Data (Local of Multiplayer; shared below)<br>SIO Data (Normal-8bit and UART Mode)      |
| `0x0400012C`  | `0x0400012F` | `0x00000004` | `[0x0000_0004]u8`                      |                                                                                            |

</details>

## Timer

<details>
  <summary>DMA Transfer Channels</summary>

| Start Address | End Address  | Size (bytes) | Type                    | Description                                  |
| ------------- | -------------| -----------: | ----------------------- | -------------------------------------------- |
| `0x04000100`  | `0x04000101` | `0x00000002` | `TM0CNT_L` (`u16`)      | Timer 0 Counter/Reload                       |
| `0x04000102`  | `0x04000103` | `0x00000002` | `TM0CNT_H` (`u16`)      | Timer 0 Control                              |
| `0x04000104`  | `0x04000105` | `0x00000002` | `TM1CNT_L` (`u16`)      | Timer 1 Counter/Reload                       |
| `0x04000106`  | `0x04000107` | `0x00000002` | `TM1CNT_H` (`u16`)      | Timer 1 Control                              |
| `0x04000108`  | `0x04000109` | `0x00000002` | `TM2CNT_L` (`u16`)      | Timer 2 Counter/Reload                       |
| `0x0400010A`  | `0x0400010B` | `0x00000002` | `TM2CNT_H` (`u16`)      | Timer 2 Control                              |
| `0x0400010C`  | `0x0400010D` | `0x00000002` | `TM3CNT_L` (`u16`)      | Timer 3 Counter/Reload                       |
| `0x0400010E`  | `0x0400010F` | `0x00000002` | `TM3CNT_H` (`u16`)      | Timer 3 Control                              |
| `0x04000110`  | `0x0400011F` | `0x00000010` | `[0x0000_0010]u8`       |                                              |

</details>

## Keypad Input

<details>
  <summary>Keypad Input</summary>

| Start Address | End Address  | Size (bytes) | Type                    | Description                                  |
| ------------- | -------------| -----------: | ----------------------- | -------------------------------------------- |
| `0x04000130`  | `0x04000131` | `0x00000002` | `KEYINPUT` (`u16`)      | Key Status                                   |
| `0x04000132`  | `0x04000133` | `0x00000002` | `KEYCNT` (`u16`)        | Key Interrupt Control                        |

</details>

#### Serial Communication (2)

<details>
  <summary>Serial Communication (2)</summary>

| Start Address | End Address  | Size (bytes) | Type                    | Description                                  |
| ------------- | -------------| -----------: | ----------------------- | -------------------------------------------- |
| `0x04000134`  | `0x04000135` | `0x00000002` | `RCNT` (`u16`)          | SIO Mode Select/General Purpose Data         |
| `0x04000136`  | `0x04000137` | `0x00000002` | `IR` (`u16`)            | Infrared Register (Prototypes only)          |
| `0x04000138`  | `0x0400013F` | `0x00000008` | `[0x0000_0008]u8`       |                                              |
| `0x04000140`  | `0x04000141` | `0x00000002` | `JOYCNT` (`u16`)        | SIO JOY Bus Control                          |
| `0x04000142`  | `0x0400014F` | `0x0000000E` | `[0x0000_000E]u8`       |                                              |
| `0x04000150`  | `0x04000153` | `0x00000004` | `JOY_RECV` (`u32`)      | SIO JOY Bus Receive Data                     |
| `0x04000154`  | `0x04000157` | `0x00000004` | `JOY_TRANS` (`u32`)     | SIO JOY Bus Transmit Data                    |
| `0x04000158`  | `0x04000159` | `0x00000002` | `JOYSTAT` (`u16`)       | SIO JOY Bus Receive Status                   |
| `0x0400015A`  | `0x040001FF` | `0x000000A6` | `[0x0000_00A6]u8`       |                                              |

</details>

## Interrupt, Waitstate, and Power-Down Control

<details>
  <summary>Interrupt, Waitstate, and Power-Down Control</summary>

| Start Address | End Address  | Size (bytes) | Type                    | Description                                  |
| ------------- | -------------| -----------: | ----------------------- | -------------------------------------------- |
| `0x04000200`  | `0x04000201` | `0x00000002` | `IE` (`u16`)            | Interrupt Enable Register                    |
| `0x04000202`  | `0x04000203` | `0x00000002` | `IF` (`u16`)            | Interrupt Request Flags / IRQ Acknowledge    |
| `0x04000204`  | `0x04000205` | `0x00000002` | `WAITCNT` (`u16`)       | Game Pak Waitstate Control                   |
| `0x04000206`  | `0x04000207` | `0x00000002` | `[0x0000_0002]u8`       |                                              |
| `0x04000208`  | `0x04000209` | `0x00000002` | `IME` (`u16`)           | Interrupt Master Enable Register             |
| `0x0400020A`  | `0x040002FF` | `0x000000F6` | `[0x0000_00F6]u8`       |                                              |
| `0x04000300`  | `0x04000300` | `0x00000001` | `POSTFLG` (`u8`)        | Post Boot Flag                               |
| `0x04000301`  | `0x04000301` | `0x00000001` | `HALTCNT` (`u8`)        | Power Down Control                           |
| `0x04000302`  | `0x0400040F` | `0x0000010E` | `[0x0000_010E]u8`       |                                              |
| `0x04000410`  | `0x04000410` | `0x00000001` | `u8`                    | Purpose Unknown / Bug ??? 0xFF               |
| `0x04000411`  | `0x040007FF` | `0x000003EF` | `[0x0000_03EF]u8`       |                                              |
| `0x04000800`  | `0x04000803` | `0x00000004` | `u32`                   | Internal Memory Control (R/W)                |
| `0x04000804`  | `0x047FFFFF` | `0x007FF7FC` | `[0x007F_F7FC]u8`       |                                              |
| `0x04700000`  | `0x04700003` | `0x00000004` | `ARM7_BOOTCODE` (`u32`) | Disable ARM7 bootrom overlay (3DS only)      |

</details>

# Glossary

| Term                         | Description                                            |
| ---------------------------- | ------------------------------------------------------ |
| Start Address                | "first byte in space (inclusive)"                      |
| End Address                  | "last byte in space (inclusive)"                       |
| `[0xXXXX_XXXX]u8`            | array of `0xXXXX_XXXX` hex bytes                       |
| `uX` (`X` = `8`, `16`, `32`) | field or struct backed by an `X`-bit unsigned integer  |
