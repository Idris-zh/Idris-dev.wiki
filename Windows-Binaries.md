There is now a pre-built Idris for Windows. It can be downloaded from the links below. These are built with libffi support.

### Windows 64-bit

 * [idris-win64-0.9.18.zip (120MB download)](http://borges.xim.se/idris/idris-win64-0.9.18.zip) 
     *  SHA1: 553069973704d72d4779a3a4a9c63b458da97086

### Windows 32-bit

 * [idris-win32-0.9.18.zip (125MB download)](http://borges.xim.se/idris/idris-win32-0.9.18.zip) 
     *  SHA1: f9201bae731fe6f669353682d823df23e32d9203

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.