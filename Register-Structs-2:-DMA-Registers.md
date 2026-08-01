## DMA0SAD (`u32`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-26 | `u27` | write-only | Source address |
| 27-31 | `u5` | write-only | |

## DMA1SAD, DMA2SAD, DMA3SAD (`u32`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-28 | `u28` | write-only | Source address |
| 28-31 | `u4` | write-only | |

## DMA0DAD, DMA1DAD, DMA2DAD (`u32`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-26 | `u27` | write-only | Destination address |
| 27-31 | u5 | write-only | |

## DMA3DAD (`u32`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-27 | `u28` | write-only | Destination address |
| 28-31 | u4 | write-only | |

## DMA0CNT_L, DMA1CNT_L, DMA2CNT_L (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-13 | `u14` | write-only | Number of units to transfer (1-16384, 0=16384) |
| 14-15 | `u2` | write-only | |

## DMA3CNT_L (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-15 | `u16` | write-only | Number of units to transfer (1-16384, 0=16384) |

## DMA0CNT_H, DMA1CNT_H, DMA2CNT_H (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-4 | `u5` | read/write | |
| 5-6 | `enum(u2)` | read/write | Destination address control (`0`=Increment, `1`=Decrement, `2`=Fixed, `3`=Prohibited) |
| 7-8 | `enum(u2)` | read/write | Source address control (`0`=Increment, `1`=Decrement, `2`=Fixed, `3`=Prohibited) |
| 9 | `bool` | read/write | Repeat transfer |
| 10 | `enum(u2)` | read/write | Transfer size (`0`=16-bit, `1`=32-bit) |
| 11-12 | `enum(u2)` | read/write | Start timing (`0`=Immediate, `1`=VBlank, `2`=HBlank, `3`=Special) |
| 13 | `bool` | read/write | IRQ on completion |
| 14 | `bool` | read/write | Enable |
| 15 | `u1` | read/write | |

## DMA3CNT_H (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-4 | `u5` | read/write | |
| 5-6 | `enum(u2)` | read/write | Destination address control (`0`=Increment, `1`=Decrement, `2`=Fixed, `3`=Increment & Reload) |
| 7-8 | `enum(u2)` | read/write | Source address control (`0`=Increment, `1`=Decrement, `2`=Fixed, `3`=Prohibited) |
| 9 | `bool` | read/write | Repeat transfer |
| 10 | `enum(u1)` | read/write | Transfer size (`0`=16-bit, `1`=32-bit) |
| 11-12 | `enum(u2)` | read/write | Start timing (`0`=Immediate, `1`=VBlank, `2`=HBlank, `3`=Video Capture / Game Pak DRQ) |
| 13 | `bool` | read/write | IRQ on completion |
| 14 | `bool` | read/write | Enable |
| 15 | `bool` | read/write | Game Pak DRQ enable (used with start timing `3`) |