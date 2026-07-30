## SOUND1CNT_L (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-2 | `u3` | read/write | Sweep shift number |
| 3 | `bool` | read/write | Sweep frequency decreases |
| 4-6 | `u3` | read/write | Sweep time |
| 7 | `u1` | read/write | |
| 8-15 | `u8` | read/write | Unused (always reads as zero) |

## SOUND1CNT_H, SOUND2CNT_H (`u16`)
*Used by:* `SOUND1CNT_H`, `SOUND2CNT_L`

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-5 | `u6` | read/write | Sound length |
| 6-7 | `u2` | read/write | Wave duty (12.5%, 25%, 50%, 75%) |
| 8-10 | `u3` | read/write | Envelope step time |
| 11 | `enum(u1)` | read/write | Envelope direction (`0`=decrease, `1`=increase) |
| 12-15 | `u4` | read/write | Initial envelope volume |

## SOUND1CNT_X, SOUND2CNT_X (`u16`)
*Used by:* `SOUND1CNT_X`, `SOUND2CNT_H`

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-10 | `u11` | write-only | Frequency |
| 11-13 | `u3` | write-only | |
| 14 | `bool` | write-only | Timed mode (`1`=stop when length expires) |
| 15 | `bool` | write-only | Initialize / Restart sound |

## SOUND3CNT_L (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-4 | `u5` | read/write | |
| 5 | `bool` | read/write | Wave RAM bank (`0`=0, `1`=1) |
| 6 | `bool` | read/write | Wave RAM bank mode (`0`=2×32 samples, `1`=1×64 samples) |
| 7 | `bool` | read/write | Sound channel enable |
| 8-15 | `u8` | read/write | |

## SOUND3CNT_H (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-7 | `u8` | write-only | Sound length |
| 8-12 | `u5` | write-only | |
| 13-14 | `enum(u2)` | write-only | Output level (`0`=Mute, `1`=100%, `2`=50%, `3`=25%) |
| 15 | `bool` | write-only | Force output to 75% volume |

## SOUND3CNT_X (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-10 | `u11` | write-only | Frequency |
| 11-13 | `u3` | write-only | |
| 14 | `bool` | write-only | Timed mode (`1`=stop when length expires) |
| 15 | `bool` | write-only | Initialize / Restart sound |

## SOUND4CNT_L (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-5 | `u6` | write-only | Sound length |
| 6-7 | `u2` | write-only | |
| 8-10 | `u3` | write-only | Envelope step time |
| 11 | `enum(u1)` | write-only | Envelope direction (`0`=decrease, `1`=increase) |
| 12-15 | `u4` | write-only | Initial envelope volume |

## SOUND4CNT_H (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-2 | `u3` | write-only | Dividing ratio of frequencies |
| 3 | `enum(u1)` | write-only | Counter step (`0`=15-bit LFSR, `1`=7-bit LFSR) |
| 4-7 | `u4` | write-only | Shift clock frequency |
| 8-13 | `u6` | write-only | |
| 14 | `bool` | write-only | Timed mode (`1`=stop when length expires) |
| 15 | `bool` | write-only | Initialize / Restart sound |

## SOUNDCNT_L (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-2 | `u3` | read/write | Right master volume (1-7) |
| 3 | `u1` | read/write | |
| 4-6 | `u3` | read/write | Left master volume (1-7) |
| 7 | `u1` | read/write | |
| 8 | `bool` | read/write | Sound 1 → Right output |
| 9 | `bool` | read/write | Sound 2 → Right output |
| 10 | `bool` | read/write | Sound 3 → Right output |
| 11 | `bool` | read/write | Sound 4 → Right output |
| 12 | `bool` | read/write | Sound 1 → Left output |
| 13 | `bool` | read/write | Sound 2 → Left output |
| 14 | `bool` | read/write | Sound 3 → Left output |
| 15 | `bool` | read/write | Sound 4 → Left output |

## SOUNDCNT_H (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-1 | `u2` | read/write | PSG sound output ratio |
| 2 | `bool` | read/write | DMA Sound A full volume |
| 3 | `bool` | read/write | DMA Sound B full volume |
| 4 | `bool` | read/write | DMA Sound A → Right |
| 5 | `bool` | read/write | DMA Sound A → Left |
| 6 | `bool` | write-only | Reset DMA Sound A FIFO |
| 7 | `u1` | read/write | DMA Sound A timer (`0`=Timer0, `1`=Timer1) |
| 8 | `bool` | read/write | DMA Sound B → Right |
| 9 | `bool` | read/write | DMA Sound B → Left |
| 10 | `bool` | write-only | Reset DMA Sound B FIFO |
| 11 | `u1` | read/write | DMA Sound B timer (`0`=Timer0, `1`=Timer1) |
| 12-15 | `u4` | read/write | |

## SOUNDCNT_X (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0 | `bool` | read-only | Sound 1 active |
| 1 | `bool` | read-only | Sound 2 active |
| 2 | `bool` | read-only | Sound 3 active |
| 3 | `bool` | read-only | Sound 4 active |
| 4-6 | `u3` | read-only | |
| 7 | `bool` | read/write | Master sound enable |
| 8-15 | `u8` | read-only | |

## SOUNDBIAS (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-9 | `u10` | read/write | PWM bias level |
| 10-13 | `u4` | read/write | PWM sample resolution |
| 14-15 | `u2` | read/write | |

## WAVE_RAM (`u8[0x20]`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-255 | `u8[0x20]` | read/write | Wave pattern RAM (two 16-byte banks) |

## FIFO_A (`u32`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-31 | `u32` | write-only | PCM FIFO data for DMA Sound A |

## FIFO_B (`u32`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-31 | `u32` | write-only | PCM FIFO data for DMA Sound B |