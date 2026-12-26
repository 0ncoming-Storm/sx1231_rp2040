# sx1231_rp2040

RP2040 HAL SPI adapter for the `sx1231` driver crate. It implements
`SX1231_Driver.Radio_Bus` over `RP.SPI` on SPI1.

This crate targets RP2040 firmware built with `arm-eabi` and `rp2040_hal`.
The codec and driver stay in the hardware-agnostic `sx1231` crate.

## Dependencies

- `sx1231 ~0.1.0`
- `rp2040_hal ^3.0.0-alpha2` (pinned to the upstream `3.x` branch)
- `light_tasking_rp2040 ^16.1.0`

## Feather RP2040 RFM69 pinout

- SPI1 bus:
  - SCK = GPIO14
  - MOSI = GPIO15
  - MISO = GPIO8
- Control pins:
  - CS = GPIO16 (output, initially high)
  - RST = GPIO17 (output, initially low)
  - DIO0 = GPIO21 (input, pull-down)

SPI1 is configured as master, 8-bit, mode 0 (polarity low, phase rising
edge), 4 MHz.

## API

- `RP2040_Bus (Port : access RP.SPI.SPI_Port)`: derived type that implements
  `SX1231_Driver.Radio_Bus`.
- `Configure_Bus (Bus)`: checks that the port uses SPI1, configures GPIO8,
  GPIO14, and GPIO15 for SPI1, sets the 4 MHz SPI mode, and configures CS,
  RST, and DIO0.
- `SPI_Transfer`: drives CS low, shifts every byte through timed `Transmit`
  and `Receive` calls so TX and RX move together in one CS-low frame, and
  drives CS high. Each byte has a 2 ms timeout.
- `Set_Reset`: drives RST high when `Active = True` and low otherwise.
- `Read_DIO0`: reads GPIO21.
- `Delay_Us` and `Now_Ms`: implemented with `Ada.Real_Time`.
- `Boot_Session_Id`: returns a `U8` boot-session id for
  `SX1231_Net.Net_Config.Session_Id`. It samples bit 0 of the RP2040 ROSC
  `RANDOMBIT` register at `16#4006_001C#` (ROSC base `16#4006_0000#` +
  offset `16#1C#`; verified in the pinned `rp2040_hal` 3.x
  `RP2040_SVD.ROSC` package) 32 times and folds the samples into a byte.
  Entropy is for session uniqueness only, not security.

No SPI or GPIO work is done inside interrupt handlers.

## SPARK status

This adapter stays at `SPARK_Mode (Off)`: it accesses RP2040 HAL peripherals
and volatile SPI1 MMIO registers, which are outside SPARK's model. Every loop
is bounded: the FIFO polling loops use `Poll_Limit = 50_000`, and the SPI and
control loops iterate over fixed array ranges or the configured iteration
bound.

## Related crates

- [sx1231](https://github.com/0ncoming-Storm/sx1231) — the driver
  whose `Radio_Bus` interface this crate implements.
- [sx1231_net](https://github.com/0ncoming-Storm/sx1231_net) — link
  layer that can run over this adapter (see `Boot_Session_Id`).

## License

MIT. See `LICENSE`.
