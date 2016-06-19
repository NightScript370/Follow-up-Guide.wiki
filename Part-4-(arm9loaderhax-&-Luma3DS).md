The final step of this guide is to install arm9loaderhax and setup Luma3DS to run just milliseconds into the boot. This is accomplished by using SafeA9LHInstaller by [AuroraWright](http://gbatemp.net/members/46970/).

This will install [Delebile's Fork](https://github.com/delebile/arm9loaderhax) of arm9loaderhax.

**If you followed an old version of this guide that did not include Updated SysNAND and want to switch to Updated SysNAND + Luma3DS, just do this entire Part, but skip "Section II - Installing arm9loaderhax"**

**If you currently have Updated SysNAND + Cakes and want to switch to Updated SysNAND + Luma3DS, just follow "Preparatory work."**

**If you used an old revision of this page (and already have Updated SysNAND + Luma3DS), you may only have the ability to launch Decrypt9, if you would like to switch to the new method, download the latest Luma3DS version and follow "Preparatory work."**

This guide uses "Updated SysNAND" mode, in which we copy our RedNAND to SysNAND (to keep games and such) and install arm9loaderhax to have permanent SysNAND hax with no RedNAND required at all.

We will also setup the ability to launch HourGlass9 from arm9loaderhax, giving us the ability to unbrick our SysNAND from situations that would normally brick us by restoring from backup.

For information on updating Luma3DS, read [this](https://github.com/AuroraWright/Luma3DS/wiki/Installation-and-Upgrade).

###Overview of steps

In this section, we will go through the process that all the other steps have led up to: actually installing arm9loaderhax.

This is nearly the best possible kind of device exploit because it is permanantly installable into the NAND firm partitions, and runs before most of the OS loads, allowing it to not only work on all versions once installed, but also protect itself and recover from most situations that would brick a non-a9lhax 3DS such as a nonfunctional home menu or bad title install.

The file arm9loaderhax.bin is what is launched by arm9loaderhax itself after it finishes loading off of NAND, and can be any valid arm9 payload. This file can be replaced at any time, although Luma3DS allows for the launch of other arm9 payloads by holding buttons on boot.

In this case, we use Luma3DS by AuroraWright to boot a patched SysNAND directly, allowing us to completely bypass the need for any kind of RedNAND, vastly simplifying the usage of a hacked 3DS in addition to saving SD card space.

Once arm9loaderhax is installed and Luma3DS is setup with the correct options, we then backup our SD card and format it using EmuNAND9 to remove the now obsolete RedNAND and reclaim the SD card space it previously used.

During this process, we also setup programs such as FBI (installs CIA formatted games and applications), Luma3DS Updater (updates our CFW installation easily), Uncart (converts physical cartridge games to digital CIA files), Hourglass9 (allows us to restore NANDs and such before boot to recover from bricks and do many other miscellaneous functions), and EmuNAND9 (manages RedNAND installations in addition to several miscellaneous features).

Screeninit arm9loaderhax payloads turn on the screen before handing control over to arm9loaderhax.bin (making sure it works with all arm9loaderhax.bin files), while noscreeninit arm9loaderhax payloads do not (allowing arm9loaderhax.bin to control things like brightness during boot). You can choose to use either (the guide used to only have screeninit payloads).

#### What you need

* [data_input.zip](https://mega.nz/#!Qkth0BoI!pDgWMamN5cu6HZ91j238MNh7q5ROQKq-a6NLC7Q0dhU) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDZUVfWkJkYlM1UEU/view?usp=sharing))
* [payload_input.zip](https://mega.nz/#!YhNRVZAB!Dyx315T174kdy9E3IyOfeXEek-L8262BJnozHHMcez4) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDRjh1eXZDRmhXWUk/view?usp=sharing))
* [slotkey_input.zip](https://mega.nz/#!R0VQGDLJ!LIUoz_ErqmbXpOO2cBsmyG6KGCgBdR5xjOg7EPci5Ao) ([mirror](https://drive.google.com/open?id=0BzPfvjeuhqoDN0ZaTjFfQkpNc3M))
* The latest release of [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* The latest release of [ShadowNAND Installer](https://github.com/RShadowhand/ShadowNAND_Installer/releases/latest)
* The latest release of [ShadowNAND](https://github.com/RShadowhand/ShadowNAND/releases/latest)
* Download other required files from [here](https://mega.co.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI)
* The latest release of [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)
* The latest release of [HourGlass9](https://github.com/d0k3/Hourglass9/releases/)
* The latest release of [HBLauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* The latest release of [Luma Updater](https://github.com/Hamcha/lumaupdate/releases)
* The latest release of [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* The latest **Stable** release of [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases/tag/v1.5.2)
* The latest release of [Uncart for arm9loaderhax](https://github.com/AuroraWright/uncart/releases)
* *New 3DS:*
    + Luma3DS NTR [firmware bin](https://mega.nz/#!p0tTDJIQ!aikEtlvB8cjq-aJG9jC6GKx4uvlwN6oI9X2m1OY_ylE) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDM016eHZBQV95anc/view?usp=sharing)) zip file
* *Old 3DS:*
    + Luma3DS NTR [firmware bin](https://mega.nz/#!04lmVQxD!7IMsl4ChzKhkEaPXhCvEPmbEq_PpD9i06EzrIjtVSIQ) ([mirror](https://drive.google.com/file/d/0BzPfvjeuhqoDVFhnaVNzMlR4SVk/view?usp=sharing)) zip file

#### Instructions

##### Section I - Preparatory work

2. Delete the `Decrypt9` folder from the root of your SD card if you have one
3. Copy the `a9lh` folder from `data_input.zip` to the root of your SD Card
3. Copy and merge the `a9lh` folder from `payload_input.zip` to the root of your SD Card
4. **Copy your console specific `OTP.bin` (the one you got in Part 4) to the `/a9lh/` folder on the root of your SD card**
1. Copy and merge the `3ds` folder from the SafeA9LHInstaller zip to the root of your SD card
2. Copy `SafeA9LHInstaller.dat` from the SafeA9LHInstaller zip to the root of your SD card
3. Copy `hblauncher_loader.cia` from the `hblauncher_loader` zip to the root of your SD card
1. Copy `arm9loaderhax.bin` and the `luma` folder from the Luma3DS zip to the root of your SD card
7. Copy `HourGlass9.bin` from the HourGlass9 zip to the `/luma/payloads/` folder on your SD card
5. In the `/luma/payloads` folder, rename `HourGlass9.bin` to `Start_Hour9.bin`
1. Copy and merge the `3DS` folder from the EmuNAND9 zip to the root of your SD card
7. Copy `EmuNAND9.bin` from the EmuNAND9 zip to the `/luma/payloads/` folder on your SD card
5. In the `/luma/payloads` folder, rename `EmuNAND9.bin` to `y_EmuN9.bin`
7. Copy `arm9loaderhax.bin` from the Uncart zip to the `/luma/payloads/` folder on your SD card
5. In the `/luma/payloads` folder, rename `arm9loaderhax.bin` to `x_Uncart.bin`
1. Copy the contents of `slotkey_input.zip` to the root of your SD card
55. Put ShadowNAND files, other required files, and your `otp.bin` to `SD:\homebrew\a9lh\`
56. Copy `arm9loaderhax.bin` from the `ShadowNAND_installer.zip` file to the `/luma/payloads/` folder on your SD card
5. In the `/luma/payloads` folder, rename `arm9loaderhax.bin` to `select_ShadowNAND.bin`
3. Copy `firmware.bin` from the Luma3DS NTR Firmware zip to the `/luma/` folder on your SD card
2. Copy your `emuNAND_original.bin` backups from Section I to the root of your SD card

##### Section II - Installing arm9loaderhax

12. Reinsert your SD card into your 3DS
14. Get into the Homebrew Launcher on SysNAND through the entrypoint of your choice
13. Launch SafeA9LHInstaller
14. "Exploiting arm9" should be nearly instant, if you get stuck restart and try again
14. Select Full Install
15. The installer will now install arm9loaderhax on your device (this is very fast)
16. Hold select on boot to enter the Luma3DS menu. If you get a black screen, [follow this troubleshooting guide](https://github.com/Plailect/Guide/wiki/Troubleshooting#ts_sys_a9lh).

##### Section III - Configuring Luma3DS

1. Use the A button and the D-Pad to turn on the following:    
 + "Autoboot SysNAND"
 + "Use SysNAND FIRM as default (A9LH-only)"
 + "Force A9LH detection"
 + "Show current NAND in System Settings"
 + "Show GBA boot screen in patched AGB_FIRM"
2. If you are using a New 3DS, you should *also* enable the following:
 + Toggle "New 3DS CPU" to "CLock+L2(x)" for improved game performance
2. Press Start to save and reboot

##### Section IV - Installing ShadowNAND

1. Hold L+Select on boot.
2. Press `SELECT`
3. Put your SD card in your computer and delete `luma\payloads\Select_ShadowNAND.bin` and the `homebrew\` folder
4. Put your SD card back into your 3DS

##### Section V - Copying RedNAND data to SysNAND

11. Reboot, then open HourGlass9 from arm9loaderhax by holding Start on boot
1. Go to "SysNAND Backup/Restore..."
2. Select "NAND Restore"
3. Confirm and restore from `emuNAND_original.bin`

##### Section VI - Removing RedNAND from your SD

2. Press Select on the main menu to eject your SD card
4. Delete `emuNAND_original.bin` from the root of your SD card
3. **Backup every file on your SD card to a folder on your computer, all files will be deleted in the next step**    
(if you followed Part 3 of this guide, you can delete the SD card backup from that - this will replace it)
0. Reinsert your SD card into your 3DS.
2. Hold Y on boot to launch EmuNAND9
4. Go to "SD Format Options", then "Format SD..."
5. Select the "Format SD Without EmuNAND" option
6. Press Select on the main menu to eject your SD card
9. Put your SD card in your computer, then copy all your files back into it

#####Section VI - Finalizing setup

1. Reinsert your SD card into your 3DS
2. From EmuNAND Manager Options, make a backup of SysNAND to sysNAND.bin
3. Press Select on the main menu to eject your SD card, then put it in your computer
4. Rename sysNAND.bin to sysNAND-A9LHAX.bin, sysNAND.bin.sha sysNAND-A9LHAX.bin.sha, and copy both to a safe location on your computer; this is a SysNAND backup containing arm9loaderhax 
5. Delete sysNAND-A9LHAX.bin and sysNAND-A9LHAX.bin.sha from your SD card
6. Reinsert your SD card into your 3DS then press Start to reboot
7. Update your CFW SysNAND to the latest version using system settings (if it is not already)
8. Open Health and Safety (which is now FBI)
9. Select "SD"
10. Navigate to hblauncher_loader.cia and press A to install
11. Navigate to lumaupdate.cia and press A to install
12. Exit with the home button
13. Launch the Homebrew Launcher from the home menu icon at least once to ensure the payload is functional
14. Reboot!

If everything has gone according to plan, arm9loaderhax will be installed to your device, your RedNAND will have been copied to your SysNAND, you will no longer need RedNAND, you will have a CIA installer, and you'll be able to launch the Homebrew Launcher from an icon on your home menu. Your device will now automatically launch into CFW SysNAND.

You will no longer be able to boot without the SD card in, that is normal. (With ShadowNAND, it will show a message. In the future, you can boot without the SD card)    
You will now boot a Custom Firmware based SysNAND by default.    
You can now hold Select on boot to launch the Luma3DS configuration menu.    
You can now hold Start on boot to launch HourGlass9, a full featured NAND tool.    
You can now hold Y on boot to launch EmuNAND9, a full featured RedNAND and SD management tool.    
You can now hold X on boot to launch Uncart, a tool for [converting a physical game cart](https://www.reddit.com/r/3dshacks/comments/40etaz/) to an installable file. (in the linked guide, replace Brahma with arm9loaderhax)      
You can remove any extra files from the root of the SD card that are not in the image.    

![SD Card](http://i.imgur.com/OxjXC1O.png)
