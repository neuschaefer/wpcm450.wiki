The WPCM450's SDRAM controller connects the chip with DDR-2 memory.

 device |  [MMIO]    | description
--------|------------|------------------------
  DRAM  | 0x00000000 | DRAM access window
  MC    | 0xb0001000 | Memory controller register interface

[MMIO]: ./Memory-map
[IRQ]: ./Interrupts


Part of the DRAM can be used by the [GPU](./Graphics), and the CPU can be
excluded from writing to this part.


## Registers

TODO


## References

- [Register list](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L95)
