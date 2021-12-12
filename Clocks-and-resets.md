  [MMIO]    | description
------------|------------------------
 0xb8000200 | clock and reset controller

[MMIO]: ./Memory-map

## Registers

 offset | type  | name       | description
--------|-------|------------|------------------------------------------------------
 0x00   | u32   | CLKEN      | clock enable
 0x04   | u32   | CLKSEL     | clock select
 0x08   | u32   | CLKDIV     | clock divide
 0x0c   | u32   | PLLCON0    | PLL0 configuration
 0x10   | u32   | PLLCON1    | PLL1 configuration
 0x14   | u32   | PMCON      | power management control
 0x18   | u32   | IRQWAKECON | IRQ wake-up control
 0x1c   | u32   | IRQWAKEFLAG| IRQ wake-up flags
 0x20   | u32   | IPSRST     | reset lines


## Clocks

The clock tree of the WPCM450 consists of:

- An external 48MHz reference clock oscillator
- Two [PLLs](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L165), which can be individually enabled and configured
- [Clock enable gates](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L104) for every peripheral, allowing selection between [the 48MHz refclock, PLL0, PLL1, and GPIO 83](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/clocks.h#L61)
- [Clock selection muxes](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L135) for different parts of the chip
- [Clock dividers](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L151) for different parts of the chip


## Resets

In addition, the clock controller controls the [reset lines](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L189) of different parts of the chip.



## References

- [Registers (ATEN)](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/include/asm-arm/arch-wpcm450/regs-clock.h#L31)
