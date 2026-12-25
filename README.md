# glOSports-fridaynightfunkin.
# Friday Night Funkin' (FNF-LOVE) for GA36-MB / goodluckOS

An unofficial port of [FNF-LOVE](https://github.com/Stilic/FNF-LOVE) to the GA36-MB handheld (ARMv7, Mali-400, 512 MB RAM) running [goodluckOS](https://github.com/CodeZombie/goodluckOS).

**This repository does not include the game files.** You must supply your own `gamedata` folder.

## Features

- LÖVE 11.5 runtime for ARMv7 hard-float
- Native gamepad support (goodluckOS has no gptokeyb)
- Optional texture shrinking to avoid out-of-memory crashes (e.g. Week 7 Game Over)
- Appears in the Ports category of the launcher

## Installation

1. Download `fnf-ga36-v1.0.0.zip` from the Releases page.
2. Extract it into the console's HOME folder. Keep the hidden `.local` folder.
3. Get the PortMaster version of Friday Night Funkin' and copy `fridaynightfunkin/gamedata` to `ports/fridaynightfunkin/gamedata`.
4. Recommended, on a PC with Python 3 and Pillow, before copying (keep a backup):
   `python3 shrink_textures.py path/to/gamedata`
5. Open **Ports → Friday Night Funkin**.

Without step 4, some stages may crash because of low memory.

## Controls

| Button | In game | In menus |
|---|---|---|
| D-pad / sticks | Notes | Navigate |
| Y (left) | Left note | – |
| B (bottom) | Down note | Back |
| X (top) | Up note | – |
| A (right) | Right note | Confirm |
| Start | Pause | Confirm |
| Select | Reset | – |
| L1 / R1 | Volume down / up | Volume down / up |
| Select + Start | Quit (system hotkey) | Quit (system hotkey) |

## Recommended settings

- FPS: 60 (try 30 if it stutters)
- Enable *Low Quality* if performance is poor

## Troubleshooting

Check `ports/fridaynightfunkin/log.txt` and attach it when opening an issue.

## Credits

**Friday Night Funkin'** by The Funkin' Crew Inc.: ninjamuffin99, PhantomArcade, evilsk8r and Kawai Sprite. [Support the official game](https://ninja-muffin24.itch.io/funkin).

**FNF-LOVE engine** ([Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0)): Stilic, Raltyro, Fellyn, Victor Kaoy, Blue Colorsin, Ralsin and FowluhhDev.

**PortMaster port and patches:** [JanTrueno](https://github.com/JanTrueno/FNF-LOVE)

**Runtime:** LÖVE 11.5 and libraries taken from the openSEEK port in [ga36-ports](https://github.com/rincewindcz/ga36-ports) by rincewindcz.

**Libraries**

- [LÖVE](https://love2d.org) (zlib)
- [LuaJIT](https://luajit.org) (MIT)
- [OpenAL Soft](https://openal-soft.org) (LGPL)
- [mpg123](https://mpg123.de) (LGPL)
- libmodplug (public domain)
- libogg, libvorbis, libtheora by Xiph.Org (BSD)
- baton, classic, hump (gamestate, timer), json.lua, lua-discordRPC, lua-https, Lua-Simple-XML-Parser

Full license texts and source information are in `ports/fridaynightfunkin/lib/licenses/`.

**Firmware:** goodluckOS by CodeZombie and contributors.

**GA36-MB adaptation:** made with help from Claude (Anthropic) and tested on real hardware by the repository owner.

## Modifications

At first launch, `run.sh` copies `glos_pad.lua` into `gamedata` and adds one `require` line to `main.lua`. The optional script resizes large PNG files.

## Disclaimer

This is a fan project, not affiliated with or endorsed by The Funkin' Crew Inc. All trademarks and game assets belong to their owners.
