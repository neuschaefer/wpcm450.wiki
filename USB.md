There are two device-mode USB controllers (CHIPIDEA CI13410-A), which enable things like keyboard emulation and virtual media.

device              | [MMIO]     | [IRQ]
--------------------|------------|------------------------
USB 2.0 controller  | 0xb0005000 | 20
USB 1.1 controller  | 0xb0006000 | 21

[MMIO]: ./Memory-map
[IRQ]: ./Interrupts


## References

- [Dell driver](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/usb/gadget/ci13410.c) ([FullSpeed part](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/usb/gadget/ci13410_fs.c), [header](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/usb/gadget/ci13410.h))
- [mainline ChipIdea driver](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/usb/chipidea/Kconfig)
