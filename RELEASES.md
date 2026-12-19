# Previous releases

## Version 0.10.2

Tag: `0.10.2` · Downloads: 683

# Fallout for Android 0.10.2

APK: `Fallout-0.10.2.apk` (arm64-v8a, Android 9+, Vulkan).

## 0.10.21 Hotfix
- Fixed aspect ratio closing the game on supported resolutions.
- Fixed crashing when facing enemy in Fallout: New Vegas.

## 0.10.22 Hotfix
- Fixed depth-draw based crashes in Fallout: New Vegas.
- Fixed nav-mesh based crashes in Fallout: New Vegas.

## Fixed
- Freezes: The port had an optimisation for tiled GPUs that stops writing out render targets whose contents never seem to get read, but was implemented *before* the reading was done to display them on the screen. This has been fixed while keeping the performance increase.
- Sound effects: Now confirmed to be working across all devices.
- The screen is now restored when Android hands the game a new window after you switch back to it.
- New Vegas crashing during play (various causes).

## New
- The Epic Games Store `FalloutNV.exe` (1.4.0.525) is accepted. The newer Epic New Vegas exe (1.4.0.1338, from 2023) is a different build and is *not* supported - patch it with the [Epic Games Patcher](https://www.nexusmods.com/newvegas/mods/81281).

### Note

Please attach `port/log.txt` from the game's folder to any bug report.


## Version 0.10.3

Tag: `0.10.3` · Downloads: 1280

# Fallout for Android 0.10.3

APK: `Fallout-0.10.3.apk` (arm64-v8a, Android 9+, Vulkan).

## Fixed
- "Your display doesn't support the selected resolution." Since the game started drawing behind the navigation bar, its window could be a different size from the launcher's screen, and the resolution picked in the launcher was rejected. The game and the launcher now build the resolution list from the same screen size.
- New Vegas crash. Broken entries in the lists of things to draw could crash the game while it sorted them or read their distance. Broken entries are now dropped (at most one missing draw, logged as "pass list repaired" or "pass depth skipped").
- Stuck on the loading screen at 0 fps (0.10.22) - The new draw-list check from 0.10.22 treated normal empty lists as broken and kept the game looping forever.
- New Vegas crash in VATS. A part of a model that had already been removed could still be listed in the scene and crashed the game when it tried to update it.

## Known Issues
- Quicksave (QS) does not save on some devices, while saving from the menu works. Under investigation.

### Note

Please attach `port/log.txt` from the game's folder to any bug report.


## Version 0.10.4

Tag: `0.10.4` · Downloads: 1660

# Fallout for Android 0.10.4

APK: `Fallout-0.10.4.apk` (arm64-v8a, Android 9+, Vulkan).

## Fixed
- Quicksave, quickload, console, etc. did nothing. The touch controls count as a plugged-in controller, and while a controller is connected the game only checks controller buttons. The game now reads the keyboard, so both work again. This applies to New Vegas and Fallout 3.
- New Vegas crash after loading a save and/or creating a character.
- Random crashes from game threads (the shared cause behind most of the crashes). The game's threads run on several cores at once, and on a phone one core can see another core's memory writes and reads in a different order than the PC ever allows. There may be a minor performance decrease from this, but optimisation still remains one of my key focuses and will hopefully be made up for in other fixes and improvements. 

## Changed
- Less CPU spent waiting: When a game thread waits for another one, it now backs off and sleeps for short periods instead of spinning, which leaves more CPU time for the game and keeps the phone cooler.
- The game code is no longer tuned for one specific CPU core type.

### Note

Each game writes its log and saves to the `port` folder inside its own game folder. Please attach `port/log.txt` from the game's folder to any bug report. If the game crashed, attach `port/log.txt` before starting the game again, or the crash details are replaced.


## Version 0.10.5

Tag: `0.10.5` · Downloads: 2514

# Fallout for Android 0.10.5

APK: `Fallout-0.10.5.apk` (arm64-v8a, Android 9+, Vulkan).

Discord: http://discord.gg/df3cK2JCqs

## Performance
- Faster game code in both games.
  - Values the game keeps across function calls now stay in the CPU's registers, so they are not reloaded from memory after every call.
  - Calls through objects (virtual calls) remember their last four destinations at each call site, so repeated calls skip the lookup.
  - Floating-point maths (the old x87 unit, which both games use a lot) keeps its working values in registers within each block of code.
  - The game code is compiled and linked with the same options as Skyrim.
- Faster loading on newer phones. 0.10.4 slowed down reads of game data that isn't neatly aligned in memory, and those reads now take a fast path instead of being caught and emulated one by one.

## Fixed
- New Vegas stuck on the loading screen. While loading, the game waits for a model to finish loading in the background. Sometimes that load never reports that it finished, and the game waited forever.

## Changed
- New app icon. Not a very noticeable change but worth mentioning.
- Support added for Fallout: New Vegas from GOG (version 1.4.0.525).

### Note

Please attach `port/log.txt` from the game's folder to any bug report.


## Version 0.1.1

Tag: `0.1.1` · Downloads: 2730

# Fallout for Android 0.1.1

APK: `Fallout-0.1.1.apk` (arm64-v8a, Android 9+, Vulkan).

Discord: http://discord.gg/df3cK2JCqs

## New
- The retail `Fallout3.exe` 1.7.0.3, the one with Games for Windows LIVE, is now accepted as well as the downgraded no-GFWL exe. The game converts it in memory at start, so the file in your folder is never changed. GFWL is not used, and `xlive.dll` is not needed.

### Known issues
- Certain Mali devices seem to "freeze" at the intro, with the game playing normally but the video frozen.

### Note

Please attach `port/log.txt` from the game's folder to any bug report.


## Version 0.7

Tag: `0.7` · Downloads: 37

# Fallout for Android 0.7

APK: `Fallout-0.7.apk` (arm64-v8a, Android 9+, Vulkan).

## New
- **NVSE for New Vegas.** NVSE 5.1 beta 4 and its plugins run through the x86 interpreter, as FOSE does in Fallout 3.
  - New Vegas now has the Mods page on its Files tab too, with an NVSE switch.
  - While NVSE is missing, a Download NVSE button fetches it from nvse.silverlock.org and unpacks it into the game folder.
- Custom GPU drivers.
- The game's MP3 music now plays, with the game's music volume and normal track changes. Before, the music was silent.
- Play checks that the exe and every DLL the game needs are the 32-bit Windows versions. If one is wrong, the Files tab names it.

## Changed
- There is one Play button. It starts the game picked under "Settings for".
- More sound effects can be loaded and played at the same time, and more WAV formats are supported: 24-bit, 32-bit and float.

## Fixed
- Fallout 3 could show a black screen on boot when the folder held the wrong d3dx9_38.dll, for example the 64-bit one. The launcher now names the file to replace. Use the 32-bit file from the game or from Windows\SysWOW64.

### Note

Please attach `port/log.txt` from the game's folder to any bug report.


## Version 0.8

Tag: `0.8` · Downloads: 116

# Fallout for Android 0.8

APK: `Fallout-0.8.apk` (arm64-v8a, Android 9+, Vulkan).

## Fixed
- Gunshots, footsteps, menus and every other effect were silent in both games; only voices and music played. The games read their WAV effects out of `Fallout - Sound.bsa` with their own file reader, which the port ignored, so no effect could open. Effects now load from the BSAs.

## Performance
- The bundled DLL code (Bink, D3DX9, Vorbis) was the same in both games but shipped twice. It is now one shared library. The APK is about 12 MB smaller and takes about 40 MB less space once installed.
- Faster calls in game code. The recompiled game functions are no longer exported, so they call each other directly.
- Faster file lookups. Lookups for Data files that don't exist are cached.

### Note

Please attach `port/log.txt` from the game's folder to any bug report.


## Version 0.6

Tag: `0.6` · Downloads: 20

# Fallout for Android 0.6

APK: `Fallout-0.6.apk` (arm64-v8a, Android 9+, Vulkan).

## New
- **FOSE for Fallout 3.** FOSE and its plugins run through the x86 interpreter, the same way SKSE runs in the Skyrim port.
  - Fallout 3's Files tab has a new Mods page with a FOSE switch.
  - While FOSE is missing, a "Download FOSE" button fetches FOSE 1.2 beta 2 from fose.silverlock.org and unpacks it into the game folder. FOSE switches itself on once it is installed.
- A render target that the game clears again before reading it is no longer written back to memory at the end of each render pass. This saves memory bandwidth, most of all at high resolutions. If a skipped target is ever read, it goes back to normal storing for good.
- Core scheduling from the Skyrim port. Game threads are placed on the CPU's core clusters by their priority, and the Vulkan render and submit threads run on the main thread's cores.

## Changed
- In the folder browser, "Up a level" stays at the top of the list, and folders are sorted from A to Z.
- On a controller, Select presses the left Play button, and its prompt is shown next to the button.

## Fixed
- New Vegas could freeze for good while updating navmesh obstacles. The game now waits at most 2 seconds and then carries on, and `log.txt` notes each time it happens.
- On GPUs without Vulkan clip-distance support (some older Mali drivers), the vertex shaders were invalid. They now leave user clip planes out, and the game is told there are none.
- The Fallout 3 folder check could report the wrong missing file.

## Known Issues
- The cause of the New Vegas navmesh freeze is still unknown. Please send `port/log.txt` if you see "NavMeshObstacleManager::ForceUpdate waited" in it.

### Note
* Fallout 3 is required to be patched by the [Fallout Anniversary Patcher](https://www.nexusmods.com/fallout3/mods/24913) before playing.
* Each game writes its log and saves to the `port` folder inside its own game folder. Please attach `port/log.txt` from the game's folder to any bug report.

## Test version

Tag: `Testing` · Downloads: 45

# Fallout for Android

Testing version only.

## Version 0.5

Tag: `0.5` · Downloads: 34

# Fallout for Android 0.5

APK: `Fallout-0.5.apk` (arm64-v8a, Android 9+, Vulkan).

This update adds Fallout 3. One app now runs both Fallout: New Vegas and Fallout 3, each from its own game folder.

## New
- Fallout 3 support. It needs the Fallout3.exe 1.7.0.3 with d3dx9_42.dll, D3DCompiler_42.dll, binkw32.dll, libvorbis.dll, libvorbisfile.dll and the Data folder.
- New launcher, in the same style as the Skyrim port:
  - A "Settings for" switch above the tabs picks the game (Fallout: New Vegas or Fallout 3). The Files tab shows that game's folder, and every tab's settings apply to it. Each game keeps its own settings.
  - Two Play buttons, "Play Fallout 3" and "Play New Vegas". A game whose files aren't found is greyed out and moves to the left button. Start on a controller presses the right button.
  - Graphics, Input/Output and Data files (load order) tabs, plus a language picker (English, Spanish, Portuguese, Chinese, Japanese, Polish).
- On-screen touch controls from the Skyrim port. Physical controllers are passed straight through to the game.
- All launcher options are saved in one file, `port/save/launcher_ini.txt`.

### Note

Each game writes its log and saves to the `port` folder inside its own game folder. Please attach `port/log.txt` from the game's folder to any bug report.


