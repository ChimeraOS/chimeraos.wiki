# Introduction
ChimeraOS's design philosophy is to cast a wide net when it comes to compatibility of hardware. The ability to install on as many configurations as possible sometimes presents the opportunity for conflicts with necessary quirks or workarounds for specific devices. As such, these are not normally enabled by default but if well understood they can be included in the image in a disabled state. This page attempts to document these quirks and how to enable them for a given device.

## Liability Disclaimer
While we do our best to thoroughly test each device quirk that is listed here, a multitude of variables can change the efficacy and/or safety of any particular tweak. ChimeraOS and the ChimeraOS Development Team provide no guarantee that the following tweaks, quirks, workarounds, fixes, and information contained herein will not cause malfunctions or damage to the installed equipment or users. Any use of this information constitutes agreement by the user that it shall be considered at ones own risk and no liability shall be incurred on any member of the ChimeraOS Development Team or the ChimeraOS Organization. If any adverse affects are noted, please report the issue so the circumstances can be understood and the information updated and/or removed. 


# Tweaks

## AOKZOE A1
There are three main issues with the AOKZOE A1. The audio is distorted, the rotation of the TTY is not correct, and the display EDID is incomplete, leading to certain refresh rates not working properly. There is a dedicated script that solves all of these issues in a single step.

1.) Run the device quirks script

1.1) `sudo /etc/device-quirks/id_device`

## AYANEO 2
### Issue: Unable to control the LED's around the joysticks.
- Solutions: 

1.) (v42+) Enable the systemd unit that controls the LED's.

1.1) `sudo systemctl enable --now ayaled`

1.2) See the [ayaled readme](https://github.com/Maccraft123/ayaled) for usage instructions.

## AYANEO 2021
### Issue: The BMI160 Gyro is improperly labeled in the BIOS.
- Solutions: This solution is not currently available as the script needs to be updated for systemd-boot. 

## AYANEO AIR
### Issue: Speakers are out of phase, causing distorted audio. 
This is due to a hardware defect from the factory
- Identification: [Watch this video.](https://www.youtube.com/watch?v=2NWazG1T7ps) If the in/out of phase sections seem backwards, apply this fix.
- Solutions:

1.) (v42+) Enable the systemd unit that inverts the phase of one speaker.

1.1) `sudo systemctl --user enable --now aya-air-audio`

1.2) In the audio settings, select the new `AYANEO` device.


2.) AYANEO have recently announced they are offering a hardware kit with updated speakers. This will require disassembly of the unit. Contact service@ayaneo.com for information on a replacement.


### Issue: Unable to control the LED's around the joysticks.
- Solutions: 

1.) Enable the systemd unit that controls the LED's.

1.1) `sudo systemctl enable --now ayaled`

1.2) See the [ayaled readme](https://github.com/Maccraft123/ayaled) for usage instructions.

## AYANEO GEEK
### Issue: Unable to control the LED's around the joysticks.
- Solutions: 

1.) (v42+) Enable the systemd unit that controls the LED's.

1.1) `sudo systemctl enable --now ayaled`

1.2) See the [ayaled readme](https://github.com/Maccraft123/ayaled) for usage instructions.

## GPD WinMax2
### Issue: The BMI160 Gyro is improperly labeled in the BIOS.
- Solutions: This solution is not currently available as the script needs to be updated for systemd-boot. 
