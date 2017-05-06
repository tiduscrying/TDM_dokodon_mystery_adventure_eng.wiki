# What is LayeredFS?
Good question. I've covered LayeredFS thoroughly on reddit in [this thread](https://www.reddit.com/r/3dshacks/comments/65o4zn/layeredfs_and_you_why_luma_70s_new_feature_is_one/), but for the sake of keeping all the information in one place, I will summarize some info here.  

## The gist of things
Each game has its own filesystem (FS) regardless of what kind of format it is in (CIA, 3DS, installed on your SD, physical cartridge). This is known as the RomFS, ROM filesystem. Inside the filesystem is all the code, scripts, images and so on that the game needs to work. For romhackers, this is where you start when looking to hack a game. You get your hands on a dump of the game, bust it open and poke around the file structure, looking for known file types and stuff that looks familiar. With the help of some PC utilities found on GBATemp, you can easily extract a romfs.bin file, which is just a container for all the contents of the RomFS or you can extract the RomFS in its entirety, with all the folders and files in an easily readable and editable fashion

LayeredFS is essentially a clone of the RomFS, but with edits made to it. These edits can range from one file replacement that, for example, makes a character wear a costume they don't normally wear in game, or can be total file replacements that add new levels, music and modes to a game entirely. The ways LayeredFS can be used is pretty limitless so long as you know what files to edit and how to properly edit them! 

## How can I use LayeredFS?
The simplest, most straightforward way is to use the CFW, Luma 3DS. Ever since version 7.0, LayeredFS has been baked into the CFW, making romhacks incredibly easy to use by eliminating the need for external loaders or rebuilding of roms in order to apply changes to a game's files.

You *can* however use a more out-of-date implementation via NTR CFW. The method is a bit more complicated, but I will outline how to use it regardless.

### Luma 3DS's Implementation
First thing first, download the latest release of Luma 3DS. The initial release that brought LayeredFS compatibility was version 7.0, but for *TDM: Dokodon! Mystery Adventure!*, it wasn't until version 7.0.3 that the game was fully compatible with Luma 3DS. 

Once downloaded you can proceed with the following:
* Plug your SD card into your computer (or access it via FTP or SMB)
* Stay in the root directory of your card and locate the "luma" folder
* Download the latest LayeredFS patch from this github repo
* Unzip the contents of the download to your PC. Keep navigating into folders until you see a folder titled "luma"
* Drag and drop the "luma" folder from your PC onto your SD card
* Plug your SD card back into your system and hold SELECT and POWER to boot into the Luma 3DS configuration menu
* Make sure "Enable Game Patching" is enabled in the settings and press START to reboot normally to your home menu.
* Start the game! Once you start seeing english loading text, you will know it is working!

For those of you who are curious as to what copying the "luma" folder from the release zip to your SD card exactly does, it is simply making the required directories and files needed to boot the game, load it's DLC and read it's layeredFS files from the SD card. 

### NTR CFW's Implementation
To get started with LayeredFS, you will need to download the LayeredFS plugin builder onto your PC from [here](https://github.com/44670/layeredFS/archive/master.zip). 

On your 3DS, you will need a compatible OFW that can use Boot NTR and you will also need the latest release. In addition to that, you will also need BootNTR installed on your system. This can be done using the .CIA file for the program or by downloading one of the multiple BootNTR programs from FBI's "TitleDB" menu option.

Once NTR CFW and BootNTR is installed on your system, proceed with the following to use LayeredFS:
#### If you own a digital copy/have the game installed on your SD card:
* Download the latest LayeredFS release from this github repo
* Download and install the latest version of Decrypt9 onto your system. Instructions for this can be found all over the net. If you followed the 3ds.guide to install CFW onto your system, you will already have it installed.
* Install the game onto your system using the official eShop, freeShop or CIAngel.
  * Alternatively, if you own the physical cartridge, see below for more extended instructions.

#### If you have the physical cartridge:
* Download the latest LayeredFS release from this github repo
* Download and install the latest version of Decrypt9 onto your system. Instructions for this can be found all over the net. If you followed the 3ds.guide to install CFW onto your system, you will already have it installed.
* Boot into Decrypt9 by holding whichever button you mapped it to when installing CFW or by opening the Luma and selecting the Decrypt9 payload.
* Navigate to "Gamecart Dumper Options"
* Select the option to "Dump Cart to CIA"

