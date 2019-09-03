## What distro is gamerOS based on?
gamerOS is based on [Arch Linux](https://www.archlinux.org). However, this is only relevant to gamerOS developers and no Arch Linux kmowledge is required to install or use gamerOS.

The key difference between Arch Linux and gamerOS is that gamerOS has a unique install and update mechanism called [frzr](https://github.com/gamer-os/frzr) and does not make use of Arch Linux's native package manager pacman. In a sense this makes gamerOS an independent distro.

gamerOS does not deal with packages, instead the entire system is provided as a single downloadable image that is extracted to disk as a read-only volume upon each update.

This allows automatic, safe, zero downtime updates that require no human interaction.

## How can I install and use additional software?
You can access the terminal and install additional software using flatpak. To use the software you need to add the software to Steam by selecting "Add Library Shortcut" from the Settings menu.

## How can I access the terminal?
Plug in a keyboard and press ctrl-alt-f3; the default username/password is gamer/gamer. To switch back to the UI, press ctrl-alt-f7.