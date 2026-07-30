# SIODATA32, SIOMULTI0 (u32)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-31 | `u32` | read/write | SIO Data (Normal-32bit Mode)<br>SIO Data 0 (Parent) (Multi-Player Mode) |

# SIOMULTI1, SIOMULTI2, SIOMULTI3 (u16)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-15 | `u16` | read/write | SIO Data (Child 1/2/3 in Multi-Player Mode) |

# SIOCNT (u16)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-1 | `u2` | read/write | Shift clock rate / baud rate (meaning depends on communication mode) |
| 2 | `enum(u1)` | read/write | Shift clock (`0`=External, `1`=Internal) (Normal mode) |
| 3 | `u1` | read/write | SD terminal state / reserved (mode-dependent) |
| 4 | `u1` | read/write | SI terminal state / reserved (mode-dependent) |
| 5 | `u1` | read/write | SO terminal state / reserved (mode-dependent) |
| 6-7 | `u2` | read/write | Start / error / mode-specific control bits |
| 8-11 | `u4` | read/write | Communication mode and mode-specific configuration |
| 12 | `bool` | read/write | IRQ Enable |
| 13 | `u1` | read/write | Reserved / mode-dependent |
| 14 | `u1` | read/write | Reserved / mode-dependent |
| 15 | `bool` | read/write | Transfer Start / Busy (mode-dependent) |

# SIOMLT_SEND, SIODATA8 (u16)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-7 | `u8` | read/write | SIO Data (Normal 8-bit / UART mode)<br>Local player's transmit data (Multi-Player mode) |
| 8-15 | `u8` | read/write | |