### In order to set up the controller script, please follow these instructions:

Note: In order to recieve automatic updates through GitHub, follow the instructions listed [here](https://forum.image-line.com/viewtopic.php?f=1994&t=230377)

1. Download the latest [release](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/releases).

2. Copy the script's folder to your `/Image-Line/FL Studio/Settings/Hardware/` directory.

3. Launch FL Studio and navigate to MIDI Settings. Set the following options:

     - Device: `Launchkey MK2 49`; Controller: `LaunchKey Mk2 (user)`

     - Device: `MIDIIN2 (Launchkey MK2 49)`; Controller: `LaunchKey Mk2 Extension (user)`

4. In the script's folder, open `config.py` and edit the constants `DEVICE_PORT_BASIC` and `DEVICE_PORT_EXTENDED` to match those shown in FL Studio. Save and close the file.

5. Restart FL Studio. A light pattern should appear, indicating a successful connection.

The set-up process is now complete.

# Where to from here:

[-> Basic Usage](https://github.com/MiguelGuthridge/Novation-LaunchKey-Mk2-Script/wiki/Basic-Usage)