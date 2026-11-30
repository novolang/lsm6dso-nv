# Changelog

## 0.3.1 — 2026-11-30

### Changed

- `lsm6dsox_ucf` reads a hexadecimal digit with `ascii.hex_value` in place of its private `hex_of`, 10 lines.  No signature or answer of the package changed.
- The toolchain floor is 0.26.7, the release whose `ascii` calls are admitted in a library that sets the embedded tier.

## 0.3.0 — 2026-11-24

The register reads and writes, and the bus set-up, are devices-nv's `RegPort` and `wiring_*` functions, and `Lsm6dsoPort` is smaller by them.  The release depends on devices-nv 0.4.1.

### Breaking

- **`Lsm6dsoPort` has the supertrait `RegPort` and no longer declares `read_regs` and `write_reg`.**  A type that implements `Lsm6dsoPort` for a bus of its own moves those two methods, unchanged, into an `impl RegPort`.  *Migration:* with `use dev_bus.{ RegPort }`,

  ```novo
  impl RegPort for MyPort
      fn read_regs(self, reg: Int, n: Int, var dst: DevBytes) -> Bool [hw]
          ...
      fn write_reg(self, reg: Int, v: Int) -> Bool [hw]
          ...

  impl Lsm6dsoPort for MyPort
      ...                      // the other methods stay where they are
  ```

  The package's own types are migrated.  A caller that holds one of them is unaffected.

### Deprecated

- `i2c_setup`, `spi_setup`, `irq_level_of`, `reg_read`, `reg_write`, `reg_update`: each is a one-line function over the method or the `wiring_*` function that replaces it, warns W1001 at a call with the replacement named, and is removed in the next release.  `Lsm6dsoPort` itself is the driver's trait and stays.

### Changed

- The register helpers the module carried (`reg_read`, `reg_write`, `reg_update` over its port) are devices-nv's `RegPort` methods (`read_reg`, `write_reg_verified`, `update_reg_verified` and the others); the module calls them as `p.read_reg(reg)`.
- The bus set-up and the interrupt-level read are devices-nv's `wiring_i2c_setup`, `wiring_spi_setup` and `wiring_irq_level`, called with the part's rate and mode.
- Image size on nrf52840-dk, `.text` plus read-only data, before and after: 16,260 bytes before and after on the read-out (nrf52-qemu: 8,352 and 8,352).

## 0.2.0 — 2026-11-23

The package asks for embedded-hal-nv ^0.4.0 (was ^0.3.2) and devices-nv ^0.4.0 (was ^0.3.2), the minor of both trait packages that the other drivers and the board packages ask for, so one version of each serves a program that takes this package beside any of them.  Under the older ranges, a program that named this package and a driver on 0.4 stopped with "no version of 'embedded-hal-nv' satisfies every requirement".

The minor moves because devices-nv 0.4.0's `GyroRange` has a value for the part's ±125 dps range, and the driver answers for it.

- `gyro_range_of` answers `GyroRange125dps` when FS_125 is set, whatever FS_G holds; it answered `GyroRange250dps`, or the range FS_G names.  `gyro_range` and `gyro_range_read` follow.
- `gyro_fs_of` answers 0 for `GyroRange125dps` and -1 for the four ranges the part does not have, `GyroRange15dps`, `GyroRange31dps`, `GyroRange62dps` and `GyroRange4000dps`.  `gyro_range_write` and the trait's `gyro_set_range` set FS_125 for ±125 dps and refuse those four without a bus access; `gyro_range_write_125` is `gyro_range_write` with `GyroRange125dps`.
- `udps_per_count` takes the step of the other four ranges from FS_G, 8750 micro-degrees per second for ±250 dps and a doubling per code, in place of a `match` on the range.
- The inherent `accel_mode` of `Lsm6dso` and `Lsm6dsoSpi`, which answers the power mode, is `accel_power_mode`.  devices-nv 0.4.0's `Accelerometer` has a method `accel_mode` of another type, and a call of the inherent method beside it does not compile with the 0.26.1 toolchain (bugs/codegen-llvm/an-inherent-method-that-shadows-a-trait-default-method-with-another-return-type-emits-invalid-ir.md).  `set_accel_mode`, `gyro_mode` and `set_gyro_mode` keep their names.

The device program builds for the boards its README names, flash nrf52840-dk 27,368 B before and 27,232 B after; nrf54lm20-dk 28,448 B before and 28,308 B after; frdm-mcxn947 29,096 B before and 29,004 B after; nrf52-qemu 15,508 B before and 15,516 B after.

## 0.1.0

The first release: a driver for ST's LSM6DSO six-axis inertial module on an
I2C or an SPI bus.

- `Lsm6dso` (I2C) and `Lsm6dsoSpi` (SPI), the types a board's device table
  builds, implementing devices-nv's `Accelerometer`, including the FIFO,
  `Gyroscope`, `Imu`, `Thermometer` and `Identifiable`, with their own
  methods for the rates in thousandths of a hertz, the power modes, the
  ±125 dps range, the interrupt pins, the FIFO with both sensors' words,
  the self-tests and register access.
- The register access as functions over `Lsm6dsoPort`, a trait that a type
  holding a bus implements, and the framing of each bus as functions over
  `I2cBus` and `SpiBus`.  An SPI read carries no dummy byte, and neither bus
  has an increment bit of its own: the address advances while IF_INC is
  set, which `begin` sets.
- Readings in milli-g at 0.061 to 0.488 mg a count and in milli-degrees per
  second at 4.375 to 70 mdps a count, converted with the full scales read
  in the transaction before the sample, the accelerometer's full-scale code
  in the order of Table 45.
- The output data rates from 12.5 Hz to 6664 Hz and the accelerometer's 1.6
  Hz, the dependence of code 1011 on XL_HM_MODE, and the high-performance
  and low-power modes of each sensor.
- The FIFO as an option: off after `begin`, on in continuous mode through
  `fifo_begin`, with the accelerometer's words and, when asked, the
  gyroscope's.
- The self-tests of both sensors as functions that answer the change, and
  comparisons with Table 2's limits.
- A reset with SW_RESET, finished when the bit reads 0, after the register
  bank is set to the user bank, then block data update, the address
  increment, I3C off, I2C off on SPI and the data-ready masked while the
  filters settle.
- The suite runs over a double of the part on both buses and covers every
  line of `src/`.
- The LSM6DSOX's machine learning core and finite state machine, in the new
  modules `lsm6dsox`, `lsm6dsox_ucf` and `lsm6dsox_host`, from ST's
  application notes AN5272 and AN5273 (cited by number, not read), ST's
  platform-independent driver and the `.ucf` files of ST's repository:
  - the register banks of FUNC_CFG_ACCESS, `bank_set` and `bank_get`, and the
    visits to the embedded bank (`emb_read`, `emb_write`, `emb_update`) that
    put the user bank back also when the work failed;
  - the MLC: enable, initialisation request, rate, the output of each of the
    eight trees, the status register and the interrupt routing;
  - the FSM: the programs enabled, the initialisation request, rate, the 16
    output bytes, the status registers and the interrupt routing;
  - `conf_load`, which loads a configuration given as a list of register
    writes, and `conf_load_text`, which reads the text of a `.ucf` file where
    it lies and allocates nothing;
  - the reader of the `.ucf` text, `ucf_next`, `ucf_count`, `ucf_line_of`, and
    the finder of the class names in its comments, `ucf_label_at` and
    `ucf_label_len`; for a program on a computer, `ucf_parse`,
    `ucf_error_line` and `ucf_text` build the list of writes and print it back;
  - `Lsm6dsox` and `Lsm6dsoxSpi`, the types that declare an `Lsm6dso` or an
    `Lsm6dsoSpi` to be an LSM6DSOX, since WHO_AM_I is 0x6C on both parts;
  - a device program, `examples/mlc_activity.nv`, that loads ST's "Activity
    recognition for mobile" file as a package asset and prints the class, and
    `tests/device_build.sh` and `tests/coverage.sh`;
  - the three `.ucf` files of ST in `tests/data`, with their licence (BSD
    3-Clause) and origin, and a second suite, `tests/lsm6dsox_tests.nv`.
- The manifest declares the embedded tier.

### Known

- Hardware verification: NOT VERIFIED.  No board carries an LSM6DSO or an
  LSM6DSOX.
- The pedometer, tilt and significant motion, the event detectors, the sensor hub, the auxiliary SPI and OIS, the ultra-low-power
  mode, the filters and the timestamp are NOT IMPLEMENTED.
- The data sheet read is DS12140 Rev 3 (June 2024).  The self-test
  procedure is ST's `lsm6dso_self_test` example, with a count of samples in
  place of its 100 ms waits, since the driver has no timer.
- The device program builds for the nRF52840 DK and the nRF54LM20 DK, whose
  board packages answer for I2C and SPI as absent hardware: on those images
  `begin` answers `false` until the boards drive the buses.  The gap is
  tracked by `features/embedded-devex/nordic-twim-i2c-driver.md`.
- Training a decision tree and writing a finite state machine program are NOT
  IMPLEMENTED: ST's tools produce the `.ucf` file.  The JSON and the C-header
  formats of ST's current repository are NOT IMPLEMENTED.  The FSM's long
  counter, the latched or pulsed mode of the embedded interrupts and the
  sensor hub's use by the MLC are NOT IMPLEMENTED.
- The application notes AN5272 and AN5273 and the data sheet of the LSM6DSOX
  were not read: ST's server refused the requests.
