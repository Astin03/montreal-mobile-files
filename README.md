# Montreal RP mobile files

Files for the Montreal RP Android launcher (SA-MP 0.3.7 client on GTA SA 2.10, 64-bit and 32-bit) and the PC Montreal Launcher.

## Latest release

- `MontrealRP-1.4.9.apk`: the launcher and game client. From 1.4.5 it updates itself: when a newer version is out it shows an Update button, and one tap downloads it and opens Android's installer. Montreal Files (the server's web menus in the game) is built in; its switch is on the home screen.
- `MGCRP-Launcher.exe`: the PC Montreal Launcher for Windows, version 1.0.5. It updates itself the same way (Update button at the top), and installs Montreal Files from the bottom bar of its home screen (or Settings). This link always gives the newest one: https://github.com/Astin03/montreal-mobile-files/releases/latest/download/MGCRP-Launcher.exe
- `montreal-cache.zip`: game data with every texture format (DXT, ETC and PVR), about 716 MB, so the game can use the one each phone's GPU needs. The launcher downloads it by itself and extracts it to `Android/data/com.montrealrp/files/`.
- `montreal-files-1.zip`: Montreal Files for the PC Montreal Launcher (the server's web menus in the game). The launcher downloads and installs it from its home screen or Settings. It is made from open-source projects; their licenses and source links are in `cef/licenses/` inside the zip.
- `update.json` (in this repository): the newest app and PC launcher, with their download link, size and SHA-256. The app and the PC launcher read it to show their Update button.

Developed by astin.ph
