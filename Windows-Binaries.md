Here are Windows binary builds of Idris, both 32-bit and 64-bit versions. They include everything needed to run Idris and build Idris programs, including a toolchain for the C backend. The 7z files requires [7-zip](http://www.7-zip.org) to unpack. The binaries are built with libffi for compile-time FFI functionality.

### Windows 64-bit

 * [idris-0.10.2-win64.exe (45MB self-extracting archive)](https://neon.se/idris/idris-0.10.2-win64.exe) [(as 7z)](https://neon.se/idris/idris-0.10.2-win64.7z) [(as zip)](https://neon.se/idris/idris-0.10.2-win64.zip)

### Windows 32-bit

 * [idris-0.10.2-win32.exe (43MB self-extracting archive)](https://neon.se/idris/idris-0.10.2-win32.exe)  [(as 7z)](https://neon.se/idris/idris-0.10.2-win32.7z)  [(as zip)](https://neon.se/idris/idris-0.10.2-win32.zip)

Older binaries are archived [here](https://neon.se/idris.html). Due to [a bug](https://github.com/idris-lang/Idris-dev/issues/2934), older versions than 0.10.1 need to be in a directory without spaces in the path.

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.