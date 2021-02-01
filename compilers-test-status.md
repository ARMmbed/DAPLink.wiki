
HIC           | Firmware                      |  Compiler  | HID | MSD | UART |  Version   |   Date     | Reporter     | Notes
--------------|-------------------------------|:----------:|:---:|:---:|:----:|------------|------------|--------------|--------------
`max32625`    | `max32625_max32630fthr`       | `gcc_arm`  |  ❌  | ❌  |  ❌  | [f2b27a63] | 2021/01/31 | @mathias-arm | 
`max32625`    | `max32625_max32630fthr`       | `armclang` |  ❌  | ❌  |  ?  | [f2b27a63] | 2021/01/31 | @mathias-arm | Flashing failed "In application programming aborted due to an out of bounds address."
`max32625`    | `max32625_max32630fthr`       | `armcc`    |  ✅  | ✅  |  ?  | [f2b27a63] | 2021/01/31 | @mathias-arm |
`sam3u2c`     | `sam3u2c_mkit_dk_dongle_nrf5x`| `gcc_arm`  |  ❌  | ❌  |  ❌  | [f2b27a63] | 2021/01/31 | @mathias-arm |
`sam3u2c`     | `sam3u2c_mkit_dk_dongle_nrf5x`| `armclang` |  ✅  | ❌  | ✅ ? | [f2b27a63] | 2021/01/31 | @mathias-arm |
`sam3u2c`     | `sam3u2c_mkit_dk_dongle_nrf5x`| `armcc`    |  ✅  | ✅  | ✅ ? | [f2b27a63] | 2021/01/31 | @mathias-arm |
