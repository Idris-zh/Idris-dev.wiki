There is now an experimental pre-built Idris for Windows. It can be downloaded from the links below.

### Windows 64-bit

 * [idris-win64-0.9.16.zip (120MB download)](http://borges.xim.se/idris/idris-win64-0.9.16.zip) 
     *  SHA1: 9c26e862552237332a46e118e925076c88ff295e
     *  These binaries were built from [git HEAD + windows specific patches](https://github.com/melted/Idris-dev/commit/5f03f6fb01a7b56f5a79ee6bc6c74037cc718678) on 2015-02-22.


### Windows 32-bit

 * [idris-win32-0.9.14.2-i686-mingw.7z (89MB download)](https://drive.google.com/file/d/0BzV3fJOpuHilcjlKQldWUkVqTlE/); with i686-w64-mingw32-4.9.1
 * [idris-win32-0.9.14.2-i686.7z (21MB download)](https://drive.google.com/file/d/0BzV3fJOpuHilYjM3RmNIbHdfeWc/); Idris binary only, but still requires GCC (and gmp, pthread).

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.