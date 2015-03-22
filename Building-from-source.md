# Building from source

Currently the only option to build is via autotools generated configure and makefile.

I do recommend an updated linux(or mingw) install and gcc should be at least 4.8.
**First you need to install all the [Dependencies](Dependencies).**

### Building on Linux

1. <code>./autogen.sh</code>
1. <code>./configure</code>
1. <code>make</code>

##### Troubleshooting
- `libfmodex64.so: cannot open shared object file: No such file or directory`<br/>
Create the file /etc/ld.so.conf.d/local.conf and fill with /usr/local/lib64 or the path where FMOD libs are installed, then run `sudo ldconfig`.

### Building on Windows

In order to build under Windows, you'll need the MinGW with GCC and G++ compilers and the MSYS. It's recommended to install them using the [Automated Installer](https://sourceforge.net/projects/mingw/files/Installer/).

Make sure to install MinGW in a directory where its name doesn't include any spaces(e.g. C:\\MinGW) and the bin directory(e.g. C:\\MinGW\\bin) is listed on the environment variable PATH.

Once you have all the dependencies are [properly installed](https://sourceforge.net/p/kissplayer/wiki/Dependencies#building-the-libraries-under-mingwmsys), open a MSYS Terminal and in the kissplayer source folder:

1. `./autogen.sh`
1. `./configure`
1. `mingw32-make`

##### Troubleshooting
- `undefined reference to '_imp__curl_*'`<br/>
You can either change -lcurl to -lcurldll or add #define CURL_STATICLIB before including curl.h and add -lws2_32 to linker options.