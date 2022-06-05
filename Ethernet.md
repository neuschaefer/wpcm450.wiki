The WPCM450 contains two instances of Winbond's own Ethernet MAC controller
(_EMC_). It has also been used in other Winbond/Nuvoton SoCs.

 Instance | [MMIO]     |[RX IRQ]|[TX IRQ] | [reset] |[clock enable]
----------|------------|--------|---------|---------|------------------------
  1       | 0xb0002000 |  15    |  16     | 6       |  6
  2       | 0xb0003000 |  17    |  18     | 7       |  7

Although the register layout and theory of operation appears to the the same
for _EMC_ instances in different SoCs (W90N745, WPCM450, NPCM750), there are
differences in SoC integration ([reset](./Clocks-and-resets.md) lines,
[interrupt](./Interrupts) lines, [clocks](./Clocks-and-resets.md),
[MMIO](./Memory-map) addresses).


## DMA address space

 start      | end        | description
------------|------------|---------------------
 0x00000000 | 0x20000000 | RAM
 0x80000000 | 0xa0000000 | RAM mirror

MMIO registers or internal SRAMs are not visible from the EMC.


[MMIO]: ./Memory-map
[RX IRQ]: ./Interrupts
[TX IRQ]: ./Interrupts
[reset]: ./Clocks-and-resets
[clock enable]: ./Clocks-and-resets


## References

- drivers: [AMI](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/drivers/net/arm/wpcm450_mac.c)
  ([header with register definitions](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/drivers/net/arm/wpcm450_mac.h)),
  [OpenBMC](https://github.com/openbmc/linux/blob/dev-5.8/drivers/net/ethernet/nuvoton/npcm7xx_emc.c)
- [Winbond W90N745 datasheet](https://www.keil.com/dd/docs/datashts/winbond/w90n745_ds.pdf)
