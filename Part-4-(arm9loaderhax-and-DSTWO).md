Okay. Many of you know the DSTWO+ flashcart. It is an enhanced flashcart for DS games that has the additional function: it can emulate Gateway to play .3ds roms. Some of you were (un)lucky enough to get this one. There's a problem, however: some of the latest launchers (3.5 and so on) have the detection of counterfeit carts ("brick code", 3.6+ ones don't even allow you to select games) making it seemingly impossible to play games on DSTWO+ with the latest EmuNAND. But there's a way to fix it and to make 3.4.1 launcher work with 11.0 EmuNAND.
Unfortunately, this method only works with Old 3DS/2DS (no new ones, 3.4.1 doesn't support 9.6+ New 3DS EmuNAND)

The final step of this guide is to install arm9loaderhax and setup CakesFW to run just milliseconds into the boot. This is accomplished by using SafeA9LHInstaller by [AuroraWright](http://gbatemp.net/members/46970/), then setting it up to work with BootCtr9, a boot manager that lets us load things on boot.

This will install [Delebile's Fork](https://github.com/delebile/arm9loaderhax) of arm9loaderhax.

**If you currently have Updated SysNAND + Cakes/Updated SysNAND + Luma3DS and want to switch to Gateway, just follow "Preparatory work" and "Part 2"**

**Don't update your SysNAND or you will brick on N3DS/O3DS will lose arm9loaderhax**

There is a special Arm9LoaderHax installer for Gateway. However, we will not be using that [for the following reasons](https://gbatemp.net/entry/psa-dont-use-gateways-arm9loaderhax-installation-tools.11242/)

We will also setup the ability to launch HourGlass9 from arm9loaderhax, giving us the ability to unbrick our SysNAND from situations that would normally brick us by restoring from backup.

#### What you need

* [data_input.zip](https://mega.nz/#!Qkth0BoI!pDgWMamN5cu6HZ91j238MNh7q5ROQKq-a6NLC7Q0dhU) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZUVfWkJkYlM1UEU/view?usp=sharing))
* [payload_input.zip](https://mega.nz/#!YhNRVZAB!Dyx315T174kdy9E3IyOfeXEek-L8262BJnozHHMcez4) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRjh1eXZDRmhXWUk/view?usp=sharing))
* [slotkey_input.zip](https://mega.nz/#!R0VQGDLJ!LIUoz_ErqmbXpOO2cBsmyG6KGCgBdR5xjOg7EPci5Ao) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDN0ZaTjFfQkpNc3M))
* [boot_config.ini](https://gist.github.com/maorninja/f6f86b69f9ff82d0ee574ac46aaac0d3)
* The latest release of [BootCTR9](https://github.com/hartmannaf/BootCtr9/releases)
* The latest release of [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* The latest release of [HourGlass9](https://github.com/d0k3/Hourglass9/releases/)
* The latest release of [HBLauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* The latest release of [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* The latest **Stable** release of [Gateway](http://maxconsole.com/maxconsole_files/gateway/GW_ULTRA_3_4_1.zip)
* The Gateway [arm9loaderhax.bin](http://www95.zippyshare.com/v/dUmGiuMw/file.html) file
* The latest **Stable** release of [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases/tag/v1.5.2)
* The latest release of [Uncart for arm9loaderhax](https://github.com/AuroraWright/uncart/releases)
* The 9.9.0 Update files for your Device and region (look it up on google/bing)
* The latest release of [HxD](https://mh-nexus.de/en/downloads.php?product=HxD)

#### Instructions

##### Section I - Preparatory work

2. Delete the `Decrypt9` folder from the root of your SD card if you have one
3. Copy the `a9lh` folder from `data_input.zip` to the root of your SD Card
3. Copy and merge the `a9lh` folder from `payload_input.zip` to the root of your SD Card
4. **Copy your console specific `OTP.bin` (the one you got in Part 4) to the `/a9lh/` folder on the root of your SD card**
1. Copy and merge the `3ds` folder from the SafeA9LHInstaller zip to the root of your SD card
2. Copy `SafeA9LHInstaller.dat` from the SafeA9LHInstaller zip to the root of your SD card
2. Copy `arm9bootloader.bin` and `arm9loaderhax.bin` from the BootCtr9 zip to the root of your SD card
3. Copy `hblauncher_loader.cia` from the `hblauncher_loader` zip to the root of your SD card
3. **Copy `boot_config.ini` from the "What you need" section above the to the root of your SD card (not from the BootCtr9 zip)**
7. Copy `Decrypt9WIP.bin` from the Decrypt9WIP zip and `arm9loaderhax.bin` from the Uncart zip to the `/a9lh/` folder on your SD card
6. Rename `arm9loaderhax.bin` from the Uncart zip in `/a9lh/` to `uncart.bin`
1. Copy the contents of `slotkey_input.zip` to the root of your SD card
1. Copy and merge the `3DS` folder from the EmuNAND9 zip to the root of your SD card
2. Copy `EmuNAND9.bin` from the EmuNAND9 zip to the `/a9lh/` folder on your SD card
2. Copy your `emuNAND_original.bin` backups from Section I to the root of your SD card
3. Copy over `launcher.dat` from the Gateway 3DS zip to the root of your SD card
4. Copy over the `arm9loaderhax.bin` file to the `a9lh` folder on your SD card

##### Section II - Editing Homemenu

1. Get the Home Menu title: It should be:     
`0004003000009802` for EUR,      
`0004003000008F02` for USA or       
`0004003000008202` for JPN consoles.      
2. Open the hex editor and go to offset 0x2F9C. Change 2 bytes to FF FF (to change version number to 65535). This way you can avoid Home Menu updates. Alternatively, you can change the bytes to 60 00, 64 00 or 6C 00 for EUR, USA and JPN menus respectively to safely update EmuNAND in the future without the fear to screw it up. Save the modifications.
3. Copy the edited home menu to the root of your SD card.

##### Section III - Installing arm9loaderhax

12. Reinsert your SD card into your 3DS
14. Get into the Homebrew Launcher on SysNAND through the entrypoint of your choice
13. Launch SafeA9LHInstaller
14. "Exploiting arm9" should be nearly instant, if you get stuck restart and try again
14. Select Full Install
15. The installer will now install arm9loaderhax on your device (this is very fast)
16. Hold L on boot to enter the Gateway menu. If you get a black screen, [follow this troubleshooting guide](https://github.com/maorninja/Guide/wiki/Troubleshooting#ts_sys_a9lh).

##### Section IV - Restore RedNAND

11. Shutdown holding Down+B, then open HourGlass9 from arm9loaderhax by holding Start on boot
1. Go to "EmuNAND Backup/Restore..."
2. Select "NAND Restore"
3. Confirm and restore from `emuNAND_original.bin`

#####Section V - Finalizing setup

1. Reinsert your SD card into your 3DS
2. From EmuNAND Manager Options, make a backup of SysNAND to sysNAND.bin
3. Press Select on the main menu to eject your SD card, then put it in your computer
4. Rename sysNAND.bin to sysNAND-A9LHAX.bin, sysNAND.bin.sha sysNAND-A9LHAX.bin.sha, and copy both to a safe location on your computer; this is a SysNAND backup containing arm9loaderhax 
5. Delete sysNAND-A9LHAX.bin and sysNAND-A9LHAX.bin.sha from your SD card
6. Reinsert your SD card into your 3DS then press Start to reboot
7. Update your Emunand to the latest version using system settings (if it is not already)
8. Open Health and Safety (which is now FBI)
9. Select "SD"
10. Navigate to the edited home menu and press A to install
14. Reboot!
8. Open Health and Safety (which is now FBI)
9. Select "SD"
10. Navigate to hblauncher_loader.cia and press A to install
11. Navigate to lumaupdate.cia and press A to install
12. Exit with the home button
13. Launch the Homebrew Launcher from the home menu icon at least once to ensure the payload is functional
14. Reboot!

If everything has gone according to plan, arm9loaderhax will be installed to your device, you will have a CIA installer, and you'll be able to launch the Homebrew Launcher from an icon on your home menu. Your device will now automatically launch into EmuNAND.

You will no longer be able to boot without the SD card in, that is normal.    
You will now boot EmuNAND by default.    
You can now hold Select on boot to launch the Luma3DS configuration menu.    
You can now hold Start on boot to launch HourGlass9, a full featured NAND tool.    
You can now hold Y on boot to launch EmuNAND9, a full featured RedNAND and SD management tool.    
You can now hold X on boot to launch Uncart, a tool for [converting a physical game cart](https://www.reddit.com/r/3dshacks/comments/40etaz/) to an installable file. (in the linked guide, replace Brahma with arm9loaderhax)      

You can now update to [ShadowNAND](https://github.com/maorninja/Guide/wiki/ShadowNAND-Update)