# **Building From Source (Windows)**

## Prerequisites:
* Minimal supported OS version : Windows 7 32-bit
* MS Visual Studio 2017 or newer
* [Git for Windows](https://git-scm.com/download/win), download and install. Open Git Bash console in your workspace folder, to clone type:
  > `git clone https://github.com/gonetz/GLideN64.git`
* GLideN64 uses [vcpkg](https://vcpkg.io/en/) package manager for external libraries, such as libpng and zlib.
[install and setup instruction](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started?pivots=shell-powershell)
* Advanced users who prefer to use CMD, [this way](#optional-batch-script)
* Set user environment variables. Run: `rundll32 sysdm.cpl,EditEnvironmentVariables` then New. Or right click on:
  > _This Computer > Properties > Additional system settings > Environment variables > New_

  1. `PJ64PluginsDirQT` - Set its value as path for the Qt version of the 32-bit zilmar spec plugin (Project64, 1964, etc)
  2. `PJ64PluginsDirQT_x64` - Set its value as path for the Qt version of the 64-bit zilmar spec plugin
  3. `PJ64PluginsDirWTL` - Set its value as path for the WTL version of the 32-bit zilmar spec plugin (Project64, 1964, etc)
  4. `PJ64PluginsDirWTL_x64` - Set its value as path for the WTL version of the 64-bit zilmar spec plugin
  5. `Mupen64PluginsDir` - Set its value as path for the CLI version of the 32-bit plugin of mupen64plus
  6. `Mupen64PluginsDir_x64` - Set its value as path for the CLI version of the 64-bit plugin of mupen64plus

**Note:** For the Qt (GUI) versions of mupen64plus, use MSYS2 or something and see "[Build From Source (Linux)](https://github.com/gonetz/GLideN64/wiki/Build-From-Source-(Linux))"

## To build the CLI version of mupen64plus:
* All necessary libs are already in the project
* Open solution file from Visual Studio: `projects\msvc\GLideN64.sln`
* To build the debug version select configuration _"Debug_mupenplus"_
* To build the release version select configuration _"Release_mupenplus"_
* Select platform. _Win32_ or _x86_ for 32-bit emulators, _x64_ for 64-bit ones
* Press F7 or choose _Build > Build_ solution from the menu bar
* After a successful build, the resulting files will be copied to the folders set in the environment variables

## To build the WTL version of zilmar spec:
* Open solution file from Visual Studio: `projects\msvc\GLideN64.sln`
* To build the debug version select configuration _"Debug_wtl"_
* To build the release version select configuration _"Release_wtl"_
* Select platform. _Win32_ or _x86_ for 32-bit emulators, _x64_ for 64-bit ones
* Press F7 or choose _Build > Build_ solution from the menu bar
* After a successful build, the resulting files will be copied to the folders set in the environment variables

## Prerequisites to build the Qt version of zilmar spec:

### How to build GLideNUI

GLideNUI uses static build of QT libraries. You may build them from sources (right way) or download archive with precompiled ready to use libs (lazy way)

### Lazy way:

* Download archive with static QT build
   * x86 <br/>
    Visual Studio 2026 [qt-5_15-x86-msvc2026-static.7z](https://github.com/gonetz/GLideN64/releases/download/qt_build/qt-5_15-x86-msvc2026-static.7z)
   * x64 <br/>
    Visual Studio 2026 [qt-5_15-x64-msvc2026-static.7z](https://github.com/gonetz/GLideN64/releases/download/qt_build/qt-5_15-x64-msvc2026-static.7z)
* Unpack it somewhere, for example to `C:\QT`. You should get `C:\QT\qt-5_15-x86-msvc2026-static`
* Go to [Setup Visual Studio to work with QT](#setup-visual-studio-to-work-with-qt)

### Right way:

**Prerequisites:**
* Python is necessary for building QT from sources. Download and install [Python for Windows](https://www.python.org/downloads/windows) somewhere. This instruction implies that it is installed in `C:\Tools\Python`
* Perl also can be handy. Download and install [Perl for Windows](https://www.perl.org/get.html) somewhere. This instruction implies that it is installed in `C:\Tools\Perl`
* jom. jom is a clone of nmake to support the execution of multiple independent commands in parallel. It works much faster than nmake on PC with multicore CPU. Download [binary package](https://wiki.qt.io/Jom#Download_the_binary_package) and unpack somewhere. This instruction implies that it is unpacked to `C:\Tools\jom`
* system zlib. QT should be linked with system zlib library, not with the one provided by QT. Otherwise QT zlib symbols will conflict with plugin's one and zstd won't work. You may use static zlib library package provided by vcpkg. Go to folder where vcpkg is installed and copy vcpkg\packages\zlib_x86-windows-static folder to C:\QT\

**Build steps:**
* Open Visual Studio command prompt. In command line window type
```
SET PATH=C:\Tools\Python;C:\Tools\Perl\bin;C:\Tools\jom;%PATH%
set INCLUDE=C:\Qt\zlib_x64-windows-static\include;%INCLUDE%
set LIB=C:\Qt\zlib_x64-windows-static\lib;%LIB%
git clone git://code.qt.io/qt/qt5.git -b 5.15
cd qt5
git submodule update --init --recursive
mkdir qt5-build
cd qt5-build
..\configure -no-freetype -qt-libpng -system-zlib -qt-pcre -qt-libjpeg -c++std c++11 -mp -debug-and-release -opensource -confirm-license -static -static-runtime -make libs -nomake tools -nomake examples -nomake tests -prefix C:\Qt\qt-5_15-x64-msvc2026-static -platform x86_64-msvc2026 -opengl desktop -no-openssl -style-windowsvista -optimize-size -DZLIB_USE_STATIC_LIBS=ON
jom
jom install
```
Build will take time. Wait...

### Setup Visual Studio to work with QT

* You need [QT add-in for Visual Studio](https://wiki.qt.io/Visual_Studio_Add-in)
For Visual Studio 2017 or newer, open _Tools > Extensions and Updates > Online_. Search for QT. Install QT Visual Studio tools
* Restart Visual Studio
* Open solution file from Visual Studio: `projects\msvc\GLideN64.sln`
* Open QT5 - QTOptions dialog and add path to your QT build
* Right click on GLideN64 solution and select Change Solution QT version. Select your build
* Select _"Debug"_ or _"Release"_ configuration
* Build GLideNUI project

## To build the Qt version of zilmar spec:
* Open solution file from Visual Studio: `projects\msvc\GLideN64.sln`
* To build the debug version select configuration _"Debug_qt"_
* To build the release version select configuration _"Release_qt"_
* Select platform. _Win32_ or _x86_ for 32-bit emulators, _x64_ for 64-bit ones
* Press F7 or choose _Build > Build_ solution from the menu bar
* After a successful build, the resulting files will be copied to the folders set in the environment variables

## Optional batch script:

### Prerequisites (CMD):
* Basic knowledge of DOS or CMD
* Run the command `projects\msvc\GLideN64_Builder.cmd` and follow the instructions
* Set some third party tools in PATH which are a prerequisite: [`7z`](https://www.7-zip.org), [`git`](https://git-scm.com/download/win) and `curl`
* [`curl`](https://curl.se/windows) is optional, used to download and autoconfigure [the precompiled Qt](#lazy-way) for _v141_ / _v142_ PlatformToolsets (VS2017-2019)
* Pay attention to what you don't want to build