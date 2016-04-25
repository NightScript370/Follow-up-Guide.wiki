Welcome to the 3DS homebrew Guide wiki!

Read all of the introductory pages before proceeding.

Before beginning the guide, you must know the risks of 3DS hacking: EVERY time you modify your system, there is always the potential for an UNRECOVERABLE brick. They're rare, but still a possibility so make sure you follow ALL directions EXACTLY.

This guide is designed to help a user take a completely unmodified 3DS from full stock firmware to arm9loaderhax powered custom firmware (which allows almost full control of the device for things such as installing software to the home menu). Arm9loaderhax is recommended but optional.

There has been some confusion among users about what devices they own and their names. A New 3DS (XL) has a 2nd (tiny) circle pad and has the ZL and ZR buttons. It was launched in 2015. The 2DS has 1 speaker and no 3D. If you are still confused, click this link for more information

This guide will work on New 3DS, Old 3DS, and 2DS in the EUR, JAP, or USA regions on firmware 10.7.0 or below.

This guide uses arm9loaderhax, the newest and best method of Custom Firmware that gives us nearly full control of the system only milliseconds into boot, which is similar to the effect of BootMii for the Wii. The benefits of this are numerous, and as such it is recommended to use this guide over any other that relies on outdated software (such as menuhax or rxTools). (We use rxTools in the 9.2.0 update guide because nothing else supports very old software versions.)

This guide will take you through the steps of getting an entrypoint into the HomeBrew Launcher, downgrading to 9.2.0 to re-enable ARM9-kernel exploits that were blocked, downgrading to version 2.1.0 to get the console-unique OTP, restoring back to 9.2.0, and finally installing arm9loaderhax + CakesFW / Luma3DS for permanent homebrew on SysNAND and true custom firmware.

If everything goes according to plan, you will lose no data and end up with everything that you started with (games, NNID, saves, etc will be preserved).

The China, Korea, and Taiwan regions shipped with version 4.X which is after the OTP lockout, and as such cannot downgrade far enough to get their OTP or use arm9loaderhax.

A large part of this guide is lengthy NAND dumps and downgrades, so the entire process can take several hours thanks to the 3DS's slow processor.

C, K, and T regions may be able to switch to U, E, or J temporarily but that is outside of the scope of this guide.

This guide was written by Plailect with the process refined and software developed by the fine folks over at #Cakey on Freenode. It was rewritten by maorninja. See the credits page for the full credits, this guide would not exist without them.