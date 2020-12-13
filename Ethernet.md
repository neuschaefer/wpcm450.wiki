The WPCM450 contains two instances of Winbond's own Ethernet MAC controller
(_EMC_). It has also been used in other Winbond/Nuvoton SoCs.

 Instance | MMIO       | RX IRQ | TX IRQ
----------|------------|--------|--------------------------------------------
  1       | 0xb0002000 |  15    |  16
  2       | 0xb0003000 |  17    |  18


## References

- drivers: [AMI](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/drivers/net/arm/wpcm450_mac.c)
  ([header with register definitions](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/drivers/net/arm/wpcm450_mac.h)),
  [OpenBMC](https://github.com/openbmc/linux/blob/dev-5.8/drivers/net/ethernet/nuvoton/npcm7xx_emc.c)
- [Winbond W90N745 datasheet](https://www.keil.com/dd/docs/datashts/winbond/w90n745_ds.pdf)
