# S1iris: a theater mode for Call of Duty: Advanced Warfare

S1iris records your private matches and plays them back in an editor: a timeline you can rewind, camera paths,
actors you place and animate, lights, effects, killstreaks, film looks and recording straight from the game.
It is for the **S1x** client (multiplayer).

> **Playtest build.** Things will break. Please report what you find (see the end of this page).

---

## Download

**https://github.com/murphyongit/S1iris/releases/latest**

Under **Assets** on that page, click **XInput1_3.dll** to download it. That one file is the whole mod.
The page always holds the newest build, so send this link to others rather than the file.

## Install (about 2 minutes)

1. **Close the game completely.** Windows will not let you replace the file while the game is open.
2. Find your Advanced Warfare game folder: the one that contains `s1_mp64_ship.exe`.
   (In Steam: right-click the game > Manage > Browse local files. With S1x, it is the folder you start S1x from.)
3. Copy **XInput1_3.dll** into that folder, next to `s1_mp64_ship.exe`.
   If Windows asks about replacing a file, choose **Replace**.
4. Start the game through S1x as you normally do.
5. A folder called `theater` appears in the game folder the first time you play. That is where recordings and the log go.

**To uninstall:** close the game and delete `XInput1_3.dll` from the game folder.

**Optional (HUD parts list):** to be able to hide single parts of the match HUD in the editor's Look tab, also copy
[`extras/ui_scripts/s1iris/__init__.lua`](extras/ui_scripts/s1iris/__init__.lua) to `s1x\ui_scripts\s1iris\__init__.lua` in the game folder
(create the folders if they do not exist), then restart the game. Everything else works without it.

## Using it

**Record:** start a **private match** and play. It is recorded by itself, and the file is saved in the `theater` folder
as `rec_<date>_<time>.awdm`. To name a recording yourself, open the console and type `record myname`, and `stoprecord` to end it.

**Play back:** at the main menu press **F9** to play the newest recording. To play a named one, type `demo myname` in the console.
Press **F10** to stop.

**Keys while a recording plays**

| Key | What it does |
|---|---|
| Space | play / pause |
| Up / Down | faster / slower |
| Left / Right | 10 seconds back / forward |
| F2 | free camera (right mouse button on the picture to look, W A S D to fly, E / Q up and down, Shift faster, Ctrl slower) |
| K | add a camera path node |
| L | dolly camera |
| F1 | hide the editor |
| F3 | HUD on / off |
| F10 | stop |

The editor's menus have the rest: actors (right-click in the world to place one, including ready-made ones), effects,
killstreaks, lights, film looks, exposure, thermal vision, slow motion, ReShade focus and recording.

## Good to know

- Only **private matches** are recorded. Recordings are not compatible between builds that change the file format,
  so keep your old recordings until you have checked they still play.
- The mod does nothing until you start a match, so it is safe to leave installed.
- Using **ReShade**? It keeps working. The editor can also drive your depth-of-field plugin's focus (Look tab > ReShade focus).
- The log file is `theater\s1iris.log` in the game folder.

## Report a problem

Message the person who sent you this link. Please include:
1. what you did and what you expected to happen,
2. the version shown in the editor's title,
3. the file `theater\s1iris.log`,
4. a short video if it is something visual.

---

This page holds the built mod only. The current build is **0.95**.
