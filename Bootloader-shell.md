The ATEN firmware for WPCM450 on Supermicro boards comes with a custom bootloader that has some interactive commands.

```
bootloader > h

W90P710 Command Shell v1.0 Rebuilt on Mar 23 2012 at 17:48:54

H        Display the available commands
B        Set Baud Rate
D        Display memory. D -? for help
E        Edit memory. E -? for help
G        Goto address
I        information
MX       Xmodem download
MT       TFTP download
FT       Program the flash by TFTP. FT -? for help
FX       Program the flash by Xmodem. FX -? for help
CP       Memory copy
LS       List the images in the flash
SET      Setting boot loader configuration. SET -? for help
CHK      Check the flash
RUN      Execute image
DEL      DEL the image or flash block
MSET     Fill memory
TERM     Change the terminal output port
BOOT     Reboot the system
CACHE    Cache setting
UNZIP    Unzip image
ATTRIB   Change the image attribution
MEMREAD  Upload Read from memory
MEMWRITE Download write to memory sequence of values

bootloader >
```


## E - edit memory

This command lets you interactively change memory. To change the presented value, it must first be removed with backspace (which in this case must be entered as ^H)

```
bootloader > e 0x00010000
[10000]  E3A0020B --> E3A0020B
[10004]  4001DD78 --> E3A01041
[10008]  e5c010_
```

Once you're done inputting values, press the ESC key.