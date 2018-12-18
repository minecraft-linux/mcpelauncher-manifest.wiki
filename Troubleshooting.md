**Contributing to this section is welcome and appreciated.** If you have ran into an issue with the launcher and managed to fix it, please put it here (and if you are unsure if it's the best place, please first contact me on [the project's Discord](https://discord.gg/TaUNBXr) before)

## Table of contents
- [Could not find the game launcher](https://github.com/minecraft-linux/mcpelauncher-ui-manifest/wiki/Troubleshooting#could-not-find-the-game-launcher)
- [The launcher crashes when I press Download and Play](https://github.com/minecraft-linux/mcpelauncher-ui-manifest/wiki/Troubleshooting#the-launcher-crashes-when-i-press-download-and-play)
- [Clearing the launcher UI data](https://github.com/minecraft-linux/mcpelauncher-ui-manifest/wiki/Troubleshooting#clearing-the-launcher-ui-data)
- [Graphics performance issues (software rendering)](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#graphics-performance-issues-software-rendering)
- [MSA daemon could not be found](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#msa-daemon-could-not-be-found)
- [No audio in the game launcher](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#no-audio)
- [Updating the launcher](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#updating-the-launcher)
- [1.8 does not work and crashes with `failed to locate madvise`](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#18-does-not-work-and-crashes-with-failed-to-locate-madvise)
- [Obtaining the game log](https://github.com/minecraft-linux/mcpelauncher-ui-manifest/wiki/Troubleshooting#obtaining-the-game-log)
- [File picking doesn't work or crashes](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#file-picking-doesnt-work-or-crashes)

## Graphics performance issues (software rendering)
If the game is running badly, it might be using software rendering (identified by the `llvmpipe` string in the renderer). If you have been redirected here by a link in the launcher this is the case.

You should make sure to install the proper 32-bit graphic drivers for your hardware.
- For integrated graphics and most AMD GPUs (and maybe Nvidia on nouveau) - `sudo apt-get install libegl1-mesa:i386 libegl1-mesa-drivers:i386`
- You may need to reinstall the proprietary drivers if you had installed them manually before.

## MSA daemon could not be found
Make sure you have properly installed the following packages: `msa-daemon msa-ui-qt`
If compiling from sources, make sure to install the MSA component.

## No audio
- **Ubuntu:** Make sure `libasound2:i386` is installed. If it is, you may need to install `libpulse0:i386`.
- **Other distros:** Make sure to install alsa (asound) and/or pulseaudio depending on your system configuration.

## Updating the launcher
Depending on your system the process may vary:
- Ubuntu prebuilt packages - `sudo apt-get update && sudo apt-get upgrade`
- Mac OS - Redownload the package

## 1.8 does not work and crashes with `failed to locate madvise`
Make sure to [update the launcher](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Troubleshooting#updating-the-launcher). If you have switched from using a source build to a binary one, [make sure to uninstall the source one first](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki/Compiling-from-sources#uninstalling).

## File picking doesn't work or crashes
You need to install the `zenity` utility:
- Ubuntu - `sudo apt-get install zenity`