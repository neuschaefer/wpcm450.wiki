The WPCM450 supports pulse-width modulation (PWM) output and fan speed measurement (in the "fan tachometer").

 device    | [MMIO]     | [IRQ]    | comments
-----------|------------|----------|---------
 tacho 0   | 0xb8004000 | 24       |
 tacho 1   | 0xb8005000 | 25       |
 PWM       | 0xb8007000 | 28       |
 more PWM  | 0xb8007100 | 28       | requires at least [chip version](./Global-control-registers#PDID) Z2

[MMIO]: ./Memory-map
[IRQ]: ./Interrupts


## PWM

There are four PWM channels per PWM module. Before chip version Z2, there is only one module, but from Z2 there are two.
On NPCM750, the PWM modules are 0x1000 bytes apart, but on WPCM450 they are 0x100 bytes apart.


## Tacho

There are two tacho modules (vs. eight on NPCM750).


## References

- Dell drivers: [fan tacho](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/fantach/fantach_driver/aess_fansensordrv.c) ([header](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/fantach/fantach_driver/aess_fansensordrv.h)),
 [PWM](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/pwm/pwm_driver/aess_pwmdrv.c) ([header](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/pwm/pwm_driver/aess_pwmdrv.h))
- [Combined tacho/PWM mainline driver for NPCM750](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/hwmon/npcm750-pwm-fan.c)