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