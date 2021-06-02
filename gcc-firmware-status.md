Status of firmware built with gcc on the [`experimental_compilers`](/ARMmbed/DAPLink/tree/experimental_compilers) branch.

The [[compilers-test-status]] page has more details.

### Interface

HIC           | Firmware                       | Status |   Date      | Confirmed by      | Notes
--------------|--------------------------------|:------:|-------------|-------------------|--------------
`k20dx`       | `k20dx_frdmk64f_if`            |   ✅   | 2021-04-08  | @mbrossard        | HID OK, MSD OK, UART OK
`k26f`        | `k26f_frdmk32w042_if`          |   ✅   | 2021-01-28  | @mbrossard        | Partial test, UART working
`kl26z`       | `kl26z_microbit`               |   ✅   | 2021-05-27  | @microbit-carlos  | HID, MSD and UART working
`kl27z`       | `kl27z_microbit`               |   ✅   | 2021-05-27  | @microbit-carlos  | HID, MSD and UART working
`lpc11u35`    | `lpc11u35_tiny_if`             |   ✅   | 2021-01-27  | @mbrossard        | Partial test, UART not tested
`lpc4322`     | `lpc4322_lpc55s69xpresso_if`   |   ✅   | 2021-04-08  | @mbrossard        | HID OK, MSD OK, UART OK
`lpc55s69`    | `lpc55s69_if`                  |   ✅   | 2021-01-28  | @flit             | Partial test, UART not tested
`m48ssidae`   | `m48ssidae_numaker_m252kg_if`  |   ✅.  | 2021-05-29  | @ychsu-tf         | HID OK, MSD OK (except .bin), UART OK
`max32625`    | `max32625_if`                  |   ✅   | 2021-05-19  | @mbrossard        | HID OK, MSD OK (flash untested)
`sam3u2c`     | `sam3u2c_mkit_dk_dongle_nrf5x` |   ✅   | 2021-05-28  | @mbrossard        | HID OK, MSD OK (except .bin), UART OK
`stm32f103xb` | `stm32f103xb_if`               |   ✅   | 2021-01-27  | @mbrossard / [@stephendpmurphy](https://twitter.com/stephendpmurphy/status/1354614424888373252) | HID OK, UART OK


### Bootloader

HIC           | Firmware                 | Status |   Date      | Confirmed by      | Notes
--------------|--------------------------|:------:|-------------|-------------------|--------------
`k20dx`       | `k20dx_bl_crc.bin`       |  ❔    |             |                   |              |
`k26f`        | `k26f_bl_crc.bin`        |  ❔    |             |                   |              |
`kl26z`       | `kl26z_bl_crc.bin`       |  ❔    |             |                   |              |
`kl27z`       | `kl27z_bl_crc.bin`       |  ❔    |             |                   |              |
`lpc4322`     | `lpc4322_bl_crc.bin`     |  ✅    | 2021-02-09  | @mbrossard        |              |
`lpc55s69`    | `lpc55s69_bl_crc.bin`    |  ✅    | 2021-04-22  | @mathias-arm      |              |
`m48ssidae`   | `m48ssidae_bl_crc.bin`   |  ✅    | 2021-05-29  | @ychsu-tf         |              |
`max32620`    | `max32620_bl_crc.bin`    |  ❔    |             |                   |              |
`max32625`    | `max32625_bl_crc.bin`    |  ❔    |             |                   |              |
`sam3u2c`     | `sam3u2c_bl_crc.bin`     |  ✅    | 2021-05-28  | @mbrossard        |              |
`stm32f103xb` | `stm32f103xb_bl_crc.bin` |  ✅    | 2021-04-16  | @stephendpmurphy  |              |




