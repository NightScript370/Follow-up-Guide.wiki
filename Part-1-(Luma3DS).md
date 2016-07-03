The final step of this guide is to install arm9loaderhax and setup Luma3DS to run just milliseconds into the boot. This is accomplished by using SafeA9LHInstaller by [AuroraWright](http://gbatemp.net/members/46970/).

This will install [Delebile's Fork](https://github.com/delebile/arm9loaderhax) of arm9loaderhax.

**If you followed an old version of this guide that did not include Updated SysNAND and want to switch to Updated SysNAND + Luma3DS, just do this entire Part, but skip "Section II - Installing arm9loaderhax"**

**If you currently have Updated SysNAND + Cakes/ReiNAND/SaltFW and want to switch to Updated SysNAND + Luma3DS, just follow "Preparatory work."**

**If you currently have EmuNAND + Gateway/DSTWO+ and want to switch to Updated SysNAND + Luma3DS, follow "Preparatory work," "Copy RedNAND to SysNAND," "Removing RedNAND," and "[Convert .3ds to .cia](https://github.com/maorninja/Guide/wiki/Convert-.3ds-to-.cia)."** Guide's for "copy EmuNAND to SysNAND" and "Removing EmuNAND" can be found on [Plailect's Guide](https://github.com/Plailect/Guide/wiki/Part-5-(arm9loaderhax))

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

#### What you need

* The latest release of [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases)
* The latest release of [HourGlass9](https://github.com/d0k3/Hourglass9/releases/)
* The latest release of [HBLauncher_loader](https://github.com/yellows8/hblauncher_loader/releases)
* The latest release of [Luma Updater](https://github.com/Hamcha/lumaupdate/releases)
* The latest release of [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
* The latest release of [Uncart for arm9loaderhax](https://github.com/AuroraWright/uncart/releases) 

#### Instructions

##### Section I - Preparatory work

2. Delete the `Decrypt9` folder from the root of your SD card if you have one
4. **Copy your console specific `OTP.bin` (the one you got in Part 4) to the `/a9lh/` folder on the root of your SD card**
1. Copy `SafeA9LHInstaller.dat` and merge the `3ds` folder from the SafeA9LHInstaller zip to the root of your SD card 
3. Copy `hblauncher_loader.cia` from the `hblauncher_loader` zip to the root of your SD card
1. Copy `arm9loaderhax.bin` and the `luma` folder from the Luma3DS zip to the root of your SD card
7. Copy `HourGlass9.bin` from the HourGlass9 zip to the `/luma/payloads/` folder on your SD card and rename `HourGlass9.bin` to `Start_Hour9.bin`  
7. Copy `EmuNAND9.bin` from the EmuNAND9 zip to the `/luma/payloads/` folder on your SD card and rename `EmuNAND9.bin` to `y_EmuN9.bin` 
7. Copy `arm9loaderhax.bin` from the Uncart zip to the `/luma/payloads/` folder on your SD card and rename `arm9loaderhax.bin` to `x_Uncart.bin` 
1. Copy the contents of `slotkey_input.zip` to the root of your SD card
2. Copy your `emuNAND_original.bin` backups from Section I to the root of your SD card

##### Section II - Configuring Luma3DS

1. Use the A button and the D-Pad to turn on the following:    
 + "Autoboot SysNAND"
 + "Use SysNAND FIRM as default (A9LH-only)"
 + "Force A9LH detection"
 + "Show current NAND in System Settings"
 + "Show GBA boot screen in patched AGB_FIRM"
2. If you are using a New 3DS, you should *also* enable the following:
 + Toggle "New 3DS CPU" to "CLock+L2(x)" for improved game performance
2. Press Start to save and reboot

#####Section V - Finalizing setup

7. Update your CFW SysNAND to the latest version using system settings (if it is not already)
8. Open Health and Safety (which is now FBI)
9. Select "SD"
11. Navigate to lumaupdate.cia and press A to install
12. Exit with the home button
14. Reboot!
  
You will now boot a Custom Firmware based SysNAND by default.    
You can now hold Select on boot to launch the Luma3DS configuration menu.    
You can now hold Start on boot to launch HourGlass9, a full featured NAND tool.    
You can now hold Y on boot to launch EmuNAND9, a full featured RedNAND and SD management tool.    
You can now hold X on boot to launch Uncart, a tool for [converting a physical game cart](https://www.reddit.com/r/3dshacks/comments/40etaz/) to an installable file. (in the linked guide, replace Brahma with arm9loaderhax)      
You can remove any extra files from the root of the SD card that are not in the image.    

![SD Card](http://i.imgur.com/OxjXC1O.png)