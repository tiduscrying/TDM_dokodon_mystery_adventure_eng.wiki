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

You will need Asia81's fantastic 3DS Hacking Toolkit installed onto your system to decrypt the .CIA file for the game to obtain the files necessary to create your NTR layeredfs.plg. Download the latest release from [here](https://github.com/Asia81/HackingToolkit3DS/releases).

On your 3DS, you will need a compatible OFW that can use Boot NTR and you will also need the latest release. In addition to that, you will also need BootNTR installed on your system. This can be done using the .CIA file for the program or by downloading one of the multiple BootNTR programs from FBI's "TitleDB" menu option.

Once NTR CFW and BootNTR is installed on your system, proceed with the following to use LayeredFS:
#### If you own a digital copy/have the game installed on your SD card:
* Download the latest LayeredFS release from this github repo
* Download and install the latest version of Decrypt9 onto your system. Instructions for this can be found all over the net. If you followed the 3ds.guide to install CFW onto your system, you will already have it installed.
* Install the game onto your system using the official eShop, freeShop or CIAngel.
  * Alternatively, if you own the physical cartridge, see below for more extended instructions.
* Boot into Decrypt9 by holding whichever button you mapped it to when installing CFW or by opening the Luma chainloader and selecting the Decrypt9 payload.
* Navigate to "Content Decryptor Options"
* Navigate to "CIA Builder Options"
* Select "CIA Builder (SysNAND/decr.)"
  * If you still have an EmuNAND installed, select "CIA Builder (EmuNAND/decr.)
* Follow the instructions to on the screen. Use the arrow keys to navigate to the game's installation folder, "/title/00040000/00190E00" and press A to start dumping and building the CIA.
* This will take some time, but once it is done, turn off your system and insert your SD card into your computer.
* Locate and open the "files9" directory on your SD card
* If the dumping and decrypting process completed successfully, there will be a file called "000400000190E00.cia" in the folder. Copy this file to your PC.
* Place the 3DS Hacking Toolkit executable into the folder where you placed the newly dumped CIA file. 
* A command window will pop up. Don't worry, this is normal. Type the following into the command window, "CE"
* The command window will ask for your CIA's name. Type it in correctly 
  * You can rename it to something simpler, such as "taiko.cia" to avoid having to type in the entire TitleID into the command window)
* The program will ask if you want to unpack the exeFS. Type "n" for no into the command window.
* Once finished, the program will return to the option menu. You are done here, so you can either type "exit" into the window or close it using the buttons at the top of the window.
* Look back at your folder where you placed your CIA file, and the Hacking Toolkit executable. There will now be a lot more files in the directory.
* Copy the file named "DecryptedExeFS.bin" into whichever folder you extracted the layeredfs-master builder into earlier.
* Inside that folder will be a folder titled "workdir"
* Rename the "DecryptedExeFS.bin" to "ExeFS.bin" and place it into the "workdir" folder.
* Go back to the main layeredfs-master folder and double click on "build_layeredfs.bat" file
* Once it runs, it will exit automatically. Head back into the "workdir" folder and you will see a new file named "layeredfs.plg"
* Go back to your 3DS's SD card and create a folder called "plugin". Inside that folder, you will also need to create a folder called "000400000190E00"
* Copy and place the layeredfs.plg into the "000400000190E00" folder. The full folder structure for the file should be as follows: "SD:/plugins/000400000190E00/layeredfs.plg"
* Go back to the root of your SD card and create a folder titled "000400000190E00"
* Unzip the contents of the latest release of the english patch. Navigate into the folders until you see one titled "_data". Copy and paste that directory to the folder on the root of your SD card titled "000400000190E00"
* Eject your SD card from your computer and insert it into your 3DS. Boot up the system and open BootNTR.
* Once BootNTR exits back to the home menu, open the game. The screen will flash once or twice with a random color; this is normal and indicates that NTR is loading the layeredFS files properly.

 

#### If you have the physical cartridge:
* Download the latest LayeredFS release from this github repo
* Download and install the latest version of Decrypt9 onto your system. Instructions for this can be found all over the net. If you followed the 3ds.guide to install CFW onto your system, you will already have it installed.
* Boot into Decrypt9 by holding whichever button you mapped it to when installing CFW or by opening the Luma chainloader and selecting the Decrypt9 payload.
* Navigate to "Gamecart Dumper Options"
* Select the option to "Dump Cart to CIA"
* Once that is done, power off the system and insert your SD card into your computer.
* Locate and open the "files9" directory on your SD card
* If the dumping and decrypting process completed successfully, there will be a file called "000400000190E00.cia" in the folder. Copy this file to your PC.
* Place the 3DS Hacking Toolkit executable into the folder where you placed the newly dumped CIA file. 
* A command window will pop up. Don't worry, this is normal. Type the following into the command window, "CE"
* The command window will ask for your CIA's name. Type it in correctly 
  * You can rename it to something simpler, such as "taiko.cia" to avoid having to type in the entire TitleID into the command window)
* The program will ask if you want to unpack the exeFS. Type "n" for no into the command window.
* Once finished, the program will return to the option menu. You are done here, so you can either type "exit" into the window or close it using the buttons at the top of the window.
* Look back at your folder where you placed your CIA file, and the Hacking Toolkit executable. There will now be a lot more files in the directory.
* Copy the file named "DecryptedExeFS.bin" into whichever folder you extracted the layeredfs-master builder into earlier.
* Inside that folder will be a folder titled "workdir"
* Rename the "DecryptedExeFS.bin" to "ExeFS.bin" and place it into the "workdir" folder.
* Go back to the main layeredfs-master folder and double click on "build_layeredfs.bat" file
* Once it runs, it will exit automatically. Head back into the "workdir" folder and you will see a new file named "layeredfs.plg"
* Go back to your 3DS's SD card and create a folder called "plugin". Inside that folder, you will also need to create a folder called "000400000190E00"
* Copy and place the layeredfs.plg into the "000400000190E00" folder. The full folder structure for the file should be as follows: "SD:/plugins/000400000190E00/layeredfs.plg"
* Go back to the root of your SD card and create a folder titled "000400000190E00"
* Unzip the contents of the latest release of the english patch. Navigate into the folders until you see one titled "_data". Copy and paste that directory to the folder on the root of your SD card titled "000400000190E00"
* Eject your SD card from your computer and insert it into your 3DS. Boot up the system and open BootNTR.
* Once BootNTR exits back to the home menu, open the game. The screen will flash once or twice with a random color; this is normal and indicates that NTR is loading the layeredFS files properly.