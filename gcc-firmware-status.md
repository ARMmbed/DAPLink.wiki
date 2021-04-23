Status of firmware built with gcc on the [`experimental_compilers`](/ARMmbed/DAPLink/tree/experimental_compilers) branch.

The [[compilers-test-status]] page has more details.

### Interface

HIC           | Firmware                     | Status |   Date       | Confirmed by      | Notes
--------------|------------------------------|:------:|--------------|-------------------|--------------
`k20dx`       | `k20dx_frdmk64f_if`          |   ✅   | 2021-04-08   | @mbrossard        | HID OK, MSD OK, UART OK
`k26f`        | `k26f_frdmk32w042_if`        |   ✅   | 28-Jan-2021  | @mbrossard        | Partial test, UART working
`kl27z`       | `kl27z_microbit`             | 🟧 /✅  | 09-Feb-2021  | @gerargz         | HID, MSD and UART work after fix
`lpc11u35`    | `lpc11u35_tiny_if`           |   ✅   | 27-Jan-2021  | @mbrossard        | Partial test, UART not tested
`lpc4322`     | `lpc4322_lpc55s69xpresso_if` |   ✅   | 2021-04-08   | @mbrossard        | HID OK, MSD OK, UART OK
`lpc55s69`    | `lpc55s69_if`                |   ✅   | 28-Jan-2021  | @flit             | Partial test, UART not tested
`max32625`    | `max32625_if`                |   ❌   | 28-Jan-2021  | @mbrossard        | Does not enumerate
`sam3u2c`     | `sam3u2c_if`                 |   ❌   | 28-Jan-2021  | @mbrossard        | Does not enumerate
`stm32f103xb` | `stm32f103xb_if`             |   ✅   | 27-Jan-2021  | @mbrossard / [@smurphy_iii](https://twitter.com/smurphy_iii/status/1354614424888373252) / @stephendpmurphy | HID OK, UART OK, MSD not tested?


### Bootloader

HIC           | Firmware                 | Status |   Date       | Confirmed by      | Notes
--------------|--------------------------|:------:|--------------|-------------------|--------------
`k20dx`       | `k20dx_bl_crc.bin`       |  ❔    |              |                   |              |
`k26f`        | `k26f_bl_crc.bin`        |  ❔    |              |                   |              |
`kl26z`       | `kl26z_bl_crc.bin`       |  ❔    |              |                   |              |
`kl27z`       | `kl27z_bl_crc.bin`       |  ❔    |              |                   |              |
`lpc4322`     | `lpc4322_bl_crc.bin`     |  ✅    | 2021-02-09   | @mbrossard        |              |
`lpc55s69`    | `lpc55s69_bl_crc.bin`    |  ✅    | 2021-04-22   | @mathias-arm      |              |
`m48ssidae`   | `m48ssidae_bl_crc.bin`   |  ❔    |              |                   |              |
`max32620`    | `max32620_bl_crc.bin`    |  ❔    |              |                   |              |
`max32625`    | `max32625_bl_crc.bin`    |  ❔    |              |                   |              |
`sam3u2c`     | `sam3u2c_bl_crc.bin`     |  ❔    |              |                   |              |
`stm32f103xb` | `stm32f103xb_bl_crc.bin` |  ❔    |              |                   |              |




