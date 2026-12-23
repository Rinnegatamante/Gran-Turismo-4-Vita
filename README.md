# Gran Turismo 4 Vita

![Ford GT on the starting straight at Grand Canyon](shot1.png)

Native PS Vita port of Gran Turismo 4 based on [GT4 Revisited](https://github.com/matt-pulsipher/GT4-revisited), an open-source reimplementation of the PS2 game built on the [GT3 Revisited](https://github.com/matt-pulsipher/GT3-revisited) engine.

## Features

- 960x544 internal resolution.
- Uncapped framerate up to 60 FPS, with an optional 30 FPS lock (Defaults off).
- Gran Turismo Mode with license tests, driving missions, championships, dealerships and car tuning.
- Arcade Mode, time trials and the Replay Theater.
- Quick Race lets you try cars and events without unlocking them or changing your career save.
- Built-in Save editor for credits, garage cars, license medals and event progress. The editor backs up your save before writing changes.

## Special Controls

- Press **Select** at the title screen to open the GT4 Revisited home menu. You'll find Settings, Quick Race and the Save editor here.
- During a race, press **Select** to change the camera or **Start** to pause.
- In the Save editor, use **L** and **R** to switch pages. Press **Start** to save and wait for the green **Saved** message.

## How to Install

1. Install [CapUnlocker](https://github.com/GrapheneCt/CapUnlocker).
2. Download the VPK from the **Releases** tab and install it.
3. Make an ISO from your own Gran Turismo 4 PS2 disc. The US release (NTSC-U/C, `SCUS-97328`, v1.01) was tested on Vita but European builds should work as well.
4. Create `ux0:data/gt4r/` and copy the ISO there as `gt4.iso`. The full path should be `ux0:data/gt4r/gt4.iso`.
5. (Optional) Install [GameOS](https://github.com/shoui520/PSP2-GameOS) for increased mods support.

## Changelog

### v.0.9.5

- Significantly improved framerate in several menus of the game (car selection, used car dealerships, GT mode world map, etc).
- Reduced car preview loading times and stuttering when browsing through vehicles.
- Reduced loading times after finishing a race.
- Fixed a bug causing a crash when attempting to access Arcade mode with PAL version of the game.
- Severely reduced memory usage, this will fix bad_alloc errors.
- Improved memory management to minimize fragmentation, this will lead to more memory available for mods and marginally better performances.
- Fixed a bug that could cause a race to not start and the engine to drop back to the event selection screen.
- Better logging for when an error happens.

### v.0.9

- First release.

## Credits

- Maxx for the Livearea assets.
- Matthew Pulsipher and the contributors of [GT4 Revisited](https://github.com/matt-pulsipher/GT4-revisited) and [GT3 Revisited](https://github.com/matt-pulsipher/GT3-revisited).
- shoui520 for [GameOS](https://github.com/shoui520/PSP2-GameOS).
- BabaHalwa and maler82 for testing the port.
