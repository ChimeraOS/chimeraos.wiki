# ChimeraOS 37 (Upcoming)
* Chimera app will show a splashscreen when downloading game data instead of a black screen
* Fix steam restart functionality.
* Dropped some obsolete functionality from Chimera app since BPM is phasing out:
  - Virtual keyboard (better to use Steam's virtual keyboard)
  - Performance overlay/MangoHud toggle (Gamepad UI has built-in MangoHUD)
  - Steam overlay shortcut (not supported in Gamepad UI)
  - Compositor/window mode toggle (not applicable to Gamepad UI)
* Added locale support to the base system and generate some by default (English, Spanish, French, German, Italian, Portuguese, Japanese and Chinese)
* Change gnome-terminal for gnome-console

# ChimeraOS 36 (2022-11-11)
* Added Wii as a supported platform (only works with a real Wiimote)
* Added ability to select additional artwork on emulated games for Gamepad/Deck UI
* Fixed missing Text Editor shortcut in desktop mode
* Fixed artwork selection for emulated games
* Fixed additional artwork for Steam games not downloading or applying under certain conditions
* Fixed external monitor not working on Gamepad/Deck UI
* Non-Steam shortcuts marked as "hidden" no longer appear in Gamepad/Deck UI

# ChimeraOS 35 (2022-09-20)

* Added Gnome desktop accessible via Gamepad/Deck UI or from the command line with `chimera-session desktop`, not currently accessible from Big Picture Mode
* Worked around Steam disabling Bluetooth by automatically enabling Bluetooth in Steam's config file
* Fixed a bug in the Chimera app where the progress display for game installation/uninstallation could become stuck
* Worked around non-ASCII characters in Steam collection names causing failure to apply custom banner images
* Fixed Epic Games Store login and game installation
* Aya Neo Air support
  * Fixed screen orientation in Big Picture Mode
  * Fixed screen orientation in Gamepad/Deck UI
* OneXPlayer Mini AMD support
  * Fixed screen orientation in Gamepad/Deck UI
  * Added screen frequency change support
* Improved download speeds and connectivity for some WiFi modules
* Removed many previously installed packages to free up space, including many emulators that were included as a convenience but were never officially supported
  * NOTE: Installing additional software can be done via the Chimera app or via the Gnome Software application from the desktop
* Fixed setting hostname and timezone via Gamepad/Deck UI
* Fixed spurious removable media-related error messages
* Automatically detect Steam libraries on internal and external storage devices
* Added basic system update notification support for Gamepad/Deck UI - further improvements to come
* Added CPU microcode to boot parameters


# ChimeraOS 34 (2022-08-09)

* re-enabled Proton for all non-Linux titles
* fixed games not launching when pre-configured to run with Proton
* fixed Bluetooth service failing to start due to a missing directory
* fixed boot failure when ChimeraOS was installed on external drives
* fixed Steam VR crashing
* added HandyGCCS for improved handheld device controls support
* improved reliability of session switcher script
* fixed constant update notifications in Gamepad UI
* fixed Chimera app password prompt not appearing in gamepad UI
* implemented collections for non-Steam shortcuts in gamepad UI
* added ChimeraOS Verified and Playable games to collections in gamepad UI
* implemented an initial Chimera app UI for formatting external drives
* the Big Picture Mode session is now using the Steam Deck client, which means that
    * switching between gamepad/deck UI and BPM will be smoother and not require Steam client updates
    * problems relating to launching Proton and non-Steam games are fixed
    * games will use their Steam Deck specific code paths if they have one; in some cases this fixes games, in others it breaks them
    * Steam Input is now activated globally just as it is in gamepad/deck UI; if you encounter issues with a specific game you can disable Steam Input by navigating to the game and selecting "Manage Game" -> "Controller Options"