#####So what is it?        
It's a Windows program to convert 3DS roms to CIA files, those CIA files can then be used to install
the converted 3DS rom on Gateway or Custom FirmWare (CFW)
It can convert Multiple roms at 1 go :)

#####Why a guide if it's so simple?
Why are there guides for everything?, for example internet for dummies, etc...
A guide with ugly taken pictures and badly taken screenshots sometimes say more then 1000+ words!

So let's start

#####What you need

The latest release of [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
The latest release of [3DS Simple CIA Converter](https://gbatemp.net/attachments/3ds-simple-cia-converter-v4-3-rar.46661/)

##Instructions

1. Unzip the rar to wherever you like 
3. Copy Decrypt9WIP.bin to luma/payloads/select_Dec9.bin
2. Find your roms you want to convert to CIA and place them in the rom folder (in my case: d:\3DS_2_CIA\roms)
3. Start "3ds_simple_cia.exe" and choose "Create 'ncchinfo.bin' file" and if you want, check FW Spoof.     
- FW Spoof is only needed if your EmuNAND is lower then the Firmware the game needs to run
4. 3ds_simple_cia will ask for a folder, It will automaticly pick the roms folder, so just hit the button folder select NO need to type anything!
5. Then it will ask for a folder where to store the ncchinfo file, just hit the save button (see screenshot) again, you don't have to type anything!      
Important: LEAVE "3ds_simple_cia" window OPEN, don't close it (the truth, yeah you can close it if you want :P but it's easier to just leave it open anyway :D)
6. Now, remove the SD/MicroSD from your (N)3DS(XL) and connect it to your computer
7. Copy ncchinfo.bin to the root of your SD card, 
8. Safely remove the sd from your computer and place the sd back in your 3ds and boot into "Decrypt9" by holding L+Select
9. Go to XORpad Generator Option
10. Under XORpad Generator Option select NCCH Padgen

As you can see, you need a few keys to work in the latest Decrypt9 (slot0x25KeyX.bin/slot0x18KeyX.bin/slot0x1BKeyX.bin, search the internet, i can't provide you with them)

1. When NCCH Padgen says succeeded! you can press B to go back to the main UI and then shut down your 3DS (Hold <-+START), 
2. Remove your SD and connect it to your computer.
3. You see multiple xorpads, depends on how many 3DS roms you placed in the "rom" folder. Select ALL xorpads and move them to your xorpads folder where you placed 3ds_simple_cia.exe.
4. Now go back to your 3DS Simple CIA Conveter program (you sure have left open, if not restart it)
5. Select "Convert 3DS ROM to CIA" a windows pop up to select a folder, leave it like it is and press "Select folder". No need to type anything!
6. A few seconds or minutes later you will see a small windows pop up saying "Finnished" press "OK" and close the program
7. Now go to your "cia" folder and you will see your converted 3ds roms as cia files
8. Install with FBI 