# **Building From Source (Windows)**

## Prerequisites:
* Minimal supported OS version : Windows 7 32-bit
* MS Visual Studio 2013 or newer. MS Visual Studio 2015 or 2017 recommended
* [Git for Windows](https://git-scm.com/download/win), download and install. Open Git Bash console in your workspace folder, to clone type:
  > `git clone https://github.com/gonetz/GLideN64.git`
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
    Visual Studio 2013 [qt-5_7_1-x86-msvc2013-static.7z](https://drive.google.com/open?id=0B0YqMPjGo3B2T2lzNHVDd2ZIWmc)  
    Visual Studio 2015 [qt-5_7_1-x86-msvc2015-static.7z](https://drive.google.com/open?id=0B0YqMPjGo3B2OUV6Q0dxT184d28)  
    Visual Studio 2017 [qt-5_7_1-x86-msvc2017-static.7z](https://github.com/gonetz/GLideN64/releases/download/qt_build/qt-5_7_1-x86-msvc2017-static.7z)
   * x64 <br/>
    Visual Studio 2017 [qt-5_7_1-x64-msvc2017-static.7z](https://github.com/gonetz/GLideN64/releases/download/qt_build/qt-5_7_1-x64-msvc2017-static.7z)
* Unpack it somewhere, for example to `C:\QT`. You should get `C:\QT\qt-5_7_1-x86-msvc2013-static`, `C:\QT\qt-5_7_1-x86-msvc2015-static` or `C:\QT\qt-5_7_1-x86-msvc2017-static` after unpack
* Go to [Setup Visual Studio to work with QT](#setup-visual-studio-to-work-with-qt)

### Right way:

**Prerequisites:**
* Python is necessary for building QT from sources. Download and install [Python for Windows](https://www.python.org/downloads/windows) somewhere. This instruction implies that it is installed in `C:\Tools\Python`
* Perl also can be handy. Download and install [Perl for Windows](https://www.perl.org/get.html) somewhere. This instruction implies that it is installed in `C:\Tools\Perl`
* jom. jom is a clone of nmake to support the execution of multiple independent commands in parallel. It works much faster than nmake on PC with multicore CPU. Download [binary package](https://wiki.qt.io/Jom#Download_the_binary_package) and unpack somewhere. This instruction implies that it is unpacked to `C:\Tools\jom`

**Build steps:**
* Download QT sources from here: [https://download.qt.io/archive/qt](https://download.qt.io/archive/qt)
I recommend to use QT version 5.7.1 atm. This version is not newest one, but GLideN64 has simple GUI and does not use fancy features. Instruction below corresponds to 5.7.1 Different version may require different steps
* Unpack downloaded archive somewhere, for example `C:\QT\qt-everywhere-opensource-src`
* Go to `C:\QT\qt-everywhere-opensource-src\qtbase\mkspecs\common` folder. In that folder find file `msvc-desktop.conf`. Open it in any text editor and replace all occurrences of "-MD" by "-MT", case sensitive
**Important:** If you use Visual Studio **2013**, find in this file line
`MAKEFILE_GENERATOR = MSVC.NET`
and remove it.  
Save your changes.
* Decide, where your want to see compiled QT build. For example, `C:\Qt\qt-5_7_1-x86-msvc2015-static`
* Open Visual Studio command prompt. In command line window type
```
cd C:\QT\qt-everywhere-opensource-src
SET _ROOT=C:\QT\qt-everywhere-opensource-src
SET PATH=%_ROOT%\qtbase\bin;%_ROOT%\gnuwin32\bin;%PATH%   
SET PATH=C:\Tools\Python;C:\Tools\Perl\bin;C:\Tools\jom;%PATH%   
SET _ROOT=
configure  -no-freetype -qt-libpng -qt-zlib -qt-pcre -qt-libjpeg -c++std c++11 -mp -debug-and-release -opensource  -confirm-license -static -make libs -nomake tools -nomake examples -nomake tests -prefix C:\Qt\qt-5_7_1-x86-msvc2015-static -platform win32-msvc2015 -opengl desktop -no-openssl
jom
jom install
```
Build will take time. Wait...

### Setup Visual Studio to work with QT

* You need QT add-in for Visual Studio
For Visual Studio 2013 download the add-in from [download page](https://wiki.qt.io/Visual_Studio_Add-in). Install
For Visual Studio 2015 or newer, open _Tools > Extensions and Updates > Online_. Search for QT. Install QT Visual Studio tools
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
* Run the command `projects\msvc\GLideN64_builder.cmd` and follow the instructions
* Set some third party tools in PATH which are a prerequisite: [`7z`](https://www.7-zip.org), [`git`](https://git-scm.com/download/win) and `curl`
* [`curl`](https://curl.se/windows) is optional, used to download and autoconfigure [the precompiled Qt](#lazy-way) for _v141_ / _v142_ PlatformToolsets (VS2017-2019)
* Pay attention to what you don't want to build