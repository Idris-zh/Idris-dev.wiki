Here are Windows binary builds of Idris, both 32-bit and 64-bit versions. They include everything needed to run Idris and build Idris programs, including a toolchain for the C backend. To install, just unzip the file in a suitable directory.

### Windows 64-bit

 * [idris-win64-0.9.19.zip (121MB download)](https://neon.se/idris/idris-win64-0.9.19.zip) 
     *  SHA1: 7357bbb08eed83376b93e3c5cfea5b9b0288d778

### Windows 32-bit

 * [idris-win32-0.9.19.zip (127MB download)](https://neon.se/idris/idris-win32-0.9.19.zip) 
     *  SHA1: 7b3a0843420991be973f9badd2cc8dfbf1a68bfd

### Troubleshooting

**I get a dialog that libwinpthread.dll is missing when trying to run my program**

Idris links the run-time system dynamically with the threading library. The pthread DLL is in the idris/mingw/bin folder, you can get it from there, or just put that folder in the PATH.