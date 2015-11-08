Here are Windows binary builds of Idris, both 32-bit and 64-bit versions. They include everything needed to run Idris and build Idris programs, including a toolchain for the C backend. To install, just unzip the file in a suitable directory.

### Windows 64-bit

 * [idris-0.9.20-win64.zip (122MB download)](https://neon.se/idris/idris-0.9.20-win64.zip) 
     *  SHA1: 5df053f5b8b96bd986706f9849babb4018e56a08

### Windows 32-bit

 * [idris-0.9.20-win32.zip (133MB download)](https://neon.se/idris/idris-0.9.20-win32.zip) 
     *  SHA1: 32efe37e12cbb6ac6a699bb602ad6c48fde0fa01

Older binaries are archived [here](https://neon.se/idris.html). 

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.