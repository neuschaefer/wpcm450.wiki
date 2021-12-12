The WPCM450 has six I2C controllers.

 Instance | [MMIO]     |[IRQ] | GEN bit
----------|------------|------|----------------------------------------------
  0       |`0xb8006000`| 26   | 26
  1       |`0xb8006100`| 26   | 27
  2       |`0xb8006200`| 26   | 30
  3       |`0xb8006300`| 23   | --
  4       |`0xb8006400`| 27   | --
  5       |`0xb8006500`| 29   | --

[MMIO]: ./Memory-map
[IRQ]: ./Interrupts

The reference clock is the [APB clock](./Clocks-and-resets).


## Registers

 offset | type  | name   | description
--------|-------|--------|------------------------------------------------------
  0x00  |  u8   | SDA    | serial data register
  0x02  |  u8   | ST     | status register
  0x04  |  u8   | CST    | control/status register
  0x06  |  u8   | CTL1   | control register 1
  0x08  |  u8   | ADDR   | own address 1
  0x0a  |  u8   | CTL2   | control register 2
  0x0c  |  u8   | ADDR2  | own address 2
  0x0e  |  u8   | CTL3   | control register 3



## References

- [Dell driver](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/dell/i2c/i2c_driver/aess_i2cdrv.c)
- [Upstream NPCM7xx driver](https://elixir.bootlin.com/linux/latest/source/drivers/i2c/busses/i2c-npcm7xx.c)
