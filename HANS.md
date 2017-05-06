# What is HANS?

HANS is the romfs replacement tool created by Smea. It is distributed via the Homebrew Starter Kit and relies on a renamed RomFS.bin file (usually named TITLEID.romfs and placed in the "SD:/HANS/" folder). This is a more simple way to load a romhack, but it is dependent on the homebrew launcher, which some people occasionally lose access to by updating their systems. Plus, loading up your exploit to launch HANS and then launch your romhack is a longer task than it needs to be. HANS does get the task done, of course, and it is still a very valid romhacking method, but it is outdated by now, especially with Luma 7.0.

The big advantage for HANS though is that it is compatible with real, legit game cartridges, meaning there is little to no legal grey area involved. Just put your cart in, launch HBL and then launch HANS or a HANS shortcut for your game and you've got your romhack.

Despite the preferred method being Luma 3DS's LayeredFS, I will still provide instructions on building the HANS romfs file for those who would like to use this method. I believe HANS can always be accessed so long as you have access to the Homebrew Launcher, so this means that if you have the physical cartridge and an unhacked system, you should still be able to load the game and it's translation using HANS.

## Obtaining a CIA and the ROMFS file
Even though HANS can be ran on a system without full CFW, dumping and obtaining the game's files will still require CFW and access to Decrypt9. 

*Alternatively, a CIA dump of the game could be obtained online, but this is illegal and I cannot provide instructions on how to obtain said files.*

You will need Asia81's fantastic 3DS Hacking Toolkit installed on your computer to open the rom once it is dumped and placed on your computer. You can download the latest release from [here](https://github.com/Asia81/HackingToolkit3DS/releases).

### Obtaining your CIA from a physical cartridge
* Download and install the latest version of Decrypt9 onto your system. Instructions for this can be found all over the net. If you followed the 3ds.guide to install CFW onto your system, you will already have it installed.
* Boot into Decrypt9 by holding whichever button you mapped it to when installing CFW or by opening the Luma chainloader and selecting the Decrypt9 payload.
* Navigate to "Gamecart Dumper Options"
* Select the option to "Dump Cart to CIA"
* Once that is done, power off the system and insert your SD card into your computer.
* Locate and open the "files9" directory on your SD card
* If the dumping and decrypting process completed successfully, there will be a file called "000400000190E00.cia" in the folder. Copy this file to your PC.

### Obtaining your CIA from a Digital Copy of the game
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

### Obtaining the ROMFS file
These instructions are applicable to both the Digital and Physical CIA dumps. Once you have your CIA on your computer, proceed as follows:
* Place the 3DS Hacking Toolkit executable into the folder where you placed the newly dumped CIA file.
* A command window will pop up. Don't worry, this is normal. Type the following into the command window, "CE"
* The command window will ask for your CIA's name. Type it in correctly
* You can rename it to something simpler, such as "taiko.cia" to avoid having to type in the entire TitleID into the command window)
* The program will ask if you want to unpack the exeFS. Type "n" for no into the command window.
* Once finished, the program will return to the option menu. You are done here, so you can either type "exit" into the window or close it using the buttons at the top of the window.
* Look back at your folder where you placed your CIA file, and the Hacking Toolkit executable. There will now be a lot more files in the directory.
* A new file will be created called "DecryptedRomFS.bin". From here, you have two options to inject the patch files into the RomFS file, Unpacking & repacking the file OR applying the Xdelta patch.

#### Unpacking & Repacking the RomFS
* Open the Hacking Toolkit and type RFSE to open the RomFS Extractor
* A new window will pop up. Click "Open" and navigate to where the DecryptedRomFS.bin file is located and select it. Press GO and the program will begin extracting the files of the RomFS into a folder.
* Open the zip file containing the latest patch release and navigate into the folders until you find a folder titled "_data"
* In the folder where your RomFS file was unpacked, you will see a "_data" folder
* Copy the "_data" folder from the release *over* the pre-existing _data folder. Press yes on any dialogs that pop up asking if you want to overwrite files.
Open the Hacking Toolkit once more and type RFSB to open the RomFS Builder
* A new window will pop up. This time open the directory your RomFS unpacked to and where you just overwrote the files.
* The program will begin building your romfs file. Once it is complete it will ask you to choose a name and location for the new file.
* Place it wherever you want for now, but name it "000400000190E00.romfs"
