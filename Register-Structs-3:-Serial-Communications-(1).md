# SIODATA32, SIOMULTI0 (u32)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-31 | `u32` | read/write | SIO Data (Normal-32bit Mode) |

# SIOMULTI0, SIOMULTI1, SIOMULTI2, SIOMULTI3 (u16)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-15 | `u16` | read/write | SIO Data (Parent 0 / Child 1/2/3 in Multiplayer Mode) |

# SIOCNT (u16)

## Normal

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0 | `enum(u1)` | read/write | Shift Clock (SC) (`0` = External, `1` = Internal) |
| 1 | `enum(u1)` | read/write | Internal Shift Clock (`0` = 256Khz, `1` = 2Mhz) |
| 2 | `u1` | read-only | SI State (opponent's SO) (`0` = Low, `1` = High/None) |
| 3 | `u1` | read/write | SO during inactivity (`0`=Low, `1`=High) (applied ONLY when bit 7 = `0`) |
| 4-6 | `u3` | read-only | (Always `0`) |
| 7 | `enum(u1)` | read/write | Start Bit (`0` = Inactive/Ready, `1` = Start/Active) |
| 8-11 | `u4` | read/write | (Should be 0) |
| 12 | `enum(u1)` | read/write | Transfer Length (`0` = 8-bit, `1` = 32-bit |
| 13 | `u1` | read/write | Must be `0` for Normal Mode |
| 14 | `bool` | read/write | IRQ Enable (`0` = Disable, `1` = Want IRQ upon completion) |
| 15 | `u1` | read-only | (Always 0) |

## Multiplayer

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-1 | `enum(u2)` | read/write | Baud rate (`0`=9600bps, `1`=38400bps, `2`=57600bps, `3`=115200bps) |
| 2 | `enum(u1)` | read-only    | SI-Terminal (`0`=Parent, `1`=Child) |
| 3 | `enum(u1)` | read-only | SD-Terminal (`0`=Bad connection, `1`=All GBAs Ready) |
| 4-5 | `u2` | read/write | Multiplayer ID (`0`=Parent, `1`-`3`=1st-3rd child) |
| 6 | `bool` | read/write | Multi-Player Error (`0`=Normal, `1`=Error) |
| 7 | `bool` | parent: read/write<br>child:read-only | Start/Busy Bit (`0`=Inactive, `1`=Start/Busy) |
| 8-11 | `u4` | read/write | Not used. Should be 0. |
| 12-13 | `u2` | read/write | Marker bits. Must be 0 and 1 for Multiplayer mode |
| 14 | `bool` | read/write | IRQ Enable (`0`=Disable, `1`=Want IRQ upon completion) |
| 15 | `u1` | read/write | |

# SIOMLT_SEND, SIODATA8 (u16)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-7 | `u8` | read/write | SIO Data (Normal 8-bit / UART mode)<br>Local player's transmit data (Multi-Player mode) |
| 8-15 | `u8` | read/write | |