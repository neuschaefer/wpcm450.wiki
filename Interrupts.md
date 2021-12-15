The SoC has 32 interrupt lines:

 IRQ | description                     | IRQ | description
-----|---------------------------------|-----|--------------------------------
  0  | reserved                        |  16 | [Ethernet MAC 1 TX](./Ethernet)
  1  | [WDT](./Timers)                 |  17 | [Ethernet MAC 2 RX](./Ethernet)
  2  | [GPIO 0](./GPIOs-and-pinmux)    |  18 | [Ethernet MAC 2 TX](./Ethernet)
  3  | [GPIO 1](./GPIOs-and-pinmux)    |  19 | reserved
  4  | [GPIO 2](./GPIOs-and-pinmux)    |  20 | [USB 2.0 device controller](./USB)
  5  | [GPIO 3](./GPIOs-and-pinmux)    |  21 | [USB 1.1 device controller](./USB)
  6  | [PECI](./PECI)                  |  22 | [VCD](./Graphics)
  7  | [UART0](./UARTs)                |  23 | [I2C 3](./I2C)
  8  | [UART1](./UARTs)                |  24 | [tachometer 0](./PWM-and-Tachometer)
  9  | [KCS](./LPC)                    |  25 | [tachometer 1](./PWM-and-Tachometer)
 10  | [FIU](./SPI)                    |  26 | [I2C 0/1/2](./I2C)
 11  | [SHM](./Shared-Memory)          |  27 | [I2C 4](./I2C)
 12  | [timer 0](./Timers)             |  28 | [PWM](./PWM-and-Tachometer)
 13  | [timer 1](./Timers)             |  29 | [I2C 5](./I2C)
 14  | [timer 2/3/4](./Timers)         |  30 | reserved
 15  | [Ethernet MAC 1 RX](./Ethernet) |  31 | [ADC](./ADC)


## Interrupt controller

The _advanced interrupt controller_ (AIC) is configured through an MMIO block
at 0xb8002000.

A very similar interrupt controller is found in the Winbond W90N745 SoC.

 Offset  | type  | name  | description
---------|-------|-------|----------------------------------------------
 `0000`  |  u32  | SCR0  | Source control register 0
 `0004`  |  u32  | SCR1  | Source control register 1
  ...    |  ...  | ...   |
 `007c`  |  u32  | SCR31 | Source control register 31
 `0084`  |  u32  | GEN   | Interrupt group enable control register
 `0088`  |  u32  | GRSR  | Interrupt group raw status register
 `0100`  |  u32  | IRSR  | Interrupt raw status register
 `0104`  |  u32  | IASR  | Interrupt active status register
 `0108`  |  u32  | ISR   | Interrupt status register
 `010c`  |  u32  | IPER  | Interrupt priority encoding register
 `0110`  |  u32  | ISNR  | Interrupt source number register
 `0114`  |  u32  | IMR   | Interrupt mask register
 `0118`  |  u32  | OISR  | Output interrupt status register
 `0120`  |  u32  | MECR  | Mask enable command register
 `0124`  |  u32  | MDCR  | Mask disable command register
 `0128`  |  u32  | SSCR  | Source set command register
 `012c`  |  u32  | SCCR  | Source clear command register
 `0130`  |  u32  | EOSCR | End of service command register


## References

- Register definitions: [ATEN](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/include/asm-arm/arch-wpcm450/regs-irq.h), [AMI](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L60)
- [AMI driver](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/arch/arm/soc-wpcm450/wpcm450_irq.c), [ATEN driver](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/arch/arm/mach-wpcm450/irq.c)
- [Upstream driver](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/irqchip/irq-wpcm450-aic.c)
- [Winbond W90N745 datasheet](https://www.keil.com/dd/docs/datashts/winbond/w90n745_ds.pdf)
