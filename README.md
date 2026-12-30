# fast-quit

An ASI mod for GTA San Andreas and SA-MP that closes the game instantly when you quit.

It works for `/q`, Quit Game in the pause menu and the window's X button.

## Credits

Written by **rraggerr** and originally posted as "Fast Exit" on BlastHack: https://www.blast.hk/threads/259716/

This repo only hosts the source code and a build of it. The original thread doesn't state a licence, so all rights remain with the author.

## Requirements

- GTA San Andreas 1.0 US
- An ASI loader
- SA-MP 0.3.7 R1 to R5 or 0.3.DL for `/q`. Only R1 has been tested with this build.

## Install

Download `fast-quit.asi` from the [releases page](https://github.com/immediate365/fast-quit/releases) and put it in your GTA San Andreas folder, or in `scripts` if your ASI loader uses it.

To uninstall, delete the file.

## Good to know

- The game is killed, not shut down, so other mods and scripts can't save or clean up on exit.
- The plugin patches the game in memory and then unloads itself. Some ASI loaders may report this as a failed load (error 1114), which is expected.

## Build

Needs Visual Studio with the C++ Clang tools. From an x86 Native Tools Command Prompt:

```
clang-cl --target=i686-pc-windows-msvc /std:c++20 /O2 /GS- /GR- /c fast-quit.cpp
link /DLL /MACHINE:X86 /NODEFAULTLIB /ENTRY:DllMain /SUBSYSTEM:WINDOWS /OUT:fast-quit.asi fast-quit.obj ntdll.lib
```
