# Dependencies

- **[FMOD Ex](http://www.fmod.org/download-previous-products/#FMODExAPIDownloads) >= 4.44.xx** - Free for non-comercial
    - Considering an opensource replacement - [Issue #16](../issues/16)
- **[TagLib](http://taglib.github.io/) >= 1.8** - LGLP or MPL
- **[FLTK](http://www.fltk.org/software.php) >= 1.3.2** - LGLP
- **[SQLite](http://www.sqlite.org/download.html) >= 3.8.x** - Public Domain
- **[libpng](http://www.libpng.org/pub/png/libpng.html)** - libpng License
- **[zlib](http://zlib.net/)** - zlib License
- **[Libcurl](http://curl.haxx.se/download.html)** - MIT/X derivate License

## Additional Linux Dependencies

- **[libXpm](http://cgit.freedesktop.org/xorg/lib/libXpm/)** - MIT/X derivate License
- **[libXtst](http://cgit.freedesktop.org/xorg/lib/libXtst/)** - MIT/X derivate License
- **[libXft](http://cgit.freedesktop.org/xorg/lib/libXft/)** - MIT/X derivate License
- **[libXinerama](http://cgit.freedesktop.org/xorg/lib/libXinerama/)** - MIT/X derivate License

## Installing from Official Repository
It's assumed you already have gcc/g++ and autotools properly installed.

- **Arch Linux**

        pacman -S fmodex taglib fltk sqlite libpng zlib curl libxpm libxtst libxft libxinerama

- **Fedora**

        yum install taglib-devel fltk-devel libsqlite3x-devel libpng-devel zlib libcurl-devel libXpm-devel libXtst-devel libXft-devel libXinerama-devel gettext-devel

- **Ubuntu**

        apt-get install libtag1-dev libfltk1.3-dev libsqlite3-dev libpng12-dev zlib1g-dev libcurl4-openssl-dev libxpm-dev libxtst-dev libxft-dev libxinerama-dev

Note: FMOD has to be installed manually.

## Building under MinGW/MSYS

- **zlib**
    * Download the source and extract
    * On a MSYS prompt, run cp win32/Makefile.gcc makefile
    * Then run:
        * export INCLUDE_PATH=/usr/local/include
        * export LIBRARY_PATH=/usr/local/lib
        * export BINARY_PATH=/usr/local/bin
        * make && make install
    * Move the bin, include and lib folders from <msys-root>/usr/local to mingw/

- **libpng**
    * Download the source and extract
    * On a MSYS prompt, run cp scripts/makefile.msys makefile
    * Then run make && make install
    * Move the bin, include and lib folders from <msys-root>/usr/local to mingw/
    * Alternatively you can build using cmake to build

- **Libcurl**
    * Download the source and extract
    * Follow instructions at docs/INSTALL
    * Take a look the 'Disabling Specific Protocols' section
    * Use the windows prompt and mingw32-make
    * After building, move lib/libcurl.a to mingw/lib and include/curl to mingw/include

- **SQLite**
    * Download the source-autoconf, not the amalgamation
    * Run ./configure on MSYS
    * You might need to disable your antivirus temporaly(Avast! here)
    * Run make && make install
    * Move the bin, include and lib folders from <msys-root>/usr/local to mingw/
    * If libtool complains, check if this is your problem: [Link](http://stackoverflow.com/a/20034970/3109776)

- **FLTK**
    * Download the source and extract
    * You might define if JPEG, PNG and ZLIB will be builtin, system shared or let configure decide
    * Check ./configure --help
    * Run ./configure <options> && make && make install
    * Alternatively you can build using cmake to build, check README.CMake.txt
    * Move the bin, include and lib folders from <msys-root>/usr/local to mingw/

- **TagLib**
    * Download the source and extract
    * Here you should use Cmake, if it's not installed, do so
    * Using the windows prompt: cmake -G "MinGW Makefiles" -DWITH_MP4=ON -DWITH_ASF=ON
    * Run mingw32-make && mingw32-make install
    * Move the bin, include and lib folders from "Program Files"/taglib to mingw/
    * You might be able to use the "MSYS Makefiles" generator as well while using MSYS

- **FMOD Ex**
    * As FMOD is not opensource, download the programmers' API for windows
    * You can run the installer or just extract its content with 7zip
    * On the api folder:
        * Rename the "inc" folder to "include"
        * Create a "bin" folder and move the dlls to it
        * Move the bin, include and lib folders from <msys-root>/usr/local to mingw/