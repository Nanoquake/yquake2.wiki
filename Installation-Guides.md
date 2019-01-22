# Client Build

* Download the [latest](https://github.com/Nanoquake/yquake2/releases) build zip for your OS (macOS/OSX or Windows)
* Unzip it
* Open the `NanoQuake` binary
* Download the demo and maps using the automated script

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


### Upgrading existing build
1. Back up your seedAES.txt file, it is now stored in `.nanoquake` or in `AppData/Local/NanoQuake`.  
2. Grab the new build from GitHub and unzip it.    

## Linux
### Installation
`git clone https://github.com/Nanoquake/yquake2`

`cd yquake2`

`sh Ubuntu_install.sh`

`python3 start.py`