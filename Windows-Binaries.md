There is now an experimental pre-built Idris for Windows. It can be downloaded from the links below.

### Windows 64-bit

 * [idris-win64-0.9.13.1.zip (100MB download)](http://borges.xim.se/idris/idris-win64-0.9.13.1.zip)
 * [idris-win64-0.9.14.2.zip (116MB download)](http://borges.xim.se/idris/idris-win64-0.9.14.2.zip)

### Windows 32-bit

 * [idris-win32-0.9.14.2-i686-mingw.7z (89MB download)](https://drive.google.com/file/d/0BzV3fJOpuHilcjlKQldWUkVqTlE/); with i686-w64-mingw32-4.9.1
 * [idris-win32-0.9.14.2-i686.7z (21MB download)](https://drive.google.com/file/d/0BzV3fJOpuHilYjM3RmNIbHdfeWc/); Idris binary only, but still requires GCC (and gmp, pthread).

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.