There are two device-mode USB controllers (CHIPIDEA CI13410-A), which enable things like keyboard emulation and virtual media.

device                            | [MMIO]     | [IRQ]
----------------------------------|------------|------------------------
USB 2.0 ("High Speed") controller | 0xb0005000 | 20
USB 1.1 ("Full Speed") controller | 0xb0006000 | 21

[MMIO]: ./Memory-map
[IRQ]: ./Interrupts


## System integration

The Dell driver touches the following registers outside of the USB controllers,
during Full Speed initialization:

Early during initialization:

- select PLL1 through CLKSEL (bits 7:6 = 0x1)
- set bit 23 of [MFSEL1]
- clear bits 14:13 of [INTCR]


Late during initialization:

- set bit 23 of [MFSEL1]
- set bits 14:13 of [INTCR]


For the High Speed USB controller:

- SBUSCFG is set to 2

[MFSEL1]: ./GPIOs-and-pinmux#Pinmux
[INTCR]: ./Global-control-registers#intcr

## References

- [Dell driver](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/usb/gadget/ci13410.c) ([FullSpeed part](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/usb/gadget/ci13410_fs.c), [header](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/usb/gadget/ci13410.h))
- [mainline ChipIdea driver](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/usb/chipidea/Kconfig)
