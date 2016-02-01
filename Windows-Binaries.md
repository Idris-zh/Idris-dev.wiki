Here are Windows binary builds of Idris, both 32-bit and 64-bit versions. They include everything needed to run Idris and build Idris programs, including a toolchain for the C backend. To install, just unzip the file in a suitable directory.

** Due to [a bug](https://github.com/idris-lang/Idris-dev/issues/2934), for now unzip it in a directory without spaces. ** 

### Windows 64-bit

 * [idris-0.10-win64.zip (122MB download)](https://neon.se/idris/idris-0.10-win64.zip) 
     *  SHA1: ed2fb3bd7388f8ba3e64c9ada9e9a97f3bf8f54c

### Windows 32-bit

 * [idris-0.10-win32.zip (133MB download)](https://neon.se/idris/idris-0.10-win32.zip) 
     *  SHA1: ca47419d7d232366ac78e56e3b70b6a3acaa8df0

Older binaries are archived [here](https://neon.se/idris.html). 

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.