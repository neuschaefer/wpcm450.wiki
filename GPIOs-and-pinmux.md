The GPIO controller has an [MMIO window](./Memory-map) at `0xb8003000`, and four [interrupt lines](./Interrupts) (2,3,4,5).



## Pinmux

Pin multiplexing is configured through the multifunction selection registers
[MFSEL1](./Global-control-registers) and [MFSEL2](./Global-control-registers).

### MFSEL1

 bits  | name      | description
-------|-----------|---------------------------------------
  3    | SCS1SEL   | enable SPI chip select 1
  4    | SCS2SEL   | enable SPI chip select 2
  5    | SCS3SEL   | enable SPI chip select 3
  9    | BSPSEL    | serial port...
 10    | HSP1SEL   | serial port pins 1
 11    | HSP2SEL   | serial port pins 2
 12    | R1ERRSEL  | [Ethernet](./Ethernet)...
 13    | R1MDSEL   | Ethernet MAC 1 MDIO
 14    | RMII2SEL  | Ethernet...
 15    | R2ERRSEL  | Ethernet...
 16    | R2MDSEL   | Ethernet...
 20:18 | DVOSEL    |
 21    | CLKOSEL   |
 23    |           | something related to USB
 24    | GSPISEL   |
 26    | MBEN      |

### MFSEL2

 bits  | name      | description
-------|-----------|---------------------------------------
 19    | PWM3SEL   |


## References

- [OpenBMC pinctrl/GPIO driver for NPCM7xx](https://github.com/openbmc/linux/blob/dev-5.8/drivers/pinctrl/nuvoton/pinctrl-npcm7xx.c)
- [Dell GPIO driver](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/gpio/gpio_driver/aess_gpiodrv.c) ([definitions](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/gpio/gpio_driver/aess_gpiodrv.h))
