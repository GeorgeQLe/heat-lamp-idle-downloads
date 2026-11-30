# Heat Lamp Idle Windows playtest

Public offline playtest builds of **Heat Lamp Idle** for Windows x64, delivered through the EXPLe Arcade launcher.

[Playtest releases](https://github.com/GeorgeQLe/heat-lamp-idle-downloads/releases)

## Install

Install and play from the **EXPLe Arcade** launcher, which downloads, verifies and updates this game. The releases here are the launcher's feed: one prerelease per build (`heat-lamp-idle-<buildId>`, a manifest plus chunked packs) and a channel release (`heat-lamp-idle-channel-playtest`) holding the pointer the launcher reads. They are not a standalone installer. No internet connection is required to play once installed.

## Known issues

This is an **unsigned early playtest**. On PCs with **Windows Smart App Control** turned on (the default on many new Windows 11 installs), the unsigned `HeatLampIdle.exe` may be blocked with "An Application Control policy has blocked this file" until builds are signed. Windows may also show a SmartScreen prompt.

Your restaurant is saved in `%APPDATA%\Heat Lamp Idle`; browser saves are separate. Time away is credited when you relaunch.
