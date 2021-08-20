# Builds

You can download the latest build to test on currently supported targets:

- alpha7 [fd42dbdd] (2021-08-11): [firmware-0256-fd42dbdd.zip](https://gist.github.com/mathias-arm/77b5dcd06401c30684159c331104f5a1/raw/300425354dcaae6f388610ed1a815caa35b1b082/firmware-0256-fd42dbdd.zip) / [bootloaders-0256-fd42dbdd.zip](https://gist.github.com/mathias-arm/77b5dcd06401c30684159c331104f5a1/raw/300425354dcaae6f388610ed1a815caa35b1b082/bootloaders-0256-fd42dbdd.zip)
- alpha6 [04cfdbea] (2021-08-11): [firmware-0256-04cfdbea.zip](https://gist.github.com/mathias-arm/8970bc27d52b446748b1fefdde1e2b1e/raw/0e474c7a0895a9714a2d4137da767d082c483f78/firmware-0256-04cfdbea.zip) / [bootloaders-0256-04cfdbea.zip](https://gist.github.com/mathias-arm/8970bc27d52b446748b1fefdde1e2b1e/raw/0e474c7a0895a9714a2d4137da767d082c483f78/bootloaders-0256-04cfdbea.zip)
- alpha5 [5245f1a6] (2021-06-01): [firmware-0256-5245f1a6.zip](https://gist.github.com/mathias-arm/19f1459280adbbc39d0973aff75b4581/raw/0069f1a89cef2f36478bb417fb6737855796d6e5/firmware-0256-5245f1a6.zip) / [bootloaders-0256-5245f1a6.zip](https://gist.github.com/mathias-arm/19f1459280adbbc39d0973aff75b4581/raw/0069f1a89cef2f36478bb417fb6737855796d6e5/bootloaders-0256-5245f1a6.zip)
- alpha4 [0b05775f] (2021-05-19): [firmware-0256-0b05775f.zip](https://gist.github.com/mathias-arm/a5e28d9b829848acc63a608a17eaa227/raw/dd439f232398c9d6d6cbaed385ee4f3417aa46cf/firmware-0256-0b05775f.zip) / [bootloaders-0256-0b05775f.zip](https://gist.github.com/mathias-arm/a5e28d9b829848acc63a608a17eaa227/raw/dd439f232398c9d6d6cbaed385ee4f3417aa46cf/bootloaders-0256-0b05775f.zip)
- alpha3 [3406476e] (2021-04-22): [firmware-0256-3406476e.zip](https://gist.github.com/mathias-arm/c7f8f94e966e794bcd555487df804339/raw/64a27a09121fd104d35a9069e059ba0d85377945/firmware-0256-3406476e.zip) / [bootloaders-0256-3406476e.zip](https://gist.github.com/mathias-arm/c7f8f94e966e794bcd555487df804339/raw/64a27a09121fd104d35a9069e059ba0d85377945/bootloaders-0256-3406476e.zip)
- alpha2 [97ed18d6] (2021-04-08): [firmware-0256-97ed18d6.zip](https://gist.github.com/mathias-arm/e3d58bbf965bf429a03ccc57f60e6edc/raw/d82c0ef103a59d8a93fe65e88459fa979e7aa61d/firmware-0256-d5d9be77.zip) / [bootloaders-0256-97ed18d6.zip](https://gist.github.com/mathias-arm/59d6ca24eebf87f6a99ea5d307879edb/raw/eef2358b20cb204e00b64680dc774d5439f161da/bootloaders-0256-97ed18d6.zip)
- alpha1 [d5d9be77] (2021-02-10): [firmware-0256-d5d9be77.zip](https://gist.github.com/mathias-arm/e3d58bbf965bf429a03ccc57f60e6edc/raw/d82c0ef103a59d8a93fe65e88459fa979e7aa61d/firmware-0256-d5d9be77.zip) / [bootloaders-0256-d5d9be77.zip](https://gist.github.com/mathias-arm/e3d58bbf965bf429a03ccc57f60e6edc/raw/d82c0ef103a59d8a93fe65e88459fa979e7aa61d/bootloaders-0256-d5d9be77.zip)
- alpha0 [f2b27a63] (2021-02-04): [firmware-0256-f2b27a63.zip](https://gist.github.com/mathias-arm/15490d16d8cd801881838f5a5fbea4b1/raw/515371691a73d7b05d8d251bdb383347c334e34e/firmware-0256-f2b27a63.zip) / [bootloaders-0256-f2b27a63.zip](https://gist.github.com/mathias-arm/15490d16d8cd801881838f5a5fbea4b1/raw/abad457cbe02afed7b0f7bea3347b693d94c31c3/bootloaders-0256-f2b27a63.zip)

In the `.zip` files the binaries built with the following compiler versions:

- `armcc`: ARM Compiler 5.06 update 6 (build 750)
- `armclang`: ARM Compiler 6.14.1
- `gcc10`: gcc version 10.2.1 20201103 (release) (GNU Arm Embedded Toolchain 10-2020-q4-major)
- `gcc` / `gcc9`: gcc version 9.3.1 20200408 (release) (GNU Arm Embedded Toolchain 9-2020-q2-update)

# `k20dx`

## `k20dx_frdmk64f_if`

|  Compiler    |  Version   |   Date     | Reporter     | HID/MSD/UART | Notes
|:------------:|------------|------------|--------------|:------------:|--------------
| `gcc_arm` 9  |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ✅ / ✅  | 
| `gcc_arm` 10 |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ✅ / ✅  | [See known issue](#gcc-10-failure)
| `armclang`   |   alpha5   | 2021/06/01 | @mathias-arm | ❌ / ❌ / ❌  | `An error has occurred`
| `armcc`      |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ✅ / ✅  |

# `k26f`

## `k26f_frdmk32w042`

|  Compiler  |  Version   |   Date     | Reporter     | HID/MSD/UART | Notes
|:----------:|------------|------------|--------------|:------------:|--------------
| `gcc_arm`  |   alpha2   | 2021/04/08 | @mathias-arm | ✅ / ✅ / ✅  | MSD Flash not tested
| `armclang` |   alpha2   | 2021/04/08 | @mathias-arm | ✅ / ❌ / ✅  | MSD KO
| `armcc`    |   alpha2   | 2021/04/08 | @mathias-arm | ✅ / ✅ / ✅  | MSD Flash not tested

# `kl26z`

## `kl26z_microbit`

|  Compiler    |  Version   |   Date     | Reporter     | HID/MSD/UART | Notes
|:------------:|------------|------------|--------------|:------------:|--------------
| `gcc_arm` 9  |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / 🟧 / ✅  | (*)
| `gcc_arm` 10 |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / 🟧 / ✅  | (*)
| `armclang`   |   alpha5   | 2021/06/01 | @mathias-arm | ❌ / ❌ / ❌  | (**)
| `armcc`      |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ❌ / 🟧  | MSD Flash fails, Reset over UART KO

- (*): MSD fails with `.bin` file but works with `.hex` file.
- (**) Flashing failed "In application programming aborted due to an out of bounds address."

# `kl27z`

## `kl27z_microbit`

|  Compiler    |  Version   |   Date     | Reporter     | HID/MSD/UART | Notes
|:------------:|------------|------------|--------------|:------------:|--------------
| `gcc_arm` 9  |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ✅ / ✅  |
| `gcc_arm` 10 |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ✅ / ✅  |
| `armclang`   |   alpha5   | 2021/06/01 | @mathias-arm | ❌ / ❌ / ❌  | (*)
| `armcc`      |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ❌ / ✅  | MSD Flash fails

- (**) Flashing failed "In application programming aborted due to an out of bounds address."

# `lpc11u35`

## `lpc11u35_if`

|  Compiler  |  Version   |   Date     | Reporter     | HID/UART | Notes
|:----------:|------------|------------|--------------|:--------:|--------------
| `gcc_arm`  |   alpha3   | 2021/04/22 | @mathias-arm |  ✅  / ?  |
| `armclang` |   alpha3   | 2021/04/22 | @mathias-arm |  ✅  / ?  |
| `armcc`    |   alpha3   | 2021/04/22 | @mathias-arm |  ✅  / ?  |

## `lpc11u35_archble_if`

|  Compiler    |  Version   |   Date     | Reporter     | HID/MSD/UART | Notes
|:------------:|------------|------------|--------------|:------------:|--------------
| `gcc_arm` 9  |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / 🟧 / ✅  | (*)
| `gcc_arm` 10 |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / 🟧 / ✅  | (*)
| `armclang`   |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ❌ / 🟧  | (**)
| `armcc`      |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / 🟧 / 🟧  | (***)

- (*): MSD fails with `.bin` file but works with `.hex` file.
- (**): MSD KO. Reset through UART KO.
- (***): MSD Flashing KO. Reset through UART KO.

# `lpc55s69`

## `lpc55s69_if`

|  Compiler  |  Version   |   Date     | Reporter     | HID/UART | Notes
|:----------:|------------|------------|--------------|:--------:|--------------
| `gcc_arm`  |   alpha3   | 2021/04/22 | @mathias-arm |  ✅  / ?  |

# `lpc4322`

## `lpc4322_lpc55s69xpresso_if`

|  Compiler    |  Version   |   Date     | Reporter     | HID/MSD/UART | Notes
|:------------:|------------|------------|--------------|:------------:|--------------
| `gcc_arm` 9  |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ✅ / ✅  |
| `gcc_arm` 10 |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ✅ / ✅  |
| `armclang`   |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ❌ / ✅  |
| `armcc`      |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / ✅ / ✅  |

# `max32625`

## `max32625_max32630fthr`

|  Compiler    |  Version   |   Date     | Reporter     | HID | MSD | UART | Notes
|:------------:|------------|------------|--------------|:---:|:---:|:----:|--------------
| `gcc_arm` 9  |   alpha5   | 2021/06/01 | @mathias-arm |  ✅  | ✅  |  ✅  |
| `gcc_arm` 10 |   alpha5   | 2021/06/01 | @mathias-arm |  ✅  | ✅  |  ✅  |
| `armclang`   |   alpha4   | 2021/05/19 | @mathias-arm |  ❌  | ❌  |  ❌  | (*)
| `armcc`      |   alpha5   | 2021/06/01 | @mathias-arm |  ✅  | ✅  |  ❌  |

- (*) Flashing failed "In application programming aborted due to an out of bounds address."

# `sam3u2c`

## `sam3u2c_mkit_dk_dongle_nrf5x`

|  Compiler    |  Version   |   Date     | Reporter     | HID/MSD/UART | Notes
|:------------:|------------|------------|--------------|:------------:|--------------
| `gcc_arm` 9  |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / 🟧 / 🟧  | Flash MSD KO, Reset over UART KO
| `gcc_arm` 10 |   alpha5   | 2021/06/01 | @mathias-arm | ✅ / 🟧 / 🟧  | Flash MSD KO, Reset over UART KO
| `armclang`   |   alpha4   | 2021/05/19 | @mathias-arm | ✅ / ❌ / 🟧  | MSD KO, Reset over UART KO
| `armcc`      |   alpha4   | 2021/05/19 | @mathias-arm | ✅ / 🟧 / 🟧  | Flash MSD KO, Reset over UART KO


# Issues

## GCC 10 failure

At least on `k20dx_frdmk64f_if` and `k26f_frdmk32w042`, `DAPLINK` volume appears with working `DETAIL.TXT` and `ASSERT.TXT` with content:
```
Assert
File: ../../../source/hic_hal/freescale/iap/fsl_flash.c
Line: 2076
Source: Application
```
