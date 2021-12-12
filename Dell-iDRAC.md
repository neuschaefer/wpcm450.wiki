In servers of series 200 or higher (e.g. T210, T310, etc.), _iDRAC6_ firmware
can be unlocked by plugging the _iDRAC6 Express_ and _iDRAC6 Enterprise_ cards
into the corresponding slots on the mainboard.

 card               | hardware features
--------------------|--------------------------------------------------
 iDRAC6 Express     | 1GiB eMMC flash
 iDRAC6 Enterprise  | SD Card slot, dedicated ethernet port


## GPIOs

The cards (and especially their MMC component) are detected and multiplexed by
a few different GPIOs:

 GPIO | port | offset | I/O    | active | description
------|------|--------|--------|--------|-----------------------------------------
  38  |      |        | out    | high   | select slot 0
  38  |      |        | out    | low    | select slot 1
 124  |      |        | out    | low    | mux output enable



## References

- [GPIO-related macros in Dell driver](https://github.com/neuschaefer/linux/blob/vendor/dell-idrac6-1.70/drivers/mmc/host/aess_sdhcdrv.c#L198-L233)
