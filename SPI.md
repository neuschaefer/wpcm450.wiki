SPI and SPI-flash access are implemented in the Flash Interface Unit (FIU).

Although NPCM750's SPI controller is also called FIU, it uses an incompatible register layout.


## References

- Drivers: [ATEN](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/drivers/spi/spi_wpcm450.c),
  [AMI](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/drivers/mtd/spichips/hermon_spi.c),
  [Dell](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/mtd/mtd_driver/aess_mtddrv_spinor.c)