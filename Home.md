# Default wine-mono runs the Elite Dangerous Launcher
The default version of wine-mono in Proton version 6.3-6 (wine-mono version 6.3.0) will run the Elite Dangerous Launcher. No manual steps or modification is required.

This rest of this Wiki is here for legacy purposes only.

If you're new to Linux, the steps provided [here](https://www.addictivetips.com/ubuntu-linux-tips/elite-dangerous-linux/amp) (for installing Steam and Elite Dangerous) may prove useful. 

## Legacy Instructions

Older versions of wine-mono required you to create the 'evidencehere' directory manually. The following command (using protontricks) would work for most set-ups:

`protontricks -c 'mkdir ../../compatdata/359320/pfx/drive_c/users/steamuser/Local\ Settings/Application\ Data/Elite\ Dangerous\ Launcher_evidencehere' 359320`

Without creating this directory you will see the following error:

![](https://user-images.githubusercontent.com/8346438/112704443-b7168880-8eee-11eb-8bc3-d32c7e7c964c.png)

You may also see the following exception:

![image](https://user-images.githubusercontent.com/8346438/113377991-956f4280-93c1-11eb-857b-3cd1e2f08065.png)

But this can be safely ignored (by clicking 'Continue').

You can alternatively use the latest official version of wine-mono (which no longer needs this directory).

# Install Later Version
You can install a later version of wine-mono either:
1. [with protontricks](#with-protontricks); or
2. [manually](#manually)

But you must first download the msi. At the time of writing, the latest version is 6.4.0 and can be downloaded [here](https://github.com/madewokherd/wine-mono/releases/download/wine-mono-6.4.0/wine-mono-6.4.0-x86.msi).

Note that if you were previously using dotnet, you should start with a clean prefix (by deleting or moving the existing one).

## with protontricks
There's four steps:
1. click 'Play' and let the game launch and fail;
2. `protontricks -c 'wine64 uninstaller' 359320 # change 359320 for different App IDs`
3. Uninstall any existing version of 'Wine Mono Runtime' (by selecting it and clicking 'Remove')
4. Click 'Install...' and select wine-mono-6.4.0-x86.msi

## manually
There's two steps:
1. Set your wine prefix (example: `export WINEPREFIX=_<path_to_steam>_/steamapps/compatdata/359320/pfx`); and
2. Run msiexec (example: `_<path_to_steam>_/steamapps/common/Proton\ 5.13/dist/bin/wine64 msiexec /i _<path_to_msi>_/wine-mono-6.4.0-x86.msi`

# Known Issues
## Launcher Closing
The launcher does not always close properly; the window will close but it will keep running in the background. You need to press 'Close' in Steam to force it to close.

This has been fixed in wine-mono versions 6.4.0 and above (currently available in Proton Experimental and Proton 6.3-8 or higher).

## Error during application startup
If you receive the following error:

![image](https://user-images.githubusercontent.com/8346438/118902306-bdf2d200-b958-11eb-80b3-138f19c1fe67.png)

Then you are running an older version wine-mono. You need to run version 6.1.1 or later.