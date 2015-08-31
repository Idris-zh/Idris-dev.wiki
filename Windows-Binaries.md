There is now a pre-built Idris for Windows. It can be downloaded from the links below. These are built with libffi support.

### Windows 64-bit

 * [idris-win64-0.9.19.zip (120MB download)](https://neon.se/idris/idris-win64-0.9.19.zip) 
     *  SHA1: 8918d8c3859b0a0e9a68c125bbf3cca1e04cd029

### Windows 32-bit

 * [idris-win32-0.9.19.zip (125MB download)](https://neon.se/idris/idris-win32-0.9.19.zip) 
     *  SHA1: aeb840745ed83aa3d15a1fe5177bbe94b161e639 

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.