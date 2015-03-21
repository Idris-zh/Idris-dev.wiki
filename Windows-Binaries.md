There is now an experimental pre-built Idris for Windows. It can be downloaded from the links below.

### Windows 64-bit

 * [idris-win64-0.9.17.zip (120MB download)](http://borges.xim.se/idris/idris-win64-0.9.17.zip) 
     *  SHA1: 95f4feef410051159fded246d55619481823d659


### Windows 32-bit

 * [idris-w32-0.9.17.zip (125MB download)](http://borges.xim.se/idris/idris-w32-0.9.17.zip) 
     *  SHA1: 04e812d39e2a1562abca6897783d60306d018b82

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.