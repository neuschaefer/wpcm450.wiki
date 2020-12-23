There are a few registers of miscellaneous purpose at `0xb0000000`, called the _system global control registers_.

 offset   | name   | description
----------|--------|-----------------------------------------
 `0000`   | PDID   |
 `0004`   | PWRON  |
 `000c`   | MFSEL1 | Multi-function selection register 1
 `0010`   | MFSEL2 | Multi-function selection register 2
 `003c`   | INTCR  |
 `0108`   | ETSR   |


## References

- [List of register (AMI)](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L26)