# Timer Register Structs

## TM0CNT_L, TM1CNT_L, TM2CNT_L, TM3CNT_L (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-15 | `u16` | read/write | Current counter value / reload value |

## TM0CNT_H, TM1CNT_H, TM2CNT_H, TM3CNT_H (`u16`)

| Bit(s) | Type | Readable / Writable | Description |
|--------|------|---------------------|-------------|
| 0-1 | `enum(u2)` | read/write | Prescaler (`0`=1, `1`=64, `2`=256, `3`=1024) |
| 2 | `bool` | read/write | Count-up timing (cascade from previous timer) |
| 3-5 | `u3` | read/write | |
| 6 | `bool` | read/write | IRQ on overflow |
| 7 | `bool` | read/write | Enable |
| 8-15 | `u8` | read/write | |