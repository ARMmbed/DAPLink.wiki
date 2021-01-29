Status of firmware built with gcc on the [`experimental_compilers`](/ARMmbed/DAPLink/tree/experimental_compilers) branch.

HIC           | Firmware               |   Status     |   Date       | Confirmed by      | Notes
--------------|------------------------|--------------|--------------|-------------------|--------------
`k20dx`       | `k20dx_frdmk64f_if`    | working      | 28-Jan-2021  | @mbrossard        | Partial test, UART working
`k26f`        | `k26f_frdmk32w042_if ` | working      | 28-Jan-2021  | @mbrossard        | Partial test, UART working
`lpc11u35`    | `lpc11u35_tiny_if`     | working      | 27-Jan-2021  | @mbrossard        | Partial test, UART not tested
`lpc55s69`    | `lpc55s69_if`          | working      | 28-Jan-2021  | @flit             | Partial test, UART not tested
`max32625`    | `max32625_if`          | failure      | 28-Jan-2021  | @mbrossard        | Does not enumerate
`sam3u2c`     | `sam3u2c_if`           | failure      | 28-Jan-2021  | @mbrossard        | Does not enumerate
`stm32f103xb` | `stm32f103xb_if`       | working      | 27-Jan-2021  | @mbrossard / [@smurphy_iii](https://twitter.com/smurphy_iii/status/1354614424888373252) | Partial test, UART not tested
