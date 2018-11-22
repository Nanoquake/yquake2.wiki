# Client Source
## MacOS
### Dependencies

Install Homebrew

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

If installation of 'command line developer tools' fails, try downloading this separately from Apple. Mojave link below:

https://download.developer.apple.com/Developer_Tools/Command_Line_Tools_macOS_10.14_for_Xcode_10.1/Command_Line_Tools_macOS_10.14_for_Xcode_10.1.dmg

Install Dependencies

`brew install sdl2 openal-soft wget python`

### Installation
`git clone https://github.com/Nanoquake/yquake2`

`cd yquake2`

`sh OSX_install.sh`

`python3 start.py`

## Windows
### Setup Video
https://youtu.be/mQml6Jvu8d4
### Requirements
* 64bit Windows
* Microsoft Visual C++ redistributable (if don’t have previously)

### Installation
* Get the latest Nanoquake Windows zip file ([GitHub](https://github.com/Nanoquake/yquake2/releases))
* Unzip file - this contains the Nanoquake2 binary, the associated python wallet and also a whole embedded python environment.
* Download the quake2 demo file - _we are unable to include it due to its licence_. - [q2-314-demo-x86.exe](https://deponie.yamagi.org/quake2/idstuff/q2-314-demo-x86.exe)
* Run `q2-314-demo-x86.exe` to unzip the files; if you hit extraction errors try right clicking and selecting an extraction option (instead of the self-extraction).
* In `Install/Data/baseq2/` copy the `pak0.pak` and `players` files from the demo folder into the `baseq2/` folder in Nanoquake (there should already be `pak16.pak` in the folder).
* To start Nanoquake
  * create a shortcut to the Nanoquake python.exe, then edit the the shortcut and change the _Target_ from `python.exe` to `python.exe start.py`
* If you get `Couldn't load pics/colormap.pcx` when starting the game you haven't correctly installed pak0.pak from the demo file.

### Upgrading existing build
1. Back up your seed.txt file from existing build to a different location.  
2. Grab the new build from GitHub and unzip it.  
3. Select all files in the new build's folder then drag over to your existing folder and select Replace the files in the destination when prompted.    

## Linux
TBD