The WPCM450 SoC has a JTAG port, which is exposed on some boards.
[Dell boards](./Dell-platforms.md) usually feature the 20-pin ARM JTAG.

```
Info : JTAG tap: wpcm450.cpu tap/device found: 0x07926f0f (mfg: 0x787 (<unknown>), part: 0x7926, ver: 0x0)
```

Note that the TAP reports a bogus manufacturer ID, rather than something
reasonable such as Winbond.
