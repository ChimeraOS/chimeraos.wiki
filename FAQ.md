## What distro is gamerOS based on?
gamerOS is based on [Arch Linux](https://www.archlinux.org). However, it has a unique install and update mechanism called [frzr](https://github.com/gamer-os/frzr) and does not make use of Arch Linux's native package manager pacman.

gamerOS does not deal with packages, instead the entire system is provided as a single downloadable image that is extracted to disk as a read-only volume upon each update.

This allows automatic, safe, zero downtime updates that require no human interaction.

The Arch Linux base is only relevant to gamerOS developers. No Arch Linux knowledge is required to install and use gamerOS.

## How can I install and use additional software?
You can access the terminal and install additional software using flatpak. To use the software you need to add the software to Steam by selecting "Add Library Shortcut" from the Settings menu.

## How can I access the terminal?
Plug in a keyboard and press ctrl-alt-f3; the default username/password is gamer/gamer. To switch back to the UI, press ctrl-alt-f7.