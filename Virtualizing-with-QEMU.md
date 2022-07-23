# Prerequisites
You'll need to install QEMU on your system.

## macOS Installation
The recommended way to install QEMU on macOS is with the [Homebrew](https://brew.sh/) package manager:
```bash
$ brew install qemu
```

## Linux Installation
You should be able to install QEMU from your distribution's package manager:

**Arch Linux:**
```bash
$ pacman -S qemu-full
```

**Debian and Ubuntu:**
```bash
$ sudo apt install qemu
```

## Windows Installation
As noted on QEMU's website, Stefan Weil provides precompiled 32-bit and 64-bit binaries for QEMU on Windows, available [here](https://qemu.weilnetz.de/w64/).


# Usage
QEMU supports virtualization of a range of Raspberry Pi models:
```
raspi0               Raspberry Pi Zero (revision 1.2)
raspi1ap             Raspberry Pi A+ (revision 1.1)
raspi2b              Raspberry Pi 2B (revision 1.1)
raspi3ap             Raspberry Pi 3A+ (revision 1.0)
raspi3b              Raspberry Pi 3B (revision 1.2)
```

Of these, the `raspi3b` has been selected as the 'default' development model.

You can select the model that will be used with the `-M <machine>` parameter.
To start the default machine, you can use:
```bash
$ qemu-system-aarch64 -M raspi3b
```