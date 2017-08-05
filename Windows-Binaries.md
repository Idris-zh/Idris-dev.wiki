This is a binary build of Idris for Windows. It includes everything needed to run Idris and build Idris programs, including a toolchain for the C backend. The 7z files require [7-zip](http://www.7-zip.org) to unpack. The binaries are built with libffi for compile-time FFI functionality.

### Windows 64-bit

 * [idris-1.1.1-win64.exe (49MB self-extracting archive)](https://neon.se/idris/idris-1.1.1-win64.exe) [(as 7z)](https://neon.se/idris/idris-1.1.1-win64.7z)

### Windows 32-bit

 * [idris-1.1.1-win32.exe (45MB self-extracting archive)](https://neon.se/idris/idris-1.1.1-win32.exe) [(as 7z)](https://neon.se/idris/idris-1.1.1-win32.7z)

Older binaries are archived [here](https://neon.se/idris.html).

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.