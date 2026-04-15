<img align="right" alt="The ctrmus icon" src="meta/icon.png">

# SP303DS
A sampler, music chopper and pad player based off of the beloved Boss SP303. Their too expensive so i'll try making them an 3ds app.

Download latest in Releases when I release them fr.

## Features
* Plays PCM WAV, and MP3 files with any sample rate.
* DJ disk scratching (in progress).
* Plays music via headphones whilst system is closed.
* Ability to browse directories.
* Playing sounds off pads. 
* Other sp303 features (in progress).

## Compiling

Build dependencies:
- GNU Make
- [makerom](https://github.com/3DSGuy/Project_CTR)
- [bannertool](https://github.com/Steveice10/bannertool)
- [devkitARM](https://devkitpro.org/wiki/Getting_Started), with the following packages installed:
  - 3ds-mpg123
  - libctru


Make sure to put `C:\devkitPro\tools\bin` on your PATH.

To build, type `make` in the project folder.
