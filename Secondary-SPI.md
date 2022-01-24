The secondary SPI controller is simpler than the primary one ([FIU](./SPI)).

 device |  [MMIO]    | [IRQ] | description
--------|------------|-------|------------------------
  SSPI  | 0xb8000300 | 31    | secondary SPI controller

[MMIO]: ./Memory-map
[IRQ]: ./Interrupts


## Registers

 offset | type  | name    | description
--------|-------|---------|--------------------------------------------
  0x00  |  u8   | data    | takes data to transmit, hold received data
  0x02  |  u16  | control | various configuration bits
  0x04  |  u8   | status  | status bits


### control

 bit  | mask  | name  | description
------|-------|-------|------------------------------------------------
 ...  |       |       |

### status

 bit  | mask  | name  | description
------|-------|-------|------------------------------------------------
 ...  |       |       |


## References

- [Dell driver](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/sspi/sspi_driver/aess_sspidrv.c)
- [mainline NPCM PSPI driver](https://elixir.bootlin.com/linux/latest/source/drivers/spi/spi-npcm-pspi.c)