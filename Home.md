The Nuvoton WPCM450, codenamed _Hermon_ is a BMC which was used in
server mainboards from multiple vendors. It is closely related to the
Nuvoton NPCM7xx BMCs (Poleg) and NPCM8xx (Arbel) BMC family.
There is also some similarity to the earlier Winbond W90 and Nuvoton NUC900
chip families.

- various Supermicro X7/X8/X9 boards, e.g. [Supermicro X9SCI-LN4F](https://github.com/neuschaefer/linux/wiki/Supermicro-X9SCI-LN4F-(BMC-side))
- [Dell PowerEdge R210 II](https://downloads.dell.com/manuals/all-products/esuprt_ser_stor_net/esuprt_poweredge/poweredge-r210-2_setup%20guide_zh-cn.pdf) and others
  ([list](https://dl.dell.com/FOLDER00808231M/1/BMC_1%2092_A00_README.txt))

## Features

The following table summarizes the state of software support for various SoC
features.

- _ATEN_, _AMI_, and _DELL_ indicate that the respective vendor kernel contains a driver
- _blob_ means that one of the vendors shipped a driver in binary form
- _5.x patch_ means that I have a patch for modern Linux, adding driver
  and/or devicetree tree support
- _mainline_ means that the feature is supported on [mainline](https://kernel.org/)
  drivers and devicetrees for WPCM450, and since when


 Feature               | ATEN | AMI | DELL | blob | 5.x patch | mainline | comments
-----------------------|------|-----|------|------|-----------|----------|-------------------
 CPU: [ARM926EJ-S]     |  ✓   | ✓   | ✓    |      |  ✓        | 5.13-rc1 | very common CPU
 [Interrupt controller]|  ✓   | ✓   | ✓    |      |  ✓        | 5.13-rc1 |
 [Timer]               |  ✓   | ✓   | ✓    |      |  ✓        | 5.13-rc1 | same as in NPCM750
 [Watchdog]            |      |     | ✓    |      |  ✓        | 5.13-rc1 | same as in NPCM750
 [UART]                |  ✓   | ✓   | ✓    |      |  ✓        | 5.13-rc1 | same as in NPCM750
 [Clock tree]          |      |     |      |      |  ✓        |          | Configured in bootloader
 [SPI/FIU]             |  ✓   | ✓   | ✓    |      |  ✓        | 6.2-rc1  |
 BIOS flash access     |      |     |      |  ✓   |           |          |
 [GPIO]                |      |     | ✓    |  ✓   |  ✓        | 5.18-rc1 |
 [pinmux]              |      |     | ✓    |  ✓   |  ✓        | 5.18-rc1 |
 [Ethernet]            |      | ✓   |      |  ✓   |  ✓        |          | OpenBMC has driver for NPCM750
 Ethernet NC/SI        |      | ✓   |      |  ✓   |  ✓        |          | generally broken in mainline
 [I2C]                 |      |     | ✓    |  ✓   |           |          | compatible with NPCM750
 [PWM]                 |      |     | ✓    |  ✓   |           |          |
 [Fan tachometer]      |      |     | ✓    |  ✓   |           |          |
 [USB]                 |  ✓   |     | ✓    |  ✓   |           |          |
 [PECI]                |      |     | ✓    |  ✓   |           |          |
 [ADC]                 |      |     | ✓    |  ✓   |           |          |
 [GFXI]                |      |     |      |  ✓   |           |          |
 [VCD]                 |      |     |      |  ✓   |           |          |
 [LPC]                 |      |     | ✓    |  ✓   |           |          | IPMI KCS and BIOS POST codes
 [SD/MMC]              |      |     | ✓    |      |           |          |



[ARM926EJ-S]: https://static.docs.arm.com/ddi0198/e/DDI0198E_arm926ejs_r0p5_trm.pdf
[Interrupt controller]: ./Interrupts
[Timer]: ./Timers
[Watchdog]: ./Timers
[UART]: ./UARTs
[Clock tree]: ./Clocks-and-resets
[SPI/FIU]: ./SPI
[Ethernet]: ./Ethernet
[I2C]: ./I2C
[PWM]: ./PWM-and-Tachometer
[Fan tachometer]: ./PWM-and-Tachometer
[USB]: ./USB
[PECI]: ./PECI
[ADC]: ./ADC
[GPIO]: ./GPIOs-and-pinmux
[pinmux]: ./GPIOs-and-pinmux
[GFXI]: ./Graphics
[VCD]: ./Graphics
[LPC]: ./LPC
[SD/MMC]: ./SD

## License

All content in this wiki is published under the [CC-BY-4.0] license.

[CC-BY-4.0]: https://creativecommons.org/licenses/by/4.0/legalcode


## References

- [Supermicro SCI-LN4F notes](https://github.com/neuschaefer/linux/wiki/Supermicro-X9SCI-LN4F-(BMC-side))
- [ATEN's port of Linux 2.6.17](https://github.com/neuschaefer/linux/tree/vendor/wpcm450-aten)
- [AMI's port of Linux 2.6.24](https://github.com/neuschaefer/linux/tree/vendor/wpcm450-ami)
- [DELL's port of Linux 2.6.23.1](https://github.com/neuschaefer/linux/tree/vendor/dell-idrac6-1.70)
- [My own WIP Linux branch](https://github.com/neuschaefer/linux/tree/wpcm)
- [Winbond W90N745 datasheet](https://www.keil.com/dd/docs/datashts/winbond/w90n745_ds.pdf)
- [Nuvoton's kernel tree for NPCM7xx and NPCM8xx BMCs](https://github.com/Nuvoton-Israel/linux/tree/NPCM-5.10-OpenBMC)
- Mirrors of this wiki: [GitHub](https://github.com/neuschaefer/wpcm450/wiki), [GitLab](https://gitlab.com/neuschaefer/wpcm450/-/wikis/home), [Codeberg](https://codeberg.org/neuschaefer/wpcm450/wiki)
