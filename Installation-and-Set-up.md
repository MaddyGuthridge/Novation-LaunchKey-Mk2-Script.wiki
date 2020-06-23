### In order to set up the controller script, please follow these instructions:

This script currently requires at least FL Studio 20.7.1. You may need to install a [release candidate](https://forum.image-line.com/viewtopic.php?f=100&t=231475) from the Image-Line Forums.

Note: In order to receive automatic updates through GitHub, follow the instructions listed [here](https://forum.image-line.com/viewtopic.php?f=1994&t=230377)

1. Download the latest script [release](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/releases).

2. Copy the script's folder to your `/Image-Line/FL Studio/Settings/Hardware/` directory. [See Figure 1](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/wiki/Installation-and-Set-up#figure-1-the-extract-location-on-windows)

3. Launch FL Studio and navigate to MIDI Settings. Set the following options [See Figure 2](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/wiki/Installation-and-Set-up#figure-2-midi-configuration):

     - Device: `Launchkey MK2 49`; Controller: `LaunchKey Mk2 (user)`

     - Device: `MIDIIN2 (Launchkey MK2 49)`; Controller: `LaunchKey Mk2 Extension (user)`

4. In the script's folder, open `config.py` in any text editor (not in the Python interpreter) and edit the constants `DEVICE_PORT_BASIC` and `DEVICE_PORT_EXTENDED` to match those shown in FL Studio. Save and close the file.

5. Restart FL Studio. A coloured light pattern should appear. Check the following list for the colours.

     - Rainbow: Successful initialisation

     - Red: Unsuccessful initialisation. Please update FL Studio.

     - Green: An update to the script is available. Navigate to this repository to install it. [Note that this functionality is currently not enabled due to missing modules in FL Studio's Python implementation.]



The set-up process is now complete.

# Where to from here:

[-> Basic Usage](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/wiki/Basic-Usage)

# Images

## Figure 1: The Extract Location on Windows

![A screenshot of Windows Explorer showing the location where the script should be extracted.](https://i.imgur.com/yQFEFZI.png)

## Figure 2: MIDI Configuration

![A Screenshot of FL Studio's MIDI Out Settings, showing which devices should be mapped to which scripts.](https://i.imgur.com/xcf0Ows.png)