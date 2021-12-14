  [MMIO]    | description
------------|------------------------
 0xb0000200 | clock and reset controller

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


### PLLs (PLLCONx)

```
 reference  +---------+             +---------------+       +---------+  output
 ---------->| input   |------------>|               |---.-->| output  |------->
 (48 MHz)   | divider |             |  comparator   |   |   | divider |
            +---------+             |    and        |   |   +---------+
                        feedback    |  oscillator   |   |
                       .----------->|               |   |
                       |            +---------------+   |
                       |                                |
                       |              +----------+      |
                       '--------------| feedback |<-----'
                                      | divider  |
                                      +----------+

```

The two PLLs are each controlled by a 32-bit register containing multiple fields:

 bits  | name  | description
-------|-------|---------------------------------------------
 0:5   | INDV  | input divider
 8:10  | OTDV  | output divider
 12    | PWDEN | powerdown enable
 13    | PRST  | PLL reset mode
 16:24 | FBDV  | feedback divider


The output frequency is calculated as:

   Fout  =  Fref  / (INDV+1)  * (FBDV+1)  / (OTDV+1)


### Clock enables (CLKEN)

(Information currently based on [AMI source code](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L104))

 bit | name   | description                              | bit | name   | description
-----|--------|------------------------------------------|-----|--------|----------------------
  0  | FIU    | [SPI flash controller](./SPI)            | 16  | SMB5   |
  1  | XBUS   | [XBUS](./XBUS)                           | 17  | HUART  |
  2  | KCS    |                                          | 18  | PWM    |
  3  | GDMA   |                                          | 19  | TIMER0 |
  4  | SHM    |                                          | 20  | TIMER1 |
  5  | RNG    |                                          | 21  | TIMER2 |
  6  | EMC0   | [Ethernet MAC 0](./Ethernet)             | 22  | TIMER3 |
  7  | EMC1   | [Ethernet MAC 1](./Ethernet)             | 23  | TIMER4 |
  8  | USB0   |                                          | 24  | MFT0   |
  9  | USB1   |                                          | 25  | MFT1   |
 10  | AES    |                                          | 26  | WDT    |
 11  | UART0  |                                          | 27  | ADC    |
 12  | UART1  |                                          | 28  | --     |
 13  | SMB2   |                                          | 29  | --     |
 14  | SMB3   |                                          | 30  | SMB0   |
 15  | SMB4   |                                          | 31  | SMB1   |


## Resets

In addition, the clock controller controls the [reset lines](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/include/wpcm450/hwdef.h#L189) of different parts of the chip.



## References

- [Registers (ATEN)](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/include/asm-arm/arch-wpcm450/regs-clock.h#L31)
