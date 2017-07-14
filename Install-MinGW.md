MinGW is a ported GNU Compiler Collection for Windows. Download the latest version here:  
[mingw-get-setup.exe](https://sourceforge.net/projects/mingw/files/Installer/)  

MinGW-Get is a guided tool to install the necessary packages. Launch the executable and select and install the following packages:  
* mingw-developer-toolkit
* mingw32-base
* mingw32gcc-g++
* msys-base  

Add `C:\MinGW\bin` and `C:\MinGW\msys\1.0\bin` to the system environment variables.

Test if the compiler is functional in the console with:  
`C:\>gcc --version`  
`C:\>g++ --version`  
`C:\>make --version`