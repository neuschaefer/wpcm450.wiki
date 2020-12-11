The clock tree of the WPCM450 consists of:

- An external 48MHz reference clock oscillator
- Two [PLLs](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L165), which can be individually enabled and configured
- [Clock enable gates](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L104) for every peripheral, allowing selection between [the 48MHz refclock, PLL0, PLL1, and GPIO 83](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/clocks.h#L61)
- [Clock selection muxes](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L135) for different parts of the chip
- [Clock dividers](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L151) for different parts of the chip


In addition, the clock controller controls the [reset lines](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L189) of different parts of the chip.
