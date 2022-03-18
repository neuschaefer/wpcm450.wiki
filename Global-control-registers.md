There are a few registers of miscellaneous purpose at `0xb0000000`, called the _system global control registers_.

 address      | name     | description
--------------|----------|-----------------------------------------
 `0xb0000000` | PDID     | product ID register
 `0xb0000004` | PWRON    | power-on settings register
 `0xb000000c` | MFSEL1   | [Multi-function selection register 1](./GPIOs-and-pinmux#Pinmux)
 `0xb0000010` | MFSEL2   | Multi-function selection register 2
 `0xb0000014` | MISCPE   |
 `0xb000001c` | GPIOP1PE | [GPIO port 1 power source configuration register](./GPIOs-and-pinmux#GPIO)
 `0xb0000020` | GPIOP2PE | GPIO port 2 power source configuration register
 `0xb0000024` | GPIOP3PE | GPIO port 3 power source configuration register
 `0xb000002c` | GPIOP5PE | GPIO port 5 power source configuration register
 `0xb0000030` | GPIOP6PE | GPIO port 6 power source configuration register
 `0xb0000034` | GPIOP7PE | GPIO port 7 power source configuration register
 `0xb0000038` | SPSWC    | serial port switch control register
 `0xb000003c` | INTCR    |
 `0xb0000040` | ?        | Related to [GFXI](./Graphics)
 `0xb000004c` | XBCR     |
 `0xb0000050` | HIFCR    |
 `0xb0000060` | INTCR2   |
 `0xb0000108` | ETSR     |


## PDID

Reading the _PDID_ register yields the chip ID, which encodes identifies the
chip down to the revision. The following versions are known:

  PDID        | version
--------------|---------------------------------------------------------
 `0x00926450` | Z1
 `0x03926450` | Z2
 `0x04926450` | Z21
 `0x08926450` | A1
 `0x09926450` | A2
 `0x0a926450` | A3


## SPSWC

 bit  | description
------|-----------------------------------------------------------------
 0:1  | Serial port mode (SPMOD)
 2:31 | unknown


 SPMOD   | description
---------|--------------------------------------------------------------
  0      | snoop
  1      | takeover
  2      | direct to host serial port 2
  3      | reserved


## INTCR

  bit  | description
-------|----------------------------------------------------------------
  6    | `VGAIOEN`
 13:14 | UINC, [USB](./USB) 1.1 insertion control. (0x = high imp., 10 = drive 0, 11 = drive 1)


## References

- List of registers: [AMI](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwreg.h#L26), [Dell](https://github.com/neuschaefer/u-boot/blob/vendor/dell-idrac6-1.70/board/wpcm450/wpcm450_gctrl_regs.h#L22)
- [MFSEL bit definitions](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-ami/include/asm-arm/soc-wpcm450/hwdef.h#L69)
- [MFSEL1 usage in ATEN USB driver](https://github.com/neuschaefer/linux/blob/vendor/wpcm450-aten/drivers/usb/gadget/wpcm450/wpcm450_vusbhs_dev.c#L256)
- [SPSWC values in AMI U-Boot](https://github.com/neuschaefer/u-boot/blob/vendor/wpcm450-ami/cpu/arm926ejs/WPCM450/hermon_serial.h#L13)
