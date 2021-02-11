# **Building From Source (Linux)**

## Overview
This is a quick guide on how to successfully build GLideN64 on "Linux". As long as you have an understanding of basic terminal commands and you are familiar with your distros package manager you should be all set!

## Dependencies
I can only list the Fedora and Ubuntu packages names, but a quick search on the net or the package manager should be able to point out the equivalent packages in your distro. Take names as approximations, not literal names.

### Fedora
`git` `gcc` `gcc-c++` `cmake` `libstdc++-static` `libX11-devel` `mesa-libGL-devel` `freetype-devel`

### Ubuntu
`git` `gcc` `g++` `cmake` `build-essential` `libpthread-stubs0-dev` `libgl1-mesa-dev` `libx11-dev` `libfreetype6-dev` `zlib1g-dev` `libpng16-dev`

**Search examples for APT**
```
apt-cache search libfreetype | grep -i dev
apt-cache search libpng | grep -i dev
apt list -a libx11-dev
apt show -a libgl1-mesa-dev
```

## Build in a nutshell
```
git clone https://github.com/gonetz/GLideN64.git
cd GLideN64/src
./getRevision.sh
cd ../projects/cmake
cmake -DMUPENPLUSAPI=On ../../src/
make
cd plugin/Release
chmod 644 *.so
cp *.so "your/emu/libs"
cp ../../../../ini/GLideN64.custom.ini "your/emu/libs"
```

### Variant steps
```
cd ../projects/cmake
rm -rf ../../src/GLideNHQ/inc
export CC=clang-8
export CXX=clang++-8
cmake -DUSE_SYSTEM_LIBS=On -DVEC4_OPT=On -DCRC_OPT=On -DMUPENPLUSAPI=On ../../src/
make -j4
cd plugin/Release
```

### Buffet?
```
cat Readme.txt
grep -i option ../../src/CMakeLists.txt
find ../../* | grep CMake
```

## Examples of use...
```
mupen64plus --gfx mupen64plus-video-GLideN64.so ../rute/rom.bin

export MYUSERSPACE="../../../my/my_user/folder"
mkdir -p "$MYUSERSPACE/lib"
cp ini/path/*.ini "$MYUSERSPACE/lib"
cp plugin/path/*GlideN*.so "$MYUSERSPACE/lib"
cp ../../../mupen/64/plus/path/m64p/lib/libmupen*so* "$MYUSERSPACE"
cp ../../../mupen/64/plus/path/m64p/lib/mupen64plus/mupen*.so "$MYUSERSPACE/lib"
export SEMIPORTABLE="--corelib $MYUSERSPACE/libmupen64plus.so.2.0.0 --plugindir $MYUSERSPACE/lib --datadir $MYUSERSPACE/lib"
mupen64plus $SEMIPORTABLE --gfx mupen64plus-video-GLideN64.so ../rute/rom.bin

mkdir -p "$MYUSERSPACE/conf" "$MYUSERSPACE/save" "$MYUSERSPACE/ss"
export PORTABLE="$SEMIPORTABLE --configdir $MYUSERSPACE/conf --savestate $MYUSERSPACE/save --sshotdir $MYUSERSPACE/ss"
cp ../../../mupen/64/plus/path/m64p/bin/mupen64plus "$MYUSERSPACE"
$MYUSERSPACE/./mupen64plus $PORTABLE --gfx mupen64plus-video-GLideN64.so ../rute/rom.bin

cd $MYUSERSPACE
echo "#!/bin/bash" > ugly_script
echo "set -e" >> ugly_script
echo "" >> ugly_script
echo "ORIG=\`dirname \"\$0\"\`" >> ugly_script
echo "PORTABLE=\"--corelib \$ORIG/libmupen64plus.so.2.0.0 --plugindir \$ORIG/lib --datadir \$ORIG/lib --configdir \$ORIG/conf --savestate \$ORIG/save --sshotdir \$ORIG/ss\"" >> ugly_script
echo "" >> ugly_script
echo "\$ORIG/./mupen64plus \$PORTABLE --gfx mupen64plus-video-GLideN64.so \"\${@}\"" >> ugly_script
chmod 755 ugly_script

export FTW="--set Video-GLideN64"
export FUU="bla/bla/bla/rute/rom.bin"
./ugly_script --windowed --resolution 960x720 $FTW[bilinearMode]=False $FTW[EnableClipping]=False $FTW[EnableNativeResTexrects]=1 $FTW[EnableCopyColorToRDRAM]=1 $FTW[EnableCopyColorFromRDRAM]=False "$FUU"

export PATH="$MYUSERSPACE:$PATH"
export CROP="$FTW[EnableOverscan]=True $FTW[OverscanNtscLeft]=15 $FTW[OverscanNtscRight]=15 $FTW[OverscanNtscTop]=9 $FTW[OverscanNtscBottom]=11"
export SDITHER="$FTW[UseNativeResolutionFactor]=4 $FTW[EnableDitheringPattern]=True $FTW[EnableHiresNoiseDithering]=True $FTW[DitheringQuantization]=True $FTW[RDRAMImageDitheringMode]=1 $FTW[EnableCopyColorFromRDRAM]=True"

ugly_script $SDITHER $CROP "$FUU"
```

Done :)

### For humans?

Text editors (doubtful), frontends and multi-system emulators
