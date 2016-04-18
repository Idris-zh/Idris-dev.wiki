This is a binary build of Idris for Windows. It includes everything needed to run Idris and build Idris programs, including a toolchain for the C backend. The 7z files require [7-zip](http://www.7-zip.org) to unpack. The binaries are built with libffi for compile-time FFI functionality.

### Windows 64-bit

 * [idris-0.11-win64.exe (45MB self-extracting archive)](https://neon.se/idris/idris-0.11-win64.exe) [(as 7z)](https://neon.se/idris/idris-0.11-win64.7z)

### Windows 32-bit

 * [idris-0.11-win32.exe (45MB self-extracting archive)](https://neon.se/idris/idris-0.11-win32.exe) [(as 7z)](https://neon.se/idris/idris-0.11-win32.7z)

Older binaries are archived [here](https://neon.se/idris.html). Due to [a bug](https://github.com/idris-lang/Idris-dev/issues/2934), older versions than 0.10.1 need to be in a directory without spaces in the path.

These are newer than the Idris 0.11 release because of an [issue](https://github.com/idris-lang/Idris-dev/issues/3066) that affected primarily the 32-bit version. 

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.