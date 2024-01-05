This is an incomplete list of mainboards with a WPCM450 BMC, that people in
this project have.

 mainboard                        | firmware | SoC type/rev.| discussion | owner/tester                 | comments
----------------------------------|----------|--------------|------------|------------------------------|---------------------
 Dell PowerEdge T110              | iDRAC6   | WPCM450-D    | --         | [@neuschaefer]               | debug-friendly board design, terribly complex firmware
 Dell PowerEdge T310              | iDRAC6   | WPCM450-D    | --         | [@neuschaefer]               | [non-standard power supply](https://github.com/neuschaefer/linux/wiki/Dell-PowerEdge-T310); SD Card slots
 Dell PowerEdge R610              | iDRAC6   | WPCM450-D    | [#26]      | [@StidOfficial]              |
 Intel S2600GZ                    | ?        | ?            | --         | [@slavonnet]                 | 
 Supermicro X8DTN+-F              | ?        | ?            | --         | [@slavonnet]                 | broken BMC firmware on [@slavonnet]'s board
 Supermicro X8DTT-HF+             | AMI      | ?            | [#1]       | [@ssbarnea]                  | 
 Supermicro X8DTT-HIBQF+          | AMI      | ?            | [#1]       | [@neuschaefer]               | Can't test host functionality (only BMC things); [board photos](https://github.com/neuschaefer/linux/wiki/Supermicro-X8DTT-family)
 Supermicro X9DRT-F               | ?        | ?            | --         | [@slavonnet]                 | 
 Supermicro X9DRT-F/IBFF          | ?        | ?            | --         | [@slavonnet]                 | 
 Supermicro X9SCL+-F              | ?        | WPCM450-R    | --         | [@neuschaefer]               | broken board (host can't be used), but still useful for BMC things; [board photo](https://github.com/neuschaefer/linux/wiki/Supermicro-X9SCL-%E2%80%93F)
 Supermicro X9SCi-LN4F            | ATEN     | WPCM450-R A3 | --         | [@neuschaefer]               | [board photos](https://github.com/neuschaefer/linux/wiki/Supermicro-X9SCI-LN4F-(BMC-side))


[@ssbarnea]: https://github.com/ssbarnea
[@neuschaefer]: https://github.com/neuschaefer
[@slavonnet]: https://github.com/slavonnet
[@StidOfficial]: https://github.com/StidOfficial

[#1]: https://github.com/neuschaefer/wpcm450/issues/1
[#26]: https://github.com/neuschaefer/wpcm450/issues/26
