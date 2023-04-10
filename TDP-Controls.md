> :warning: **Warning**
>
> TDP controls for ChimeraOS are still in development. The solution described below is not officially supported, not really recommended, and may not work on your device. It is documented here only because this comes up a lot.

For handheld devices, it can be useful to adjust the amount of power used by the system to help preserve the battery.
The TDP controls built into the Steam client are hard coded by Valve for the Steam Deck and thus cannot be used on other devices.

For now, the best option is to use Decky Loader and the PowerControl plugin. Installation instructions are detailed below.

If you're on V41 and below, you'll need to make sure your boot file is updated

### Updating the Frzr Boot file with an automated script for **AMD devices ONLY**
1. Go to Desktop Mode, and Open console
1. type in the following commands, sans quotes and enter the password as needed, press Y when prompted. Hit enter after each command.
> 1. Command 1: git clone https://github.com/ruineka/chimeraos-hack-tools.git
> 1. Command 2: cd chimeraos-hack-tools/hacks
> 1. Command 3: sudo ./chimeraos-enable-amdpstate.sh
> 1. Type: "shutdown -r -t 0"
> 1. Wait 1 minute and your device will reboot fully

After the device reboots, go back to Desktop Mode, back to the console.
1. At Console again type the following command
> 1. Command: cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver
> 1. The console should reply back: amd-pstate
1. **CRITICAL GATE**: If you got this response, then you're on the right track, if not, go back to the beginning this part of the guide.


***


### **Installing DeckyLoader:**

1. Go to Desktop Mode, Open Console
1. Type the following (no quotes): 'curl -L https://github.com/SteamDeckHomebrew/decky-installer/releases/latest/download/install_release.sh | sh'
> 1. Hit enter, type your password or type Y (yes) if prompted. It will install DeckyLoader
> 1. With DeckyLoader now installed, type 'reboot' in console and hit enter.
1. Once back at the Steam Deck menu, use the left-blade power menu to reboot your device.
1. **CRITICAL GATE**: Once back in Steam Deck UI you can now tap the menu button again to open the right blade menu. You should now see a new icon at the bottom - it looks like a power plug!
> 1. If you don't see this, you need to start from Step 1.
1. DeckyLoader has a shop icon and a cog icon at the top. The Shop lets you install a bunch of cool plugins you can launch from that menu. Check those out at your leisure.
1. > Here is where we will soon see the Ryzen TDP controls via the Power Control plugin.
1. Click the Cog Icon at the top right to access the DeckyLoader settings
1. In the Settings for Decky, set Decky Update Channel to Stable
1. Make sure Developer Mode is off


***

### **Installing PowerControl**

![powercontrol_aya_air](https://user-images.githubusercontent.com/9145965/230819666-1f52f374-6754-4b7f-b781-f12a5bc1865f.jpg)

**For Aya Neo 2 and similar devices:**
1. Go to Desktop Mode, Open Console
1. Type the following commands, press Y when prompted, no quotes:
> 1. Command 1: curl -OL https://github.com/oliverchang/PowerControl/releases/download/v0.0.4/PowerControl.tar.gz
> 1. Command 2: sudo su
> 1. Hit enter, then enter the password 'gamer' if prompted
> 1. Command 3: tar -xvzf PowerControl.tar.gz -C homebrew/plugins/
1. **CRITICAL GATE**: You should see a long list of files being extracted
> 1. If you don't or have an error type "rm -r PowerControl.tar.gz" and hit enter
> 1. Then Go to The start of this guide and make sure that in command 1 above has ZERO typos.
1. If successful, we're good to go!
1. Type: "shutdown -r -t 0"
1. Wait 1 minute and your device will reboot fully
1. Once back in the Steam Deck UI, press the small menu button (under the right Joystick) to open the Right Blade menu
1. You'll now see the ElectricPlug Icon at the bottom for DeckyLoader, click on it
1. You'll now see "PowerControl" in there! Success
1. Tap on it, and now you can change CPU boost, SMT, Core Count, Thermal Power in watts and GPU frequency.
1. Fan Speed is disabled for now.

**For Aya Neo Air Pro:**
1. Type the following commands, press Y when prompted, no quotes:
> 1. Command 1: curl -OL https://github.com/aarron-lee/simple-ryzen-tdp/files/11186329/PowerControl.tar.gz
> 1. Command 2: sudo su
> 1. Hit enter, then enter the password 'gamer' if prompted
> 1. Command 3: tar -xvzf PowerControl.tar.gz -C homebrew/plugins/
1. **CRITICAL GATE**: You should see a long list of files being extracted
> 1. If you don't or have an error type "rm -r PowerControl.tar.gz" and hit enter
> 1. Then Go to The start of this guide and make sure that in command 1 above has ZERO typos.
1. If successful, we're good to go!
1. Type: "shutdown -r -t 0"
1. Wait 1 minute and your device will reboot fully

## Note
At any point in time the PowerControl plugin may go out of date, so you may need to update it. 
You can follow the same steps as above, with and just change the command "curl -OL xxxxxxxxxx/PowerControl.tar.gz" with the latest version of PowerControl from this repo: https://github.com/oliverchang/PowerControl/releases/

