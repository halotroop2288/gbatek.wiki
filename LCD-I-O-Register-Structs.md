# LCD I/O Register Structs

## DISPCNT (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-2 | `u3` | read/write | BG Mode (`0-5`) |
| 3 | `bool` | read/write | Reserved (CGB Mode). Should always be `false`. |
| 4 | `bool` | read/write | Display Frame Select (Mode 4/5 frame buffer) |
| 5 | `bool` | read/write | H-Blank Interval Free (allow OAM access during H-Blank) |
| 6 | `bool` | read/write | OBJ Character VRAM Mapping (`0`=2D, `1`=1D) |
| 7 | `bool` | read/write | Forced Blank (screen white) |
| 8 | `bool` | read/write | BG0 Enable |
| 9 | `bool` | read/write | BG1 Enable |
| 10 | `bool` | read/write | BG2 Enable |
| 11 | `bool` | read/write | BG3 Enable |
| 12 | `bool` | read/write | OBJ Enable |
| 13 | `bool` | read/write | Window 0 Enable |
| 14 | `bool` | read/write | Window 1 Enable |
| 15 | `bool` | read/write | OBJ Window Enable |

## GREEN_SWAP (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0 | `bool` | read/write | Enable green channel swap between adjacent pixels (undocumented) |
| 1-15 | `u15` | read/write | Reserved |

## DISPSTAT (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0 | `bool` | read-only | V-Blank flag |
| 1 | `bool` | read-only | H-Blank flag |
| 2 | `bool` | read-only | V-Counter match flag |
| 3 | `bool` | read/write | V-Blank IRQ enable |
| 4 | `bool` | read/write | H-Blank IRQ enable |
| 5 | `bool` | read/write | V-Counter IRQ enable |
| 6-7 | `u2` | read-only | Reserved |
| 8-15 | `u8` | read/write | V-Counter compare value (LYC) |

## VCOUNT (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-7 | `u8` | read-only | Current scanline (LY) |
| 8-15 | `u8` | read-only | Reserved |

## BG0CNT, BG1CNT, BG2CNT, BG3CNT (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-1 | `u2` | read/write | BG Priority (`0` = highest) |
| 2-3 | `u2` | read/write | Character Base Block |
| 4-5 | `u2` | read/write | Reserved |
| 6 | `bool` | read/write | Mosaic Enable |
| 7 | `bool` | read/write | Color Mode (`0`=16 colors, `1`=256 colors) |
| 8-12 | `u5` | read/write | Screen Base Block |
| 13 | `bool` | read/write | Display Area Overflow (affine BGs) / Reserved (text BGs) |
| 14-15 | `u2` | read/write | Screen Size |

## BG0HOFS, BG1HOFS, BG2HOFS, BG3HOFS (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-8 | `u9` | write-only | Horizontal scroll offset |
| 9-15 | `u7` | write-only | Reserved |

## BG0VOFS, BG1VOFS, BG2VOFS, BG3VOFS (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-8 | `u9` | write-only | Vertical scroll offset |
| 9-15 | `u7` | write-only | Reserved |

## BG2PA, BG3PA (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-15 | `i16` | write-only | Affine transformation parameter A (dx) (8.8 fixed-point) |

## BG2PB, BG3PB (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-15 | `i16` | write-only | Affine transformation parameter B (dmx) (8.8 fixed-point) |

## BG2PC, BG3PC (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-15 | `i16` | write-only | Affine transformation parameter C (dy) (8.8 fixed-point) |

## BG2PD, BG3PD (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-15 | `i16` | write-only | Affine transformation parameter D (dmy) (8.8 fixed-point) |

## BG2X, BG3X (`u32`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-27 | `i28` | write-only | Reference point X coordinate (20.8 fixed-point) |
| 28-31 | `u4` | write-only | Reserved |

## BG2Y, BG3Y (`u32`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-27 | `i28` | write-only | Reference point Y coordinate (20.8 fixed-point) |
| 28-31 | `u4` | write-only | Reserved |

## WIN0H, WIN1H (`u16`)


| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-7 | `u8` | write-only | Right X coordinate |
| 8-15 | `u8` | write-only | Left X coordinate |

## WIN0V, WIN1V (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-7 | `u8` | write-only | Bottom Y coordinate |
| 8-15 | `u8` | write-only | Top Y coordinate |

## WININ (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0 | `bool` | read/write | Window 0: BG0 Enable |
| 1 | `bool` | read/write | Window 0: BG1 Enable |
| 2 | `bool` | read/write | Window 0: BG2 Enable |
| 3 | `bool` | read/write | Window 0: BG3 Enable |
| 4 | `bool` | read/write | Window 0: OBJ Enable |
| 5 | `bool` | read/write | Window 0: Color Effects Enable |
| 6-7 | `u2` | read/write | Reserved |
| 8 | `bool` | read/write | Window 1: BG0 Enable |
| 9 | `bool` | read/write | Window 1: BG1 Enable |
| 10 | `bool` | read/write | Window 1: BG2 Enable |
| 11 | `bool` | read/write | Window 1: BG3 Enable |
| 12 | `bool` | read/write | Window 1: OBJ Enable |
| 13 | `bool` | read/write | Window 1: Color Effects Enable |
| 14-15 | `u2` | read/write | Reserved |

## WINOUT (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0 | `bool` | read/write | Outside Windows: BG0 Enable |
| 1 | `bool` | read/write | Outside Windows: BG1 Enable |
| 2 | `bool` | read/write | Outside Windows: BG2 Enable |
| 3 | `bool` | read/write | Outside Windows: BG3 Enable |
| 4 | `bool` | read/write | Outside Windows: OBJ Enable |
| 5 | `bool` | read/write | Outside Windows: Color Effects Enable |
| 6-7 | `u2` | read/write | Reserved |
| 8 | `bool` | read/write | OBJ Window: BG0 Enable |
| 9 | `bool` | read/write | OBJ Window: BG1 Enable |
| 10 | `bool` | read/write | OBJ Window: BG2 Enable |
| 11 | `bool` | read/write | OBJ Window: BG3 Enable |
| 12 | `bool` | read/write | OBJ Window: OBJ Enable |
| 13 | `bool` | read/write | OBJ Window: Color Effects Enable |
| 14-15 | `u2` | read/write | Reserved |

## MOSAIC (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-3 | `u4` | write-only | BG horizontal mosaic size minus one |
| 4-7 | `u4` | write-only | BG vertical mosaic size minus one |
| 8-11 | `u4` | write-only | OBJ horizontal mosaic size minus one |
| 12-15 | `u4` | write-only | OBJ vertical mosaic size minus one |

## BLDCNT (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0 | `bool` | read/write | BG0 is a 1st target |
| 1 | `bool` | read/write | BG1 is a 1st target |
| 2 | `bool` | read/write | BG2 is a 1st target |
| 3 | `bool` | read/write | BG3 is a 1st target |
| 4 | `bool` | read/write | OBJ is a 1st target |
| 5 | `bool` | read/write | Backdrop is a 1st target |
| 6-7 | `u2` | read/write | Reserved |
| 8-9 | `u2` | read/write | Color special effect (`0`=None, `1`=Alpha Blend, `2`=Brightness Increase, `3`=Brightness Decrease) |
| 10 | `bool` | read/write | BG0 is a 2nd target |
| 11 | `bool` | read/write | BG1 is a 2nd target |
| 12 | `bool` | read/write | BG2 is a 2nd target |
| 13 | `bool` | read/write | BG3 is a 2nd target |
| 14 | `bool` | read/write | OBJ is a 2nd target |
| 15 | `bool` | read/write | Backdrop is a 2nd target |

## BLDALPHA (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-4 | `u5` | read/write | EVA coefficient (1st target weight, 0-16) |
| 5-7 | `u3` | read/write | Reserved |
| 8-12 | `u5` | read/write | EVB coefficient (2nd target weight, 0-16) |
| 13-15 | `u3` | read/write | Reserved |

## BLDY (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-4 | `u5` | write-only | Brightness coefficient EVY (0-16) |
| 5-15 | `u11` | write-only | Reserved |
