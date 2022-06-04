
## What is ChimeraOS?

ChimeraOS is a Linux-based PC operating system designed for a game console experience.

It runs Steam Big Picture Mode, allowing you to play most of your Steam library, but also allows you to install and play many non-Steam games through the built-in Chimera web app. There is also the option of running the new [Steam Deck UI](#how-can-i-access-the-new-steam-deck-ui-or-the-desktop). 

## What distro is ChimeraOS based on?

ChimeraOS is based on [Arch Linux](https://www.archlinux.org). However, this is only relevant to ChimeraOS developers and no Arch Linux knowledge is required to install or use ChimeraOS.

The key difference between Arch Linux and ChimeraOS is that ChimeraOS has a unique install and update mechanism called [frzr](https://github.com/ChimeraOS/frzr) and does not make use of Arch Linux's native package manager pacman.

In fact, ChimeraOS does not deal with packages at all. Instead, the entire system is provided as a single downloadable image that is extracted to disk as a read-only volume upon each update.

This allows safe, automatic, zero downtime updates that require no human interaction.

## How is ChimeraOS different than SteamOS?

 - installing ChimeraOS is much simpler and faster
 - the ChimeraOS release model makes it easy to maintain and thus much more sustainable, all while providing up to date drivers and software
 - ChimeraOS is updated roughly once a month, although there is no set release schedule
 - ChimeraOS uses [steamos-compositor-plus](https://github.com/ChimeraOS/steamos-compositor-plus), an enhanced version of [steamos-compositor](https://github.com/ValveSoftware/steamos-compositor) with expanded game compatibility, compatibility with flatpak apps, and out of the box 4k resolution support
 - ChimeraOS includes [steam-tweaks](https://github.com/ChimeraOS/steam-tweaks) for improved out of the box compatibility with native and Proton based games and bulk Steam shortcut management
 - ChimeraOS leverages [frzr](https://github.com/ChimeraOS/frzr) for safe, automatic, zero downtime updates
 - the ChimeraOS system files are read-only due to the nature of the update mechanism
 - ChimeraOS purposefully does not include a desktop because the goal is to replicate a console experience as well as to keep the system size down
 - ChimeraOS includes [Chimera](https://github.com/ChimeraOS/chimera/blob/master/README.md) for remotely uploading ROMs and installing games from Flathub, Epic Games Store, and GOG

## Is ChimeraOS for me?

The main goal of ChimeraOS is to provide an out of the box console gaming experience that is usable by anyone, even those with no Linux experience.

ChimeraOS is for you if:
- you want a zero maintenance console gaming experience on PC hardware
- you are willing to sacrifice some game compatibility and customizability

## How can I dual boot with other operating systems?

ChimeraOS does not support dual booting with other operating systems on the same drive.

If you install ChimeraOS on a separate drive, you can dual boot with other operating systems by using your BIOS to select a boot drive.

In order to achieve true automatic updates, ChimeraOS uses a unique update system called `frzr` that requires full control of the boot loader. On every update, ChimeraOS downloads an entirely new version of itself to disk and rewrites the boot loader configuration to point to the newly downloaded system. This precludes using the same boot loader with multiple operating systems.

You can technically dual boot with ChimeraOS on the same drive, but only with other operating systems that support `frzr`. However, there are currently no such operating systems in existence.

ChimeraOS also has a specific boot loader configuration for a clean boot experience. ChimeraOS is meant to be a similar experience to a game console operating system and can be thought of as firmware. Support for dual booting is incompatible with the goal of a streamlined, easy to use, gamepad operated couch gaming operating system.

## How can I install and use additional software?

You can use [Chimera](https://github.com/ChimeraOS/chimera/blob/master/README.md) or access the terminal and install additional software manually using flatpak.

You must create a shortcut yaml file which will allow you to specify a banner image, tags, and a specific launch command. See [Steam Tweaks](https://github.com/ChimeraOS/steam-tweaks/blob/master/README.md) for details.

Software installed through [Chimera](https://github.com/ChimeraOS/chimera/blob/master/README.md) will automatically appear in the Big Picture UI after a restart.

Keep in mind that most desktop applications will be difficult if not impossible to use with the SteamOS compositor. Only games or other similar software will work.

Adding shortcuts through the "Add Library Shortcut" from the Settings screen will not work if you have installed any games/shortcuts through [Chimera](https://github.com/ChimeraOS/chimera/blob/master/README.md) or have manually created a YAML shortcut file as these methods override any existing shortcuts.

## How can I access the Chimera app?

The Chimera app can be accessed from a web browser on another device by navigating to chimeraos.local or the IP address of your ChimeraOS machine. You can obtain the IP address of your ChimeraOS machine by navigating to Settings->Network in the Steam Big Picture interface. 

## Where are the installation files from games installed via the Chimera app?

### Where to find GOG install files

These files are located under `${HOME}/.local/share/chimera/content/gog`. The game will be inside a numerical ID that corresponds to the title seen at [GOGDB.org](https://gogdb.org), as well as in the Chimera app page for the installed game.

## How can I set up and run VR games?

You will need a compatible VR headset (HTC Vive or Valve Index).

For the initial setup you will also need:
 - a mouse and keyboard
 - a second device with a browser (computer or phone)

Setup instructions:
1. start ChimeraOS
2. connect a mouse and keyboard
3. navigate to the Steam store
4. search for and install "SteamVR"
5. select the SteamVR tool and in the menus under "Manage Tool" choose "Select Beta...", select "SteamVR Beta Update" and click "OK" without entering a passcode
6. log into Steam Buddy from a browser on another device (the address is `ChimeraOS.local` or the IP address of your ChimeraOS machine)
7. in Steam Buddy, tap/click on the cog icon and select "Toggle Compositor"
8. plug in your headset and turn on your lighthouses but DO NOT turn on your controllers yet
9. launch SteamVR
10. click "Yes" on the prompt that pops up
11. follow the instructions to setup VR
12. once setup is complete select "Quit" from the SteamVR menu
13. exiting from SteamVR may not work correctly, so tap/click on the cog icon in Steam Buddy and select "Restart Steam" to restart Steam and force exit SteamVR; sometimes not even this is enough to kill VR and you may have to restart the system
14. download and start a VR game

Limitations:
 - starting SteamVR manually looks ugly and does not work well with the SteamOS compositor, I recommend starting a VR game directly from Big Picture mode, then switching games within the VR menu
 - turning on your controllers will automatically start SteamVR; I recommend turning on the controllers only AFTER you have first launched a VR game
 - once you start a VR game, SteamVR starts in the background and blocks the Big Picture UI
 - exiting SteamVR from the SteamVR menu doesn't work (this appears to be a bug in SteamVR)
 - SteamVR seems to randomly change the audio output on startup to use the VR headset and sometimes the output remains on the TV/monitor; the only current workaround is to ssh into your ChimeraOS machine and use the included ponymix or pulsemixer command-line tools to change audio output to your desired device

The end result is that currently, once you start a VR game, you have to physically turn off/restart or ssh into your computer and turn it off before you can go back to Big Picture and non-VR games.

## What emulated console platforms does the Chimera app support?

    32X *
    3DO *
    Arcade
    Atari 2600
    Dreamcast
    Game Boy
    Game Boy Advance
    Game Boy Color
    GameCube
    Game Gear
    Genesis/Mega Drive
    Jaguar
    Master System
    Neo Geo *
    Nintendo
    Nintendo 64
    PlayStation *
    PlayStation 2
    PlayStation Portable
    Saturn *
    Sega/Mega CD *
    Super Nintendo
    TurboGrafx-16/PC Engine

* requires BIOS file to function

## What third party stores does the Chimera app support?

- Epic Games Store
- Flathub
- GOG

## Why doesn't ChimeraOS/Chimera support Origin/Battle.net/Ubisoft Connect?

These stores are not compatible with a game console experience and are thus not supported and likely never will be.

Only stores that allow running and installing games without having to use desktop client software can be used with ChimeraOS/Chimera. 

## How do I install non-Steam games?

Non-Steam games can be installed from the Library page of the Chimera app.

## Why don't games added through the Chimera app show up in Steam?

Steam must be restarted to pick up the new games. You can do that through the Actions page in the Chimera app or by restarting the computer. 

## How can I access the terminal from ChimeraOS?

Plug in a keyboard and press ctrl-alt-f3; the default username/password is gamer/gamer. To switch back to the UI, press ctrl-alt-f7.

## How do I connect via SSH?

### Windows/Mac/Linux

To connect to ChimeraOS via SSH:

1. Open up the terminal (Use Powershell on Windows) application on the host you want to use to connect. 
2. If you have not generated a public SSH key before this, you can do so with the below command. Using a password is optional.
   ```
   ssh-keygen
   ```
3. Now, display the key by using the path from the above command, typically:
   ```
   cat ~/.ssh/id_rsa.pub
   ```
4. Next, go to http://chimeraos.local and after logging in (pw on TV or your password), go to system and paste this output in, click save.
5. On the terminal application you used, connect with 
   ```
   ssh gamer@chimeraos.local
   ```

### Android

#### JuiceSSH

1. Create an identity with the following:
    1. Nickname: gamer
    1. Username: gamer
    1. Password: "gamer" (no quotes, this is the default password)
    1. Private key: Click set, then OK.
    1. Click "Generate snippet" and click the checkmark to save the entire identity.
    1. Press and hold on the name of the identity back on the list of them and choose "Export public key".
2. Next, go to http://chimeraos.local and after logging in (pw on TV or your password), go to system and paste this output in, click save.
1. Back in JuiceSSH, create a connection with the following:
    1. Nickname: anything (e.g. ChimeraOS)
    1. Type: SSH
    1. Address: chimeraos.local
    1. Identity: chooser the gamer identity

You should now be able to connect via JuiceSSH on Android.


## I have more than one hard drive or solid state disk, how can I use that for steam games?

Adding additional steam libraries can be done through some simple commands in a TTY. You can access a TTY either by pressing ```ctrl+alt+f2``` or by setting up SSH as specified above.

### Supported media types.

- sdX devices: Traditional SATA and USB portable drives.
- mmcblkX devices: SD/microSD cards.
- nmveXnY devices: NVME drives that plug into an M.2 slot on the motherboard or PCI-E slot.

Additionally, only EXT4 filesystem partitions are currently supported.

### Identify available drives.

use ```lsblk``` to identify all drives on the system, their sizes, and mount points.
```
[gamer@chimeraos media]$ lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    1  57.8G  0 disk 
├─sda1        8:1    1 707.1M  0 part 
├─sda2        8:2    1   195M  0 part 
└─sda3        8:3    1   300K  0 part 
sdb           8:16   0   3.6T  0 disk 
├─sdb1        8:17   0   242M  0 part 
├─sdb2        8:18   0  22.1G  0 part 
└─sdb3        8:19   0   3.6T  0 part 
nvme0n1     259:0    0 953.9G  0 disk 
├─nvme0n1p1 259:1    0   511M  0 part /boot
└─nvme0n1p2 259:2    0 953.4G  0 part /var
                                      /home
                                      /frzr_root
                                      /
```
In this case there is a 64GB USB Flash drive (sda) and a 4TB USB hard drive (sdb), each with three partitions, that are not mounted. There is also an NVME device (nvme0n1) that is used as the ChimeraOS install drive. Only sda or sdb are available for use as removable libraries.

### Formatting an entire drive.

Once a device has been identified, run the following command: ```sudo /usr/lib/media-support/format-media.sh sda```
This will format the entire sda drive as EXT4, mount it, and initialize it as a steam library.

### Adding a single partition

If you have an existing EXT partition you wish to add as a steam library, or a drive you initialized on another ChimeraOS install that you would like to move over, that is also possible. Using our previous example, partition sda3 has 3.6TB of free space we can use as a library without affecting the other partitions.
```/usr/lib/media-support/init-media.sh sdb3```
This will mount the partition and initialize it as a steam library
- Note: If you wish to use an existing library the ```steamapps``` folder but be at the root level of the partition you wish to use.

## Why is the Steam Deck UI not default in ChimeraOS?

ChimeraOS has support for a broad range of devices and manufacturers. To ensure continued stability, we only release new features when we are able to support them across as many devices as possible. While it can technically launch with the old SteamOS Compositor, the new Steam Deck UI is only fully supported with the gamescope compositor. Currently only AMD hardware is able to fully leverage gamescope without limitations. Intel has some support, but it is on a case by case basis. Nvidia is missing some required features in their Linux driver to enable the use of gamescope at all. Additionally, gamescope and the Steam Deck UI are still undergoing frequent development changes that can and have broken functionality for some devices. Only once all major hardware vendors are able to support gamescope and development is stable will ChimeraOS be able to support setting the Steam Deck UI as default.

## How can I access the new Steam Deck UI or the desktop?

ChimeraOS comes with a session switching script that allows for simple transitions to the different interfaces. Switching interfaces will persist until you run the chimera-session script again. 

To access the new Steam Deck UI it is recommended that you have an AMD GPU or APU. Intel has some limitations and only works on some hardware, while Nvidia is not currently supported at all. Run ```chimera-session gamepadui``` from a terminal to switch. 

ChimeraOS is meant to replicate a game console experience and therefore does not have a full traditional desktop included. However, there is a limited esktop session included that enables some simple tasks. Run ```chimera-session desktop``` from a terminal.

To return to the original big picture mode run ```chimera-session bigpicture``` from a terminal.

## How can I help test ChimeraOS?

Please see our [contributing page](https://github.com/ChimeraOS/chimeraos/wiki/Development#contributing) for more details.

## I'm having some trouble, how can I get help?

See our [Troubleshooting Guide](https://github.com/ChimeraOS/chimeraos/wiki/ChimeraOS-Troubleshooting) or join our [Discord help channel]( https://discord.gg/e3Crvnew)