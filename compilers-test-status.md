# Builds

You can download the latest build to test on currently supported targets:
- v0257-rc1 [[c782a5ba](https://github.com/ARMmbed/DAPLink/tree/c782a5ba907377658bc28aa8d132a0fa44543687)] (2022-02-04): [firmware-0257-c782a5ba.zip](https://gist.github.com/mathias-arm/d97847c3181467b16bd2d0124d5de774/raw/4409858b0c143573acab8ee0f4c21cd8e2ab7cf0/firmware-0257-c782a5ba.zip) / [bootloaders-0257-c782a5ba.zip](https://gist.github.com/mathias-arm/d97847c3181467b16bd2d0124d5de774/raw/4409858b0c143573acab8ee0f4c21cd8e2ab7cf0/bootloaders-0257-c782a5ba.zip)

In the `.zip` files the binaries built with the following compiler versions:

- `armcc`: ARM Compiler 5.06 update 7 (build 960)
- `armclang`: Arm Compiler for Embedded 6.17
- `gcc`: gcc version 10.3.1 20210621 (release) (GNU Arm Embedded Toolchain 10.3-2021.07)

# `k20dx`

Tested with `k20dx_frdmk66f_if`

|  Compiler  | Version |   Date     | ROG | Notes
|:----------:|:-------:|:----------:|:---:|--------------
| `armcc`    |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)
| `armclang` |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)
| `gcc_arm`  |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)

# `kl26z`

Tested with `kl26z_microbit_if`

|  Compiler  | Version |   Date     | ROG | Notes
|:----------:|:-------:|:----------:|:---:|--------------
| `armcc`    |   rc1   | 2022/02/04 | ✅  | All boards passed (quick)
| `armclang` |   rc1   | 2022/02/04 | ✅  | All boards passed (quick)
| `gcc_arm`  |   rc1   | 2022/02/04 | ✅  | All boards passed (quick)

# `kl27z`

Tested with `kl27z_microbit_if`

|  Compiler  | Version |   Date     | ROG | Notes
|:----------:|:-------:|:----------:|:---:|--------------
| `armcc`    |   rc1   | 2022/02/04 | ✅  | All boards passed (quick)
| `armclang` |   rc1   | 2022/02/04 | ✅  | All boards passed (quick)
| `gcc_arm`  |   rc1   | 2022/02/04 | ✅  | All boards passed (quick)

# `lpc11u35`

Tested with `lpc11u35_lpc4088qsb_if`

|  Compiler  | Version |   Date     | ROG | Notes
|:----------:|:-------:|:----------:|:---:|--------------
| `armcc`    |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)
| `armclang` |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)
| `gcc_arm`  |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)

# `lpc55s69`

Tested with `lpc55s69_nrf52840dk_test_if`

|  Compiler  | Version |   Date     | ROG | Notes
|:----------:|:-------:|:----------:|:---:|--------------
| `gcc_arm`  |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)

# `lpc4322`

Tested with `lpc4322_lpc55s69xpresso_if`

|  Compiler  | Version |   Date     | ROG | Notes
|:----------:|:-------:|:----------:|:---:|--------------
| `armcc`    |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)
| `armclang` |   rc1   | 2022/02/05 | 🟧  | 1 UART test Failed (quick)
| `gcc_arm`  |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)

# `max32625`

Tested with `max32625_max32630fthr_if`

|  Compiler  | Version |   Date     | ROG | Notes
|:----------:|---------|------------|:---:|--------------
| `armclang` |   rc1   | 2022/02/05 | ❌  | UART Failure (quick), interface corrupts bootloader
| `armcc`    |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)
| `gcc_arm`  |   rc1   | 2022/02/05 | 🟧  | 1 UART test Failed (quick)

# `nrf52820`

Tested with `nrf52820_microbit_if`

|  Compiler  | Version |   Date     | ROG | Notes
|:----------:|:-------:|:----------:|:---:|--------------
| `armcc`    |   rc1   | 2022/02/04 | ✅  | All boards passed (quick)
| `armclang` |   rc1   | 2022/02/04 | ✅  | All boards passed (quick)
| `gcc_arm`  |   rc1   | 2022/02/04 | ✅  | All boards passed (quick)

# `sam3u2c`

Tested with `sam3u2c_mkit_dk_dongle_nrf5x` (nRF52840-DK)

|  Compiler  | Version |   Date     | ROG | Notes
|:----------:|---------|------------|:---:|--------------
| `armcc`    |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)
| `armclang` |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)
| `gcc_arm`  |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)

# `stm32f103cb`

Tested with `stm32f103xb_stm32f207zg_if`

|  Compiler  | Version |   Date     | ROG | Notes
|:----------:|:-------:|:----------:|:---:|--------------
| `armclang` |  beta5  | 2022/01/24 | ❌  | (*)
| `armcc`    |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)
| `gcc_arm`  |   rc1   | 2022/02/05 | ✅  | All boards passed (quick)

(*): All boards passed (quick), but interface corrupts bootloader

ROG: ❌ / 🟧 / ✅

# Historical Builds

You can download the latest build to test on currently supported targets:
- v0257-beta5 [[d0bee856](https://github.com/ARMmbed/DAPLink/tree/d0bee856f277b9394e1850d06f05960caa88f3f5)] (2022-01-24): [firmware-0257-d0bee856.zip](https://gist.github.com/mathias-arm/86247f8e4b691fc859146dedc0470dbc/raw/6742b466317ece8c7806198bfb1dc034fbfdb3f2/firmware-0257-d0bee856.zip) / [bootloaders-0257-d0bee856.zip](https://gist.github.com/mathias-arm/86247f8e4b691fc859146dedc0470dbc/raw/6742b466317ece8c7806198bfb1dc034fbfdb3f2/bootloaders-0257-d0bee856.zip)
- v0257-beta4 [[ebfa1cbe](https://github.com/ARMmbed/DAPLink/tree/ebfa1cbea81f5d7e64d2d59efa9e6227a2317667)] (2022-01-12): [firmware-0257-ebfa1cbe.zip](https://gist.github.com/mathias-arm/1ef948bc62f49304be1cf9b254e96a23/raw/f4d2cd35fdec558d7a386edee622256f9c614417/firmware-0257-ebfa1cbe.zip) / [bootloaders-0257-ebfa1cbe.zip](https://gist.github.com/mathias-arm/1ef948bc62f49304be1cf9b254e96a23/raw/f4d2cd35fdec558d7a386edee622256f9c614417/bootloaders-0257-ebfa1cbe.zip)
- v0257-beta3 [[172195e7](https://github.com/ARMmbed/DAPLink/tree/172195e78f7eff4aaf811c88315de29ee3d2e33e)] (2022-01-02): [firmware-0257-172195e7.zip](https://gist.github.com/mathias-arm/ce02a51541cdc85ae4de09a12ae10f6e/raw/ce3e9624facebafe4715d104f0f75a90f9c862b7/firmware-0257-172195e7.zip) / [bootloaders-0257-172195e7.zip](https://gist.github.com/mathias-arm/ce02a51541cdc85ae4de09a12ae10f6e/raw/ce3e9624facebafe4715d104f0f75a90f9c862b7/bootloaders-0257-172195e7.zip)
- v0257-beta2 [[798b9e73](https://github.com/ARMmbed/DAPLink/tree/798b9e738a8c20542ca2c0d383c581383f64681d)] (2021-12-20): [firmware-0257-798b9e73.zip](https://gist.github.com/mathias-arm/a099b8a609bbbdea91a7bda718a9706f/raw/6c22c859977b1c5d8163e67a4021b1dbc4bf58c8/firmware-0257-798b9e73.zip) / [bootloaders-0257-798b9e73.zip](https://gist.github.com/mathias-arm/a099b8a609bbbdea91a7bda718a9706f/raw/6c22c859977b1c5d8163e67a4021b1dbc4bf58c8/bootloaders-0257-798b9e73.zip)
- v0257-beta1 [[6ff1ee54](https://github.com/ARMmbed/DAPLink/tree/6ff1ee547b47c2da1a8ba291f1b8475aa874d2f5)] (2021-12-06): [firmware-0257-6ff1ee54.zip](https://gist.github.com/mathias-arm/e0ce77965053d220c68ab03246aa43d9/raw/0042037f605f6ab4203d58684fb45696a0f11134/firmware-0257-6ff1ee54.zip) / [bootloaders-0257-6ff1ee54.zip](https://gist.github.com/mathias-arm/e0ce77965053d220c68ab03246aa43d9/raw/0042037f605f6ab4203d58684fb45696a0f11134/bootloaders-0257-6ff1ee54.zip)
- alpha9 [ba9078b7] (2021-10-15): [firmware-0256-ba9078b7.zip](https://gist.github.com/mathias-arm/a5cd6bc2678cf2d19c2fe616bf70a09a/raw/2689535f119563c9ccd6fdc950694b689df09467/firmware-0256-ba9078b7.zip) / [bootloaders-0256-ba9078b7.zip](https://gist.github.com/mathias-arm/a5cd6bc2678cf2d19c2fe616bf70a09a/raw/2689535f119563c9ccd6fdc950694b689df09467/bootloaders-0256-ba9078b7.zip)
- alpha8 [fb4b2292] (2021-09-19): [firmware-0256-fb4b2292.zip](https://gist.github.com/mathias-arm/1dee34aef676b2c763defeee3e05c414/raw/8962d23f54afda965032dd39b2ed930adcae87c5/firmware-0256-fb4b2292.zip) / [bootloaders-0256-fb4b2292.zip](https://gist.github.com/mathias-arm/1dee34aef676b2c763defeee3e05c414/raw/8962d23f54afda965032dd39b2ed930adcae87c5/bootloaders-0256-fb4b2292.zip)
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
- `gcc10`:
   - alpha8 and later: gcc version 10.3.1 20210621 (release) (GNU Arm Embedded Toolchain 10.3-2021.07)
   - alpha7 and earlier: gcc version 10.2.1 20201103 (release) (GNU Arm Embedded Toolchain 10-2020-q4-major)
- `gcc` / `gcc9`: gcc version 9.3.1 20200408 (release) (GNU Arm Embedded Toolchain 9-2020-q2-update)

