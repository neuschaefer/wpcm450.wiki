The SoC has an interrupt controller with 32 interrupt lines:

 IRQ | description                     | IRQ | description
-----|---------------------------------|-----|--------------------------------
  0  | Reserved                        |  16 | Ethernet MAC 1 TX
  1  | WDT                             |  17 | Ethernet MAC 2 RX
  2  | GPIO 0                          |  18 | Ethernet MAX 2 TX
  3  | GPIO 1                          |  19 | Reserved
  4  | GPIO 2                          |  20 | USB 2.0 device controller
  5  | GPIO 3                          |  21 | USB 1.1 device controller
  6  | PECI                            |  22 | VCD
  7  | UART0                           |  23 | I2C 3
  8  | UART1                           |  24 | tachometer 0
  9  | KCS                             |  25 | tachometer 1
 10  | FIU                             |  26 | I2C 0/1/2
 11  | SHM                             |  27 | I2C 4
 12  | timer 0                         |  28 | PWM
 13  | timer 1                         |  29 | I2C 5
 14  | timer 2/3/4                     |  30 | reserved
 15  | Ethernet MAC 1 RX               |  31 | ADC


## Interrupt controller

- [AMI driver](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/arch/arm/soc-wpcm450/wpcm450_irq.c)
- [Register definitions](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/include/asm-arm/arch-wpcm450/regs-irq.h)
