ShadowNAND is a CFW in your NAND. It will be installed like A9LH, and will simply work without SD. It can be used with any **CFW** to boot your device without SD card. The best CFW to use with this is SaltFW. SaltFW and ShadowNAND was created by @RShadowhand. This will, however, make you lose permission to use CakesFW, Gateway and DSTWO +. This will also make you lose permission to chainload payloads on boot. Your options currently for this is:

* Boot without SD card
* Luma3DS
* ReiNAND
* SaltFW

What you don't get to chainload is: 

* HourGlass9
* uncart
* EmuNAND9

(they still work thought.) Luma3DS is the harder one of the three but it's worth it.

##What you need

* The latest version of [ShadowNAND Installer](https://github.com/RShadowhand/ShadowNAND_Installer/releases/latest)
* The latest version of [ShadowNAND](https://github.com/RShadowhand/ShadowNAND/releases/latest)
* [Other required files](https://mega.co.nz/#!RwUDVL5T!65gKJHAAVFk3R0jCA7zRFC5q5QTsL5CLoRUoqhET-WI)
* Luma: [Luma Updater configuration file](https://gist.github.com/maorninja/c610f8b54d4eb589f554cfeb68bcf8a6) 

##Instructions

<h5>Section I - Luma Config</h5>

**If you don't want to do this, just download this: https://gbatemp.net/attachments/boot-zip.53757/**

1. Go to [this](http://luma3ds.ericchu.net/)
2. Put in the link sdmc:/homebrew/boot.bin

<h5>Section II - ShadowNAND install</h5>

1. Put ShadowNAND files and other required files to `SD:\homebrew\a9lh\`
2. Luma3DS: Put boot.bin to `SD:\homebrew\` and `lumaupdater.cfg` into the root
3. Rename `ShadowNAND_Installer.bin` to `arm9loaderhax.bin` and put it in `SD:\`
4. Put your SD card into your 3DS and Boot your 3DS
5. Press Select
6. Profit