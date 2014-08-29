There is now an experimental pre-built Idris for Windows (64-bit), built from 0.9.13.1. It can be downloaded from the link below.

 * [idris-win64-0.9.13.1.zip (100MB download)](http://borges.xim.se/idris/idris-win64-0.9.13.1.zip)
 * [idris-win64-0.9.14.2.zip (116MB download)](http://borges.xim.se/idris/idris-win64-0.9.14.2.zip)

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.