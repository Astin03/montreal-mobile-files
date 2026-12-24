# Montreal RP mobile files

Files for the Montreal RP Android launcher (SA-MP 0.3.7 client on GTA SA 2.10, 64-bit and 32-bit) and the PC Montreal Launcher.

## Latest release

- `MontrealRP-1.5.3.apk`: the launcher and game client. From 1.4.5 it updates itself: when a newer version is out it shows an Update button, and one tap downloads it and opens Android's installer. Montreal Files (the server's web menus in the game) is built in; its switch is on the home screen.
- `MGCRP-Launcher.exe`: the PC Montreal Launcher for Windows, version 1.0.9. It updates itself the same way (Update button at the top), and installs Montreal Files and Voice Chat from the bottom bar of its home screen (or Settings). This link always gives the newest one: https://github.com/Astin03/montreal-mobile-files/releases/latest/download/MGCRP-Launcher.exe
- `montreal-cache.zip`: game data with every texture format (DXT, ETC and PVR), about 716 MB, so the game can use the one each phone's GPU needs. The launcher downloads it by itself and extracts it to `Android/data/com.montrealrp/files/`.
- `montreal-files-1.zip`: Montreal Files for the PC Montreal Launcher (the server's web menus in the game). The launcher downloads and installs it from its home screen or Settings. It is made from open-source projects; their licenses and source links are in `cef/licenses/` inside the zip.
- `montreal-voice-3.zip`: Voice Chat for the PC Montreal Launcher 1.0.9: SampVoice 3.1 by CyberMor (MIT) for SA-MP 0.3.7 R1 and R3, changed so that it works next to Montreal Files and does not close GTA at start on PCs without `d3dcompiler_43.dll`, with the files it needs. The changes are listed in `licenses/README.txt` inside the zip. `montreal-voice-1.zip` (unmodified) and `montreal-voice-2.zip` are older packages. The launcher installs the right one. Licenses and source links are in `licenses/` inside the zip.
- `update.json` (in this repository): the newest app and PC launcher, with their download link, size and SHA-256. The app and the PC launcher read it to show their Update button.

Developed by astin.ph
