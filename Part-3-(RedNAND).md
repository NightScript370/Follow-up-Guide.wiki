This part of the guide will use two terms you must be familiar with in order to understand what's going on: SysNAND and RedNAND (named for redirected NAND). The term SysNAND refers to a physical chip inside your 3DS which contains all system software, the OS, the bootloader, and so on (games, themes, and save files for installed games are stored and encrypted on the SD card). Doing something sketchy to your SysNAND, even if it's just removing a system title, can result in a bricked 3DS (it becomes as useful as a brick).

Because of this, we keep the 9.2.0 SysNAND as it is, but we copy it to a partition on your SD card then redirect to it when any Custom Firmware (CFW) is launched. Using this method, you can unlink theses two NANDs and have a fully exploitable 9.2.0 system that can launch a secondary OS at the latest version (10.7.0) which is then patched to allow exploits to work.

If your SysNAND is ever broken, you have a bricked system, but if your RedNAND is broken, you will only have bricked the RedNAND which is easy to fix. A SysNAND brick can only be recovered by soldering internal components and writing an existing SysNAND backup from your computer to the internal memory (or by using arm9loaderhax), but RedNAND bricks can be recovered just by using a homebrew application such as EmuNAND9 to restore your RedNAND from backup.

RedNAND, since it is completely separate from your SysNAND, can be updated to the latest version, allowing you to play all games on an exploited system.

This part of the guide will take you through the process of setting up RedNAND and a CFW on your SD card and device, then through the process of formatting one of the NANDs to unlink them from each other.

Note that the terms EmuNAND and RedNAND refer to slightly different implementations of [the same concept](http://3dbrew.org/wiki/NAND_Redirection).

##Overview of steps

This section will take you through the steps of setting up a CFW ("Custom Firmware"), specifically Luma3DS by AuroraWright, which can boot a RedNAND partition off the SD card. This requires access to arm9 kernel, and is one of the reasons we downgraded to 9.2.0 earlier.

The actual creation of the RedNAND is handled by an application called EmuNAND9 by d0k3 which formats your SD card to contain a partition on it which houses a copy of your system's internal memory (NAND Chip).

The NAND does not contain any of your user content (games, saves, dlc, themes, etc), rather just all system titles, some console unique files, and a "link" to the folder on your SD card which does contain all of your user content. This "link" is what is replaced during a system format, causing the 3DS to look in a new folder for content (with a different encryption key so other NANDs can't use it).

In this process, we will copy the NAND containing this link to your RedNAND and format the SysNAND then perform a process called "unlinking," which is when you format one NAND to completely separate the NANDs from each other, ensuring they do not try to use the same SD card folder, which can cause many weird side effects.

Following this, we update the RedNAND, but not the SysNAND since we still need access to that to perform the arm9 kernel exploit, to the latest version.

#### What you need

* [slot0x11key96.bin](https://mega.nz/#!IgdFVJiK!TTdhiZ25uxoWlciIySVOynTcHCh8Oyp9JQMzu4opPy4) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZzB5dUhtMjlfcnc/view?usp=sharing))
* [slot0x25keyX.bin](https://mega.nz/#!BoFyzbzT!95N9tJXAi8BfPUzlbwuZC8r8S6Sq6oy-UfuAZz3LhHo) ([Mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZ1VNUHpQd2owUlE/view?usp=sharing))
* The latest release of [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* The latest release of [TinyFormat](https://github.com/javimadgit/TinyFormat/releases)
* The latest release of [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)    
* The latest release of [FBI](https://github.com/Steveice10/FBI/releases)

#### Instructions

1. Copy both `slot0x11key96.bin` and `slot0x25keyX.bin` to the root of your SD card
2. Copy the `Luma3DS.dat` file, the `3ds` folder, and the `luma` folder from the Luma3DS zip to the root of your SD card
3. Copy and merge the `3ds` folder from the EmuNAND9 zip to the root of your SD card
4. Copy the `TinyFormat` folder from the TinyFormat zip to the `/3ds/` folder on your SD card
5. Copy the `3ds` folder and the `FBI.cia` file from the FBI zip to the root your SD card
3. **Backup every file on your SD card to a folder on your computer, all files will be deleted in the next step**
4. Reinsert your SD card into your 3DS, then get into the Homebrew Launcher through the entrypoint of your choice
5. Open EmuNAND9 **(This can sometimes take a few tries - if you still can't get it to work after quite a few, you can rerun the downgrade to make sure everything worked properly)**
6. Select the "Complete RedNAND setup" option
7. Ignore the `starter.bin` prompt and press A to continue
8. Confirm and wait for it to finish
(If this fails or gives you an error do NOT continue; you should follow the troubleshooting guide)
9. Press Select on the main menu to eject your SD card
10. Put your SD card in your computer, then copy all your files back into it. You might notice that it has less space. Thats because Emunand is installed on a unalocated patition on your SD card.
11. Reinsert your SD card into your 3DS, then press Start to reboot
12. Get into the Homebrew Launcher through the entrypoint of your choice
13. Open Luma3DS
14. Activate "Show current NAND in System Settings"
15. Press Start to boot RedNAND (you must launch Luma3DS from the Homebrew Launcher every time you want to boot RedNAND)
16. If you boot into the home menu, you have successfully launched RedNAND
17. Reboot into SysNAND and get into the Homebrew Launcher through the entrypoint of your choice (menuhax will always launch the Homebrew Launcher from SysNAND)
18. Open TinyFormat
19. Press Y to format your SysNAND (Don't worry, everything is still saved on RedNAND)
20. Go through initial setup without linking your Nintendo Network ID, you want it to remain linked only to RedNAND to prevent issues
21. Reinstall menuhax on SysNAND as the format will have removed it (Redo [Part 1](https://github.com/maorninja/Guide/wiki/Part-1-(Homebrew))
22. Boot RedNAND
23. Open System Settings
24. **If you do not see "Emu" in front of the version number, then you are not on RedNAND. DO NOT UPDATE, FIND WHAT WENT WRONG**
25. Update your **RedNAND** to the latest version using system settings (**Once you exit System Settings / Data Management you will be returned to SysNAND, make sure to enter back into RedNAND before updating!**)
26. As your 3DS is setup right now, you must launch Luma3DS from the Homebrew Launcher every time you want to boot RedNAND; by the end of the guide you will boot into CFW SysNAND by default instead of SysNAND

Part 4 and part 5 will be discussing how to get Arm9Loaderhax. You will get 100% boot rate, Fast boot time, no need for Emunand, CFW sysnand, and even unbricking a console without hardmod. You will need to downgrade to 2.1, flash Emunand to SysNAND, Get the OTP, restore console before we messed with it, Complying OTP, Installing A9LH, Flash Emunand to SysNAND, and delete Emunand. It is optional but recommended. This will take a few hours of your time. If, however, you do not want this but want to autoboot into Luma3DS, there are some extra steps. There is some negative side effects like not being able to play smash and Monster Hunter 4 ultimate on a old 3DS, and installing DSI/GBA games on both EmuNand and sysnand.

27. Go into menuhax settings and change from type 1 to type 2.     
28. Hold the Down button and tap the touch screen.     
29. Exit Menuhax and open Luma3DS. *Hold L while booting into Luma3DS*     
30. You will see Menuhax load up. Do not worry, were booting up Luma3DS sysnand.      
31. Select FBI and install the CIA version.       
32. Press start and press A and Down at the same time.        
33. If you see FBI, congratulations.       
34. Reboot and do the same for EmuNand
35. Shut down your 3DS and connect your SD card to your Computer.   
36. Download [my CFW zip file](https://www.dropbox.com/s/y7vrroq46yil9j1/boot.zip?dl=0) **9.2.0 USA only**
37. I am in middle of complying for 9.1/9.0 and other regions. Please be patient
38. Extract it to the root of your SD card    
42. Eject your SD card and insert it into your computer

Congratulations. You have setup Luma3DS to autoboot into Emunand.

You can now Hold Select to see the Luma3DS settings.   
You can now Hold L to load CFW SysNand    
You can now Hold X to load Brahma2    
You can now Hold Y to load EmuNAND9    
You can now Hold Start to load Decrypt9WIP    
You can now Hold B to load The homebrew launcher    
You can now Hold Left on the D-Pad to load the Boot Settings    
You can now hold Down on the D-Pad to load normal SysNAND    