There are a few registers of miscellaneous purpose at `0xb0000000`, called the _system global control registers_.

 offset   | name   | description
----------|--------|-----------------------------------------
 `0000`   | PDID   |
 `0004`   | PWRON  |
 `000c`   | MFSEL1 | Multi-function selection register 1
 `0010`   | MFSEL2 | Multi-function selection register 2
 `003c`   | INTCR  |
 `0108`   | ETSR   |


## MFSEL1/MFSEL2: Multi-function selection registers

MFSEL1 and MFSEL2 control the function associated with the SoC's pins.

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

- [List of registers (AMI)](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L26)
- [MFSEL bit definitions](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwdef.h#L69)
- [MFSEL1 usage in ATEN USB driver](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/drivers/usb/gadget/wpcm450/wpcm450_vusbhs_dev.c#L256)
