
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

