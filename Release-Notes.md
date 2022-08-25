# ChimeraOS 35 (Upcoming)

### Changelog
* Added Gnome desktop
* Worked around Steam disabling bluetooth by automatically enabling bluetooth in Steam's config file
* Fixed a bug in the Chimera app where the progress display for game installation/uninstallation could become stuck
* Aya Neo Air support
   * Fixed screen orientation in Big Picture Mode
* OneXPlayer Mini support
  * Fixed screen orientation in Gamepad/Deck UI
* Switch to pipewire for audio
* Improved wifi performance for some devices
* Removed many previously installed packages to free up space, including many emulators that were included as a convenience but were never officially supported - installing additional software can be done via the Chimera app or via the Gnome Software application from the desktop
* Fixed setting hostname and timezone via Gamepad/Deck UI


# ChimeraOS 34 (2022-08-09)

### Key components
* linux 5.18.14
* mesa 22.1.4
* nvidia 515.57
* chimera 0.14.11
* steamos-compositor-plus 1.10.1
* RetroArch 1.10.3

### Changelog
* re-enabled Proton for all non-Linux titles
* fixed games not launching when pre-configured to run with Proton
* fixed bluetooth service failing to start due to a missing directory
* fixed boot failure when ChimeraOS was installed to external drives
* fixed Steam VR crashing
* added HandyGCCS for improved handheld device controls support
* improved reliability of session switcher script
* fixed constant update notifications in gamepad UI
* fixed Chimera app password prompt not appearing in gamepad UI
* implemented collections for non-Steam shortcuts in gamepad UI
* added ChimeraOS Verified and Playable games to collections in gamepad UI
* implemented an initial Chimera app UI for formatting external drives

### Notes
* there are still reports of some bluetooth issues
* the Big Picture Mode session is now using the Steam Deck client, this means that
    * switching between gamepad/deck UI and BPM will be smoother and not require Steam client updates
    * problems relating to launching Proton and non-Steam games are fixed
    * games will use their Steam Deck specific code paths if they have one; in some cases this fixes games, in others it breaks them
    * Steam Input is now activated globally just as it is in gamepad/deck UI; if you encounter issues with a specific game you can disable Steam Input by navigating to the game and selecting "Manage Game" -> "Controller Options"