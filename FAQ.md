## What distro is gamerOS based on?
gamerOS is based on [Arch Linux](https://www.archlinux.org). However, gamerOS has a unique install and update mechanism called [frzr](https://github.com/gamer-os/frzr) and does not make use of Arch Linux's native package manager pacman.

gamerOS updates work similarly to Fedora Silverblue or ChromeOS. An entirely new system is downloaded to an isolated location. Upon reboot, the new system is launched and the old system is removed. A consequence of this is that the installed system must be read-only, however, this allows updating gamerOS safely and automatically without any human interaction.

## How can I install and use additional software?
You can access the terminal and install additional software using flatpak. To use the software you need to add the software to Steam by selecting "Add Library Shortcut" from the Settings menu.

## How can I access the terminal?
Plug in a keyboard and press ctrl-alt-f3; the default username/password is gamer/gamer. To switch back to the UI, press ctrl-alt-f7.