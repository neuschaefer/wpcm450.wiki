Dell boards have a CPLD attached to [XBUS0](./XBUS).

Only bits 0-3 are used.

 offset | bits | R/W | description
--------|------|-----|-----------------------------------------
 0x23   |  0   | RW  | Front panel system fault LED state (orange)
 0x23   |  1   | RW  | Front panel system fault LED state (blue)
 0x27   |  1   |     | Disable power actions (TODO: check)
