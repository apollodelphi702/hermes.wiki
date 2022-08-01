# unrecognized command-line option '-arch'

(M1 macOS only) If you're setting up CMake and you get the following error:

```
Problems were encountered while collecting compiler information:
	aarch64-elf-gcc: error: unrecognized command-line option '-arch'; did you mean '-march='?
```

You need to add the following to 'CMake options' in your editor settings:
```
-DCMAKE_SYSTEM_NAME="Generic"
```

In CLion, this field can be found under Preferences -> **Build, Execution, Deployment** -> CMake.

![image](https://user-images.githubusercontent.com/109349730/180625238-8691c063-f6af-462e-9cc6-343901be2000.png)

# Missing `crt0.o` or `-lc` not found
This occurs when you set your CMake toolchain (in your IDE settings) to use the cross compiler.  
**⚠️ Do not do this.**

> This error is caused by CMake attempting to test your compiler configuration by building and linking an executable, however this toolchain is intended for Linux systems (ELF), which requires static linking of `libc`. Not all systems support this (macOS dynamically links the C library at runtime with `dylb`). We don't need this to be static linked because we're working in a freestanding environment with no standard C library (unless we build our own).

Hence, the workaround is to set CMake up to use your ordinary system toolchain (**though on macOS, again, you might want to set this up with gcc instead of XCode's clang system** or it'll try and build an executable and link it with the macOS system library which probably also won't work). This works just fine because the project CMake files reconfigure and check the toolchain and linker by themselves anyhow.