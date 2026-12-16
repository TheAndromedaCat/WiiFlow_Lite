# Dolphin-only RetroAchievements mock

The Dolphin mock substitutes fixed local fixtures for WiiFlow ESP32 status
and achievement paging reads. This is NOT hardware emulation: no GPIO, SPI,
USB, cIOS timing, authentic game memory, or unlock submissions are tested.

## Build

Using devkitPro MSYS2 with DEVKITPRO=/c/devkitPro and
DEVKITPPC=/c/devkitPro/devkitPPC, run:

    make -f Makefile.main -j2 BUILD=build-dolphin-mock TARGET=boot-dolphin-mock RA_DOLPHIN_MOCK=1

Output: out/boot-dolphin-mock.dol.
The fake adapter has six invented achievements over three pages. The WiiFlow
loader HOME-menu RetroAchievements button is shown even with RA disabled.
Selecting it displays a page; selecting it again advances to the next page.

NEVER ship a mock build. A normal compile omits RA_DOLPHIN_MOCK and uses the
genuine adapter handshake and protocol.

## Isolated Dolphin

Installed executable: G:\Dolphin-x64\Dolphin.exe

    G:\Dolphin-x64\Dolphin.exe --user="E:\Projects\WiiFlow_Lite\dolphin-mock-profile" --exec="E:\Projects\WiiFlow_Lite\out\boot-dolphin-mock.dol"

The initial Dolphin launch exited without a useful log or confirmed menu
rendering. Wii NAND and WiiFlow resources still need investigation. This is
a compiled mock demonstration, NOT an end-to-end visual pass.

No System Menu, stock IOS, Wii theme, BootMii or Priiloader change is made.