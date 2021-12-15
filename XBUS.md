 device |  [MMIO]    | description
--------|------------|------------------------
 [GCR]  | 0xb000004c | XBUS control register
  XBUS0 | 0x44000000 | XBUS with chip-select 0
  XBUS1 | 0x44800000 | XBUS with chip-select 1
  XBUS2 | 0x45000000 | XBUS with chip-select 2

[MMIO]: ./Memory-map
[GCR]: ./Global-control-registers

On Dell boards, the [system CPLD](./Dell-CPLD) is connected to XBUS0.
