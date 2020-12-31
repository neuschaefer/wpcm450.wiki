There are a few registers of miscellaneous purpose at `0xb0000000`, called the _system global control registers_.

 address      | name   | description
--------------|--------|-----------------------------------------
 `0xb0000000` | PDID   |
 `0xb0000004` | PWRON  |
 `0xb000000c` | MFSEL1 | [Multi-function selection register 1](./GPIOs-and-pinmux#Pinmux)
 `0xb0000010` | MFSEL2 | Multi-function selection register 2
 `0xb000003c` | INTCR  |
 `0xb0000108` | ETSR   |


## References

- [List of registers (AMI)](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L26)
- [MFSEL bit definitions](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwdef.h#L69)
- [MFSEL1 usage in ATEN USB driver](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/drivers/usb/gadget/wpcm450/wpcm450_vusbhs_dev.c#L256)
