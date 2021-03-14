The Analog-Digital Converter (ADC) provides eight channels for analog-digital conversion.

The register layout (at [0xb800b000](./Memory-map)) is compatible with the one in NPCM750's ADC.

The following channels are known:

|       | 0     | 1     | 2     | 3     | 4     | 5     | 6     | 7
|-------|-------|-------|-------|-------|-------|-------|-------|---------
|Dell   | ADCI0 | ADCI1 | N/A   | VSB12 | VDD33 | N/A   | N/A   | ADC12

## References

- [Dell driver](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/adc/adc_driver/aess_adcsensordrv.c) ([header](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/adc/adc_driver/aess_adcsensordrv.h))
- [Mainline driver for NPCM750](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/iio/adc/npcm_adc.c)
