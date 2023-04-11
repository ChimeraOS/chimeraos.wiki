> :warning: **Warning**
>
> EmuDeck is not officially supported on ChimeraOS. EmuDeck may have assumptions about running on the Steam Deck.
> ChimeraOS highly recommends using our built-in emulation solution. It is much easier to use and setup, especially since there is no need to use Desktop mode. See the [Getting Started](https://github.com/ChimeraOS/chimeraos/wiki/Getting-Started) guide for more details.

## Install EmuDeck on ChimeraOS

:warning: The installation instructions on the EmuDeck website do not work on ChimeraOS. Please follow the instructions below.

### Switch to Desktop Mode and Unlock File System

You'll need to be in Desktop Mode to install EmuDeck. In order to install third party items, your file system will need to be unlocked.

1. Switch to Desktop Mode.
1. Open a terminal window using the Console application.
1. Unlock the file system with `sudo frzr-unlock `

### Ensure git is installed

You will need to ensure you have the git package installed. ChimeraOS versions > 40 will have git already installed. For older versions, you'll need to install it:

    pacman -S git

### Install EmuDeck

1. Open a terminal window using the Console application.
1. Paste the following into the Console (this must be done locally, not over SSH) window and hit enter: `curl -L https://raw.githubusercontent.com/dragoonDorise/EmuDeck/main/install.sh | bash`
1. Follow the instructions in the EmuDeck application/installer


## EmuDeck on ChimeraOS

Here are a few tips regarding running EmuDeck on ChimeraOS.

- EmuDeck will install its own RetroArch. In order for it to be used, you will need to disable ChimeraOS's provided RetroArch. You can do this by simply renaming the binary. `sudo mv /usr/bin/retroarch /usr/bin/retroarch-bak `
- Launching Steam ROM Manager from the Desktop menu does not work, launch Steam ROM Manager from the EmuDeck application as a workaround.