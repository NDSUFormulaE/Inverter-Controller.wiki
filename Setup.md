# Setup
Follow this guide to get setup to build the project

## Tools

### Arduino IDE Setup
Download the Arduino IDE from their website for [windows](https://www.arduino.cc/download_handler.php?f=/arduino-1.8.13-windows.exe) or [linux](https://downloads.arduino.cc/arduino-1.8.16-linux64.tar.xz).

### Visual Studio Code
While `arduino-ide` is required to build the code their editor sucks if your project contains more than just the main `X.ino` file.

Our recommended IDE is `vscode`, the open-source version of visual-studio by Microsoft.

It can be found on their website for [windows](https://code.visualstudio.com/sha/download?build=stable&os=win32-user) or [using snap on linux](https://snapcraft.io/code).

### Setting up `git`
Download `git` from their website for [windows](https://git-scm.com/download/win) or [linux](https://git-scm.com/download/linux) (this contains package manager commands for most variants)

**Windows users** - make sure you setup `git bash` as it will be needed for enabling the ssh keys in the next section

### Creating SSH Keys
You will need SSH keys setup on your machine to handle cloning the `CAN_SPEC` submodule which is only available to `NDSUFormulaE` organization members. 

Contact `Brennan Coslett` at `brennan@coslett.org` for access.

Github's guide is fantastic and has tabs for windows and linux. It can be found [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

## Clone this repository
This repository uses `git submodules` [see here for more details](https://gist.github.com/gitaarik/8735255). 

To successfully clone the submodule repo `CAN_SPEC` which contains all the CAN definitions for the John Deere `PD400` Inverter (which are not public and need to be kept secret) run the following command:

    git clone --recursive git@github.com:NDSUFormulaE/Inverter-Controller.git

If your `submodules` get out of sync, this command with refresh them:

    git submodule update --init

### Additional libraries
- Open ``InverterApp/InverterApp.ino`` in the ``Arduino IDE``.
 - This application requires the ``TimeLib`` library to install click ``Tools`` in top bar, then click ``Manage Libraries``.
 - Search for ``TimeLib`` and install the library from Michael Margolis.
- You should be able to run the ``Verify`` and ``Upload`` buttons at the top of the IDE without any errors.
