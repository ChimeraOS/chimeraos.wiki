# Zero downtime updates

With ChimeraOS there is no need to wait at frustrating OS update screens. Simply accept the new update in the SteamUI when you are ready and continue playing. While updating, a new version of the operating system is installed while the current version continues to operate uninterrupted. Once you reboot your system the new version of the operating system will be activated and the old version will be deleted. Thanks to this system, there is also a much lower risk of an update going wrong compared to traditional operating systems, and the entire process can be done without a keyboard and mouse. 

The ChimeraOS update system is called `frzr`, which deploys pre-built btrfs snapshots. This essentially hijacks the btrfs backup system to enable seamless deployments of new system images. These images are pre-tested and bug-fixed by the development team, ensuring fewer bugs reach our users than traditional update methods.

Because of this system, `pacman` is disabled by default. It is available for advanced users and developers if needed, but it is not recommended for general use and any changes you make will be replaced by the next update.

For a full technical overview of this system, see the [frzr](https://github.com/ChimeraOS/frzr) repository.


# Game fixes

ChimeraOS strives to make as many games as possible playable out of the box for a comfortable console-like experience.

To that end, ChimeraOS includes an automated system that applies various fixes and improvements to games.
These fixes range from setting the best Proton version, adding launch options to work around issues, or even applying patches to game files to enable higher resolutions or automatically enabling controller support.

After installing ChimeraOS on your PC, you will have a console-like device compatible with the largest game library in history.



# Game artwork

There are many older Steam games with artwork that was not updated for the new Steam interface.
ChimeraOS will download any missing artwork and automatically apply it to Steam, making your library look beautiful. 

This is a work in progress and game artwork is not downloaded for all games yet. If you notice a game with missing artwork, please let us know!


# GE Proton

GE Proton is a community version of Proton with bleeding-edge features and enhanced game support.
GE Proton is not included in Steam out of the box, but ChimeraOS makes it completely seamless: just select GE Proton from the list of compatibility options in Steam, just like regular Proton. You can learn more about how this works by [reading our article on this topic](https://github.com/ChimeraOS/chimeraos/wiki/Articles#how-the-seamless-ge-proton-support-works-in-chimeraos).

Also, thanks to our automatic game fixes feature, games that we know require GE Proton to work will automatically download and use it when the game is launched.

# Remote control

ChimeraOS includes the Chimera web app which, among other features, allows you to control your system from another computer or even your phone.

You can install or uninstall non-Steam games, change the volume, control some emulator functionality, and even power off your system.

# Emulation support

ChimeraOS supports many retro game platforms through RetroArch. You can play 1000s of retro games spanning the Atari 2600 to the GameCube, all out of the box (barring BIOS file requirements).

Games can be uploaded to your ChimeraOS system through the Chimera web app and are automatically added to the Steam interface for a super easy experience.


# Non-Steam store support

ChimeraOS is built around Steam and Steam games, but our goal is to make as many games as possible playable out of the box.
To further that goal, ChimeraOS supports third-party PC game stores where possible.

Currently, games and apps from GOG, Epic Game Store, and Flathub can all be installed via the included Chimera web app.