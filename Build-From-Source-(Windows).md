# **Building From Source (Windows)**
### Todo:
-add pre-build step in MSVS project for Revision.h creation/update

-add instructions for GLideNUI

-add Prerequisites (Visual Studio version, OS)

-add corrective steps if Visual Studio can't find freetype files.

### download and build freetype:
1. download freetype from http://sourceforge.net/projects/freetype/files/freetype2/2.5.3/ft253.zip/download
2. extract the Archive
3. open freetype-2.5.3/builds/windows/vc2010/freetype.sln
4. To build the debug version select configuration  "Debug Multithreaded"

   To build the release version select configuration  "Release Multithreaded"
5. Press F7 or choose Build > Build Solution from the menu bar.
6. create a new Folder named "freetype" in the directory where you cloned GLideN64
7. copy the "include" folder from the archive to "freetype"
8. create a new folder in freetype, name it "lib"
9. open freetype-2.5.3/objs/win32/vc2010, copy the content to your "lib" folder

### mupen64plus version:
1. use getRevision.sh to generate the Revision.h header, if you have problems with this script you can create Revision.h manually and add this line: #define PLUGIN_REVISION "0"
2. Open projects/msvc12/GLideN64.sln
3. To build the debug version select configuration "Debug_mupenplus"

   To build the release version select configuration "Release_mupenplus"
4. Press F7 or choose Build > Build Solution from the menu bar.
5. The default output directory is C:\Games\N64\M64Py. The directory can be changed in the project properties.

### zilmar spec version:
1. use getRevision.sh to generate the Revision.h header, if you have problems with this script you can create Revision.h manually and add this line: #define PLUGIN_REVISION "0"
2. You need to build GLideNUI, there are no instructions yet ~~but you can download it from here:
   https://drive.google.com/file/d/0B0YqMPjGo3B2N2lUcFNveWlTeUU/view?usp=sharing
   put GLideNUI.lib in src/GLideNUI/release~~ (the UI changed this is not valid anymore)
3. Open projects/msvc12/GLideN64.sln
4. To build the debug version select configuration "Debug"

   To build the release version select configuration "Release"
5. Press F7 or choose Build > Build solution from the menu bar.
6. The default output directory is C:\Games\N64\Plugin. The directory can be changed in the project properties.