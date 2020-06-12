 Physical address                                                                                                    | Description
---------------------------------------------------------------------------------------------------------------------|------------------------------------------
[0x00000000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/include/asm-arm/arch-wpcm450/map.h#L66)   | DRAM
 0x40000000                                                                                                          | memory-mapped SPI flash
[0xb0000000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L33)   | [System Global Control Registers](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L26)
[0xb0000200](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L34)   | [Clock Registers](./Clocks-and-resets)
[0xb0001000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L35)   | [Memory controller](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L95)
[0xb0002000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L36)   | [Ethernet MAC 1](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/drivers/net/arm/wpcm450_mac.c)
[0xb0003000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L37)   | Ethernet MAC 2
[0xb0005000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/include/asm-arm/arch-wpcm450/map.h#L108)  | USB 2.0 device controller
[0xb0006000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/include/asm-arm/arch-wpcm450/map.h#L113)  | USB 1.1 device controller
[0xb0010000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L40)   | "VCD"
[0xb8000000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L41)   | [UART0](./UARTs)
[0xb8000100](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L42)   | [UART1](./UARTs)
[0xb8000200](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L43)   | PECI
[0xb8000300](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L44)   | "GFXI"
[0xb8001000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L45)   | [Timer](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L37)
[0xb8002000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L46)   | [Interrupt controller](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L60)
[0xb8003000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L47)   | GPIO
[0xb8004000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L48)   | tachometer 0
[0xb8005000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L49)   | tachometer 1
[0xb8006000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L50)   | I2C0
[0xb8006100](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L51)   | I2C1
[0xb8006200](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L52)   | I2C2
[0xb8006300](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L53)   | I2C3
[0xb8006400](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L54)   | I2C4
[0xb8006500](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L55)   | I2C5
[0xb8007000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L56)   | PWM
[0xb8008000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L57)   | KCS
[0xb8009000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L58)   | ADC
[0xb800b000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L59)   | AES
 0xc0000000                                                                                                          | memory-mapped SPI flash
[0xc6000000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L67)   | internal RAM, 0x400 bytes
[0xc8000000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L69)   | "FIU"/[boot SPI flash controller](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/drivers/mtd/spichips/hermon_spi.c#L32)
[0xc8001000](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwmap.h#L71)   | Shared memory(?)
