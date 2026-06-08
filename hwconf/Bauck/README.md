
```bash
make FOCboy
```

Flash bootloader first: https://github.com/vedderb/bldc-bootloader/blob/master/build_all/generic.bin

Using JLinkExe:

```bash
J-Link>r
J-Link>h
J-Link>loadbin bldc-bootloader/build_all/generic.bin, 0x08000000
J-Link>r
J-Link>g
```

Flash VESC firmware using JLinkExe:

```bash
J-Link>r
J-Link>h
J-Link>loadfile bldc_fork/build/FOCboy/FOCboy.elf
J-Link>r
J-Link>g
```
