Welcome to the keepassxc wiki!

# Building KeePassXC (working as of November 4, 2022)

## References
* https://github.com/keepassxreboot/keepassxc/blob/develop/INSTALL.md
* https://github.com/keepassxreboot/keepassxc/wiki/Set-up-Build-Environment-on-Windows
* https://github.com/keepassxreboot/keepassxc/issues/7514

## Tools installation
1. Install Visual Studio 17 2022 Desktop development with C++ and Windows 11 SDK (10.0.22000.0)
2. Run qt-unified-windows-x64-4.4.2-online.exe, select Qt 5.15.2, and install to c:\Qt
3. Run rubyinstaller-3.1.2-1-x64.exe and skip installing MSYS at the final dialog box after files install
https://rubyinstaller.org/downloads/
4. Install git for Windows Git-2.38.1-64-bit.exe

## Build setup
5. Launch: x64 Native Tools Command Prompt for VS 2022
6. mkdir c:\temp
7. cd c:\temp
8. git clone https://github.com/Microsoft/vcpkg.git
9. git clone https://github.com/keepassxreboot/keepassxc.git
10. cd c:\temp\vcpkg
11. bootstrap-vcpkg.bat
12. vcpkg.exe install --recurse botan zlib minizip libqrencode readline libusb --triplet x64-windows
13. cd c:\temp\keepassxc
14. gem install asciidoctor
15. set path=C:\Qt\5.15.2\msvc2019_64\bin;%path%
16. cmake -G "Visual Studio 17 2022" -A x64 -DCMAKE_SYSTEM_VERSION=10.0.22000.0 -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=C:\temp\vcpkg\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows -DWITH_XC_ALL=ON

If everything succeeds then c:\temp\KeePassXC.sln is produced.

## Visual Studios project setup

17. Open KeePassXC.sln, select the Debug solution configuration, and build the solution.
18. Set the Debugging Environment to "PATH=%PATH%;C:\Qt\5.15.2\msvc2019_64\bin" from KeePassXC project properties -> Configuration Properties -> Debugging -> Environment.

## Install Qt extension for debugging

19. From Visual Studio 2022 -> select Extensions option dropdown -> select Manage Extensions option -> Search: Find and install Qt Visual Studio Tools (2.9.1.6)
20. Follow the dialog boxes
21. Reopen Visual Studios -> select Tools option dropdown -> select Options -> select Qt from left pane -> select Versions -> click on the file box (don't enter any version info manually) -> open qmake.exe from your installed directory (mine was located at C:\Qt\5.15.2\msvc2019_64\bin\qmake.exe)

QString shows up strings in the debugger.
