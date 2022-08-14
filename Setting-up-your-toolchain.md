A GCC cross-compiler tool-chain needs to be built or installed for the `aarch64-elf` target.

## macOS
Install `cmake` and `ninja` (build system like `make`).

```bash
$ brew install cmake ninja
```

Install `aarch64-elf-gcc` (the `aarch64-elf` cross-compiler version of the GNU Compiler Collection) with the [Homebrew](https://brew.sh) package manager:

```bash
$ brew install aarch64-elf-gcc
```

This should also install `aarch64-elf-binutils` as a dependency which should leave you with everything necessary installed.

You can double check all the necessary software is installed by running the following commands:
```bash
$ aarch64-elf-gcc --version
$ aarch64-elf-g++ --version
$ aarch64-elf-as --version
$ aarch64-elf-ld --version
```

Install project dependencies
```bash
# Contains mkfs.fat command. (Used for making SD card image).
$ brew install dosfstools

# Used to work with DOS/FAT images without mounting them.
$ brew install mtools
```