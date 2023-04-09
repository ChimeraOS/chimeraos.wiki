Here you can read the latest guide on how to Install ChimeraOS on the Aya Neo 2 (and similar devices)

This will get you to install Chimera OS v42 (latest unstable release, at this time) with TDP controls, and working sleep. Everything but the fingerprint reader works.

YES performance is better overall and it's a much better user experince than Windows. Instant

### **Required Hardware:**

1. USB-C Hub is required that allows you to connect a mouse and keyboard.
1. Optional but ideal: the hub has an ethernet port so you can hook up wired to your router for the install.
1. Recommended: HDMI out on the USB-C hub to make ur life infinitely easier
1. USB Key with at least 4-8GB (especially to use Macrium Reflect restore, that requires 4GB)

***

### **Part 1: Back up your windows install. // Skip to Part 2 if you don't care!**
1. Download Macrium Home Free
1. Install it
1. Launch, select all partitions and then click 'Image this disk..' under your Windows drive
1. Under Destination Select an output directory like a big HDD or network storage - you'll need it if you want to go back to Windows
> 1. If you have a fresh new Aya Neo 2, the backup is around 150gb. Not too bad but make sure you have sufficient space or this will fail.
1. Click Next, and then Select Template None, Until all the boxes at the bottom except "Full".
1. Don't worry about the numbers.
1. Hit Next, then click Finish, and then You'll get a window called "Backup Save Options"
> 1. Untick Save as backup blah blah blah
> 1. Only leave Run This Back Up now, and hit ok. It will start backing up
1. ALSO / RGB LAST CALL: Last time to set up your Joystick lighting preferences. This is already implemented, Fix is at the bottom, but still take your time.
1. Optional: Test your ethernet connection and make sure you have internet access with Wi-fi off

**Create a rescue media using Macrium to restore your windows install. Do it before you install Chimera.**
1. Open Macrium Reflect, insert USB key with more than 4GB
1. Select Other Tasks
1. Select Create Rescue Media
1. Select your USB Key
1. Click Build, you're done
1. Then you can boot from this rescue key and follow the prompts to restore the back up you made.


***

### **Part 2: Preparing ChimeraOS Installer // USB stick required**
1. Get a 8GB or larger USB stick, ideally it's USB-C
1. Clean format it / you won't be able to use it for anything else for a bit
1. Go to https://chimeraos.org/
1. Click Download
1. Download the image from there, the file will be called "ChimeraOS-20XX.XX.XX-x86-64.iso"
1. Download Balena Etcher Portable from https://www.balena.io/etcher#download-etcher
1. Insert your USB stick, run BelenaEtcher Portable
1. Flash the installer to USB!
> 1. Select Flash from file
> 1. Select your ChimeraOS installer image, called something like "ChimeraOS-20XX.XX.XX-x86-64.iso"
> 1. Select the USB key as the target
> 1. Select flash


***

### **Part 3: Installing ChimeraOS // Things go sideways, literally.**
1. Now with Part 1 and 2 complete, power off your device
1. Plug in your USB-c hub with keyboard + mouse
> 1. Optional: Plug in that screen or prepare to look at the installer sideways or have fun looking at things sideways
> 1. Optional: Plug in the ethernet device now and make sure you have a working connection
1. Plug in the usb-key directly to one of the ports on the AN2
1. Hold LC, Power and Volume Up until the screen lights up, let go of power, hold LC + volume up
1. NOTE: This will differ by Aya Neo console since not all of them have the LC button
1. You will get a wonky prompt asking you to select a boot device. Select your USB key
1. Once booting you'll get another prompt: "Install ChimeraOS" / "Reboot...etc"
1. Select Install, now things get weird
> 1. **Path 1:** No ethernet - If you don't have ethernet, you'll need to read the purple text that tells you what command to type in to set manually set up your Wifi. This is a pain in the ass.
1. Path 2: Ethernet: You'll get prompted to select lanuage and disk to install the OS on to the device labeled as NVME or SSD.
1. It will take approximately 15 minutes to install.
1. Once install has finished you'll go through the first time ChimeraOS/SteamDeck setup
1. The Aya Neo will reboot a few times. Note that the first 2-3 boots it takes 3-5 minutes to boot, however this goes away. Eventually a cold boot is 5 seconds or less.
1. Unplug the USB-key installer, you no longer need that.

Once the setup is complete you have a working ChimeraOS Aya Neo 2!

All the buttons and shortcuts work, except for the power options.

In order to enable ANY of the powersavings and battery control you need to follow this part of the guide, and things get tricky if you've never used Linux.


***

### **Part 4: Getting to the Console (Command Line Interface) to input commands**

1. Hit the menu button (or the AYA button on the right) to bring up the Left Blade menu
1. Scroll down to Power and the select Desktop Mode
1. After a 5-10 seconds Desktop Mode loads up for the first time.
> 1. It's pretty touch friendly, however a mouse will come in handy
1. The bottom bar has a 3x3 dot menu button on the right. Click on that
1. You will see a few Icons including one that looks like a blue gamepad, a Steam Icon and a Square folder
> 1. Clicking the Blue Game Icon takes you back to the Steam Deck Interface
> 1. Clicking the Steam icon opens up oldschool Steam in windowed mode
> 1. REMEMBER THE ABOVE, so you don't accidentally click the steam icon thinking it will take you back to the Steam Deck mode.
1. Select the only folder available, and inside click/tap on Console
1. This will bring up the Command Line Interface (welcome to the jungle)


***

### **Part 5: Enabling TDP controls // the long and complicated part**
1. Updating to V42 Unstable (necessary at this moment; will make ur life easier)
1. In Console type 'sudo frzr-deploy chimeraos/chimeraos:unstable' (no quotes)
1. It will ask you to enter your password, enter "gamer" as the password
> 1. WE'LL CHANGE THIS LATER
1. Follow the instructions on screen while stuff downloads, press Y if prompted and then the AN2 will reboot.
1. Once back in Steam Deck UI, go back to Desktop Mode, and re-open console
1. type in the following commands, sans quotes and enter the password as needed, press Y when prompted. Hit enter after each command.
> 1. Command 1: git clone https://github.com/ruineka/chimeraos-hack-tools.git
> 1. Command 2: cd chimeraos-hack-tools/hacks
> 1. Command 3: sudo ./chimeraos-enable-amdpstate.sh
> 1. Command 4: chimera-session gamepadui
> 1. It will boot you back to the Steam Deck UI
> 1. Reboot your device via the Left Blade menu -> Power -> Restart
> 1. After the device reboots, go back to Desktop Mode, back to the console.
1. At Console again type the following command
> 1. Command: cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver
> 1. The console should reply back: amd-pstate
> 1. CRITICAL GATE: If you got this response, then you're on the right track, if not, go back to the beginning of Part 5 and start fresh. You can't mess anything up at this point.

TDP control for Ryzen APUs is working in the background!

Now all we need to do is enable the menu that will let you control the power settings.

At this point, you could use the built in Chimera tool but I'm going to skip that to show you the best user experience. The built in Chimera TDP tool is not intuitive, it's clunky and it doesn't meld well with the Steam Deck OS. It's literally yet another overlay. It's... not great. So let's fix that.

***

### **Part 6: Installing DeckyLoader**

1. Press the small menu button (under the right Joystick, button w/ 2 lines) on your Aya Neo 2 to open up the Right Blade Menu
> 1. Here you'll see 3 lines of icons on the left-most part of the blade menu.
> 1. A Bell, two friends, a cog, a battery icon, and a question bubble
> 1. This is the stock menu settings.
> 1. Click on the Battery Icon; here you can set Framerate Limit, Disable Vsync, Turn on Half-rate Shading. There are also TDP options but these don't work - so let's fix that.
> 1. You can also enable FSR here.
> 1. Learn this part of the menu! You'll be back here soon.
1. Go to Desktop Mode, Open Console yet again
1. Type the following (no quotes): 'curl -L https://github.com/SteamDeckHomebrew/decky-installer/releases/latest/download/install_release.sh | sh'
1. Hit enter, type your password or type Y (yes) if prompted. It will install DeckyLoader
1. With DeckyLoader now installed, type 'reboot' in console and hit enter.
1. Once back at the Steam Deck menu, use the left-blade power menu to reboot your device.
**1. CRITICAL GATE:** Once back in Steam Deck UI you can now tap the menu button again to open the right blade menu. You should now see a new icon at the bottom - it looks like a power plug!
> **1. If you don't see this, you need to start from the top at Step 6.**
1. DeckyLoader has a shop icon and a cog icon at the top. The Shop lets you install a bunch of cool plugins you can launch from that menu. Check those out at your leisure.
1. Here is where we will soon see the Ryzen TDP controls.
1. Click the Cog Icon at the top right to access the DeckyLoader settings
1. In the Settings for Decky, set Decky Update Channel to Stable, Set the Plugin Store Channel to Testing
1. Make sure Developer Mode is off
1. On to the final step!

***

### **Part 7: Installing PowerControl for Aya Neo 2 / Geek // Last call, almost done!**

1. Go back to Desktop Mode, Open Console again
1. Type the following commands, press Y when prompted, no quotes:
> 1. Command 1: curl -OL https://github.com/oliverchang/PowerControl/releases/download/v0.0.3/PowerControl.tar.gz
> 1. Command 2: sudo su
> 1. Hit enter, then enter the password 'gamer' if prompted
> 1. Command 3: tar -xvzf PowerControl.tar.gz -C homebrew/plugins/
> 1. CRITICAL GATE: You should see a long list of files being extract
> 1. If you don't or have an error type "rm -r PowerControl.tar.gz" and hit enter
> 1. Then Go to The start of Step 7 and make sure that in command 1 above has ZERO typos.
> 1. If successful, we're good to go!
> 1. Type: "shutdown -r -t 0"
> 1. Wait 1 minute and your device will reboot fully
1. Once back in the Steam Deck UI, press the small menu button (under the right Joystick) to open the Right Blade menu
> 1. You'll now see the ElectricPlug Icon at the bottom for DeckyLoader, click on it
> 1. You'll now see "PowerControl" in there! Success
> 1. Tap on it, and now you can change CPU boost, SMT, Core Count, Thermal Power in watts and GPU frequency.
> 1. Fan Speed is disabled for now.
1. Unplug your spaghetti of USB peripherals, and hdmi/ethernet and go install games and have fun.


***

---------------- T W E A K S  &  F I X E S ---------------- 

A few tweaks are needed to get the best experience out of the AN2 running ChimeraOS.

**1. Change the default password. DO IT, it's pretty unsafe as it is.**
> 1. Desktop Mode -> Settings -> Users -> Change the password in there.
> 1. Don't fuss with changing your username as it's not something that actually fully works.

**1. OpenGamePadUI: it's an open source replacement for the Deck UI.** For now avoid it, it's buggy and not very cohesive but I'm sure it'll be polished soon enough. People will recommend it though and if you want to try it, do this
> 1. Open Console
> 1. Type 'chimera-session opengamepadui', hit enter
> 1. Type 'reboot'
1. If you dislike it or wish to go back to regular steam deck, plug in a keyboard, press CTRL-ALT-F3
> 1. It opens a wonky terminal
> 1. Type 'chimera-session gamepadui', hit enter
> 1. Type 'reboot' if you can, if not just wait it out.

**1. Max volume is low: This is a bug; but I'm not sure it'll get fixed; so fix it yourself.**
> 1. Go to Desktop Mode
> 1. Launch the Software Center, search for PulseAudio, Install
> 1. Launch Pulse Audio from the App Menu
> 1. Volume Control window opens
> 1. Go to the Tab Output Device
> 1. Scroll to Family 17h/19h HD Audio Controller, set volume at 153%
> > 1. Make sure the lock button is clicked, but make sure the check mark is not clicked
> > 1. The check mark looks light grey when unclicked.
> 1. Scroll back up to Echo Cancel Sink and click the Lock + the Check mark
> 1. Test. Use the volume buttons and see that now your deck sounds louder, the volume goes from 0 to 100% but the baseline volume of the speakers are at 153% max.
1. Close, go back to Deck UI mode.
1. (Sometimes it might get busted again if you play with the audio settings, so now you know how to fix it

**1. Joystick RGB LEDs:** Now this is fixed and you can somewhat toggle the lights on and off. It's a work in progress, so this tweak is optional.
> 1. Open Desktop Mode -> Console and type "sudo pacman -Sy ayaled"
> 1. Enter your password (or the default password), hit Y to any prompt
> 1. Then launch by typing ayaled in console and use the [documentation](https://github.com/Maccraft123/ayaled) here how mess with the lighting.
