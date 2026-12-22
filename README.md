# Ben 10: Wrath of Psychobos — PS Vita Port

A native PS Vita port of *Ben 10: Wrath of Psychobos*, the 2013 iOS/Android game.

Ported with Unity 2018.2.19F1, based on the decompiled Android version of this game. 

<img width="960" height="544" alt="screenshot" src="https://github.com/user-attachments/assets/55749629-64ad-4461-9781-37d06b30d4b8" />


- Stick and button controls, touch still works for (mostly) everything!
- Performance runs up to 60 fps with minor drops during fights; this is with the CPU overclocked to 500mhz, expect more drops on lesser clocks. 
- Slight graphical changes that take advantage of the Vita and should look better than the original game in some cases. 

## Installation

The VPK is only a stub without the game data. The data comes as an xdelta patch that must be
applied to your own copy of the original game.
You need `main.7031.com.turner.wrathofpsychobos1.obb` from the Android version (MUST BE THE ORIGINAL FILE)

1. Install `Ben10_Stub.vpk` on your Vita with VitaShell
2. Download [xdelta3](https://github.com/jmacd/xdelta/releases) and put `xdelta3.exe`, the OBB and `Ben10Data.xdelta` in the same folder
3. Open a command prompt in that folder and run:

`./xdelta3 -d -B 268435456 -s main.7031.com.turner.wrathofpsychobos1.obb Ben10Data.xdelta Ben10Data.zip`

4. Extract `Ben10Data.zip` and copy its contents into `ux0:app/BTWP00001/`
and merge with the existing files
5. Launch the game

If xdelta3 gives an error, your OBB is a different version. The right one is 167,076,073 bytes, SHA-256:

`3644f5259bdedd805e77341d31774106b936822a0436d82a3963ed07806a18ee`

## Controls

- L Stick: move
- R Stick: aim and attack
- X: switch between Ben and Rook
- Touchscreen: menus, items, Omnitrix watch (or use normally like in the mobile game)

Saves are stored in `ux0:/data/Ben10WoP/`!

## Legal

This is an unofficial fan project, not affiliated with or endorsed by Cartoon Network or Sony. Ben 10 and all game assets belong to their owners.
