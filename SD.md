Some types/revisions of the WPCM450 have an SD/MMC controller, which is used on
Dell boards to implement certain [iDRAC](./Dell-iDRAC) features.

The controller follows the SDHCI specification.

 device | [MMIO]     | [IRQ]      | description
--------|------------|------------|----------------------------------------
 SDHCI  | 0xb0007000 | via GPIO 7 | SD/MMC controller

[MMIO]: ./Memory-map
[IRQ]: ./Interrupts


## References

- [SDHCI registers (mainline linux)](https://elixir.bootlin.com/linux/latest/source/drivers/mmc/host/sdhci.h#L22)
- [Dell driver](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/mmc/host/aess_sdhcdrv.c)
