# Builds

You can download the latest build to test on currently supported targets:
- alpha1 [d5d9be77] (2021-02-10): [firmware-0256-d5d9be77.zip](https://gist.github.com/mathias-arm/e3d58bbf965bf429a03ccc57f60e6edc/raw/d82c0ef103a59d8a93fe65e88459fa979e7aa61d/firmware-0256-d5d9be77.zip) / [bootloaders-0256-d5d9be77.zip](https://gist.github.com/mathias-arm/e3d58bbf965bf429a03ccc57f60e6edc/raw/d82c0ef103a59d8a93fe65e88459fa979e7aa61d/bootloaders-0256-d5d9be77.zip)
- alpha0 [f2b27a63] (2021-02-04): [firmware-0256-f2b27a63.zip](https://gist.github.com/mathias-arm/15490d16d8cd801881838f5a5fbea4b1/raw/515371691a73d7b05d8d251bdb383347c334e34e/firmware-0256-f2b27a63.zip) / [bootloaders-0256-f2b27a63.zip](https://gist.github.com/mathias-arm/15490d16d8cd801881838f5a5fbea4b1/raw/abad457cbe02afed7b0f7bea3347b693d94c31c3/bootloaders-0256-f2b27a63.zip)

# `k20dx`

## `k20dx_frdmk64f_if`

|  Compiler  |  Version   |   Date     | Reporter     | HID/MSD/UART | Notes
|:----------:|------------|------------|--------------|:------------:|--------------
| `gcc_arm`  | [d5d9be77] | 2021/02/11 | @mathias-arm | ✅ / 🟧 / ✅  | (*) 
| `armclang` | [d5d9be77] | 2021/02/11 | @mathias-arm | ❌ / ❌ / ❌  | `An error has occurred`
| `armcc`    | [d5d9be77] | 2021/02/11 | @mathias-arm | ✅ / ✅ / ✅  |

(*): `DAPLINK` volume appears with working `DETAIL.TXT` and `ASSERT.TXT` with content:
```
Assert
File: ../../../source/hic_hal/freescale/iap/fsl_flash.c
Line: 2076
Source: Application
```

# `k26f`

## `k26f_frdmk32w042`

|  Compiler  |  Version   |   Date     | Reporter     | HID/MSD/UART | Notes
|:----------:|------------|------------|--------------|:------------:|--------------
| `gcc_arm`  | [d5d9be77] | 2021/02/11 | @mathias-arm | ✅ / 🟧 / ✅  | (*) 
| `armclang` | [d5d9be77] | 2021/02/11 | @mathias-arm | ✅ / ❌ / ✅  | MSD KO
| `armcc`    | [d5d9be77] | 2021/02/11 | @mathias-arm | ✅ / ✅ / ✅  | MSD Flash not tested

(*): `DAPLINK` volume appears with working `DETAIL.TXT` and `ASSERT.TXT` with content:
```
Assert
File: ../../../source/hic_hal/freescale/iap/fsl_flash.c
Line: 2076
Source: Application
```

# `lpc11u35`

## `lpc11u35_if`

|  Compiler  |  Version   |   Date     | Reporter     | HID/UART | Notes
|:----------:|------------|------------|--------------|:--------:|--------------
| `gcc_arm`  | [f2b27a63] | 2021/02/09 | @mathias-arm |  ✅  / ?  |
| `armclang` | [f2b27a63] | 2021/02/09 | @mathias-arm |  ✅  / ?  |
| `armcc`    | [f2b27a63] | 2021/02/09 | @mathias-arm |  ✅  / ?  |


# `max32625`

## `max32625_max32630fthr`

|  Compiler  |  Version   |   Date     | Reporter     | HID | MSD | UART | Notes
|:----------:|------------|------------|--------------|:---:|:---:|:----:|--------------
| `gcc_arm`  | [f2b27a63] | 2021/01/31 | @mathias-arm |  ❌  | ❌  |  ❌  | 
| `armclang` | [f2b27a63] | 2021/01/31 | @mathias-arm |  ❌  | ❌  |  ?  | Flashing failed "In application programming aborted due to an out of bounds address."
| `armcc`    | [f2b27a63] | 2021/01/31 | @mathias-arm |  ✅  | ✅  |  ?  |

# `sam3u2c`

## `sam3u2c_mkit_dk_dongle_nrf5x`

|  Compiler  |  Version   |   Date     | Reporter     | HID/MSD/UART | Notes
|:----------:|------------|------------|--------------|:------------:|--------------
| `gcc_arm`  | [d5d9be77] | 2021/02/11 | @mathias-arm | ❌ / ❌ / ❌  |
| `armclang` | [d5d9be77] | 2021/02/11 | @mathias-arm | ✅ / ❌ / 🟧  | MSD KO, Reset over UART KO
| `armcc`    | [d5d9be77] | 2021/02/11 | @mathias-arm | ✅ / 🟧 / 🟧  | Flash MSD KO, Reset over UART KO

