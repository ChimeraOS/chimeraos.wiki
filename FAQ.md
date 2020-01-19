## What distro is GamerOS based on?
GamerOS is based on [Arch Linux](https://www.archlinux.org). However, this is only relevant to GamerOS developers and no Arch Linux knowledge is required to install or use GamerOS.

The key difference between Arch Linux and GamerOS is that GamerOS has a unique install and update mechanism called [frzr](https://github.com/gamer-os/frzr) and does not make use of Arch Linux's native package manager pacman.

In fact, GamerOS does not deal with packages at all. Instead, the entire system is provided as a single downloadable image that is extracted to disk as a read-only volume upon each update.

This allows safe, automatic, zero downtime updates that require no human interaction.

## How is GamerOS different than SteamOS?
 - installing GamerOS is much simpler
 - the GamerOS release model makes it easy to maintain and thus much more sustainable, all while providing up to date drivers and software
 - GamerOS is updated roughly once a month, although there is no set release schedule
 - GamerOS uses [steamos-compositor-plus](https://github.com/gamer-os/steamos-compositor-plus), an enhanced version of [steamos-compositor](https://github.com/ValveSoftware/steamos-compositor) with expanded game compatibility, compatibility with flatpak apps, and out of the box 4k resolution support
 - GamerOS includes [steam-tweaks](https://github.com/gamer-os/steam-tweaks) for improved out of the box compatibility with native and Proton based games, Steam grid image caching for offline mode, and bulk Steam shortcut management
 - GamerOS leverages [frzr](https://github.com/gamer-os/frzr) for safe, automatic, zero downtime updates
 - the GamerOS system files are read-only due to the nature of the update mechanism
 - GamerOS purposefully does not include a desktop because the goal is to replicate a console experience as well as to keep the system size down
 - GamerOS includes [steam-buddy](https://github.com/gamer-os/steam-buddy/blob/master/README.md) for remotely uploading ROMs and installing games from Flathub

## How can I install and use additional software?
You can use [Steam Buddy](https://github.com/gamer-os/steam-buddy/blob/master/README.md) or access the terminal and install additional software manually using flatpak.

You must create a shortcut yaml file which will allow you to specify a banner image, tags, and a specific launch command. See [Steam Tweaks](https://github.com/gamer-os/steam-tweaks/blob/master/README.md) for details.

Software installed through [Steam Buddy](https://github.com/gamer-os/steam-buddy/blob/master/README.md) will automatically appear in the Big Picture UI after a restart.

Keep in mind that most desktop applications will be difficult if not impossible to use with the SteamOS compositor. Only games or other similar software will work.

Adding shortcuts through the "Add Library Shortcut" from the Settings screen will not work if you have installed any games/shortcuts through [Steam Buddy](https://github.com/gamer-os/steam-buddy/blob/master/README.md) or have manually created a yaml shortcut file as these methods override any existing shortcuts.

## How can I access the terminal?
Plug in a keyboard and press ctrl-alt-f3; the default username/password is gamer/gamer. To switch back to the UI, press ctrl-alt-f7.

## How can I help test GamerOS?
If you want to help test, you can switch to the `test` channel. Be aware that this is a much less stable channel and things may break from time to time. Be prepared to have to re-install your system from scratch.

If you still want to participate, you can switch to the `test` channel like so:
1. [access the terminal](#how-can-i-access-the-terminal)
2. run the command `sudo frzr-deploy https://gamer-os.github.io/gamer-os/repos/test` to switch to the `test` channel and update the system (NOTE: there may not be an update if there is no test version currently available)
3. restart the system once the update is complete