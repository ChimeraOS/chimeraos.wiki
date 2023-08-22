There are a number of help documents and tutorials out there to make the 7th Heaven and Reunion mods work with SteamOS and Linux. However, because ChimeraOS defaults to Wayland for the desktop mode, a couple extra steps are required. These installers plain don't work under this GNOME Wayland session, so to run them, do the following:

1. Switch to the Xorg desktop session by using the command `chimera-session desktop-xorg` on a local terminal or over SSH
2. Now you can run whichever tutorial you prefer to get your mod package installed and set up
3. When finished, to get back to normal, run `chimera-session gamepadui` (the default) or `chimera-session gamepadui-with-qam` (custom quick access menu) depending on your personal preference.