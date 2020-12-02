 Physical address   |  name  | description
--------------------|--------|------------------------------------------
  `0x00000000`      |        | DRAM
  `0x40000000`      |        | memory-mapped SPI flash
  `0xb0000000`      |  GCR   | [System Global Control Registers](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L26)
  `0xb0000200`      |  CLK   | [Clock Registers](./Clocks-and-resets)
  `0xb0001000`      |  MC    | [Memory controller](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L95)
  `0xb0002000`      |  MAC1  | [Ethernet MAC 1](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/drivers/net/arm/wpcm450_mac.c)
  `0xb0003000`      |  MAC2  | Ethernet MAC 2
  `0xb0005000`      |  USB2  | USB 2.0 device controller
  `0xb0006000`      |  USB1  | USB 1.1 device controller
  `0xb0010000`      |  VCD   |
  `0xb8000000`      |  UART0 | [UART0](./UARTs)
  `0xb8000100`      |  UART1 | [UART1](./UARTs)
  `0xb8000200`      |  PECI  | [PECI](https://en.wikipedia.org/wiki/Platform_Environment_Control_Interface) controller
  `0xb8000300`      |  GFXI  |
  `0xb8001000`      |  TIMER | [Timer](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L37)
  `0xb8002000`      |  AIC   | [Interrupt controller](./Interrupts)
  `0xb8003000`      |  GPIO  | GPIOs
  `0xb8004000`      |  TACH0 | tachometer 0
  `0xb8005000`      |  TACH1 | tachometer 1
  `0xb8006000`      |  I2C0  | I2C controllers
  `0xb8006100`      |  I2C1  |
  `0xb8006200`      |  I2C2  |
  `0xb8006300`      |  I2C3  |
  `0xb8006400`      |  I2C4  |
  `0xb8006500`      |  I2C5  |
  `0xb8007000`      |  PWM   |
  `0xb8008000`      |  KCS   |
  `0xb8009000`      |  ADC   |
  `0xb800b000`      |  AES   |
  `0xc0000000`      |        | memory-mapped SPI flash
  `0xc6000000`      |        | internal RAM, 0x400 bytes
  `0xc8000000`      |  FIU   | [boot SPI flash controller](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/drivers/mtd/spichips/hermon_spi.c#L32)
  `0xc8001000`      |  SHM   | Shared memory(?)


## Buses

- The [ATEN kernel](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/include/asm-arm/arch-wpcm450/map.h#L37)
  indicates that AHB starts at 0xb0000000 and APB starts at
  0xb8000000.

## References

- Memory map: [AMI](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L32),
  [ATEN](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/include/asm-arm/arch-wpcm450/map.h#L37)
