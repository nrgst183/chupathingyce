# Linux

`ninja linux` compiles the game with clang for 32-bit x86 Linux. The result
is a native executable, `build/linux/chupathingy`. The game shows its graphics with
OpenGL 4.5, or OpenGL 3.3 to 4.4 on an older driver (the path macOS's
OpenGL 4.1 takes; `HALO_GL_LEGACY=1` forces it, to test). It plays sound
through SDL3. It accepts keyboard, mouse and
gamepad input.

The game was 32-bit code first because its data (tags, cache files, saved
games) contains 32-bit pointers, as on the Xbox. Most players now use the
64-bit build, `ninja linux64` (refer to "64-bit" below). The 32-bit build
is for older systems.

## Requirements

You do not need the Xbox SDK. The declarations that the game uses are in
`port/include/xdk`.

To build:

- Python and ninja (`python3` and `ninja-build` on Debian and Ubuntu,
  `python` and `ninja` on Arch Linux).
- clang and lld. A release build is optimised with the profiles in `pgo/`
  only with clang 22, the version that wrote them; with an older clang it
  is built without them. Debian and Ubuntu get clang 22 from
  [apt.llvm.org](https://apt.llvm.org) (`clang-22`, `lld-22`, `llvm-22`);
  put `/usr/lib/llvm-22/bin` first on `PATH`, or give `configure.py` the
  compiler with `--linux-cc clang-22`. Arch Linux has it as `clang` and
  `lld`. The option `--linux-cc` of `configure.py` selects a different
  compiler.
- The 32-bit glibc development files: `gcc-multilib` and `libc6-dev-i386`
  on Debian and Ubuntu, `lib32-glibc` on Arch Linux.
- The 32-bit SDL3: `libsdl3-dev:i386` on Debian and Ubuntu, `lib32-sdl3` on
  Arch Linux. The portable build does not need it: refer to "Portable
  build".
- The 32-bit static C++ library (`libstdc++.a`), which the ragdolls' Jolt
  Physics is linked with: `g++-multilib` on Debian and Ubuntu, `gcc` on
  Arch Linux (its 32-bit libraries come with it). The portable build does
  not need it: its own system root has one. Players need no 32-bit C++
  library either way.

To start the game:

- glibc 2.31 or later (32-bit), for the builds from GitHub Actions, which
  are built against glibc 2.31. They should start on Debian 11, Ubuntu
  20.04, Fedora 32 and later distributions. A build that you
  make without `--portable` needs the glibc of the computer that built it,
  or a later one.
- The 32-bit OpenGL libraries: `libgl1:i386` and `libgl1-mesa-dri:i386`
  on Debian and Ubuntu, `lib32-mesa` on Arch Linux.
- The 32-bit PipeWire or PulseAudio client libraries:
  `libpipewire-0.3-0:i386` or `libpulse0:i386` on Debian and Ubuntu,
  `lib32-pipewire` or `lib32-libpulse` on Arch Linux.
- The 32-bit X11 libraries: `libx11-6:i386` and `libxext6:i386` on Debian
  and Ubuntu, `lib32-libx11` and `lib32-libxext` on Arch Linux. In a
  Wayland session, the game uses them through XWayland. SDL uses Wayland
  itself only if the 32-bit Wayland libraries are version 1.20 or later
  (`libwayland-client0:i386`, `libwayland-cursor0:i386`,
  `libwayland-egl1:i386` and `libxkbcommon0:i386` on Debian and Ubuntu,
  `lib32-wayland` and `lib32-libxkbcommon` on Arch Linux; Debian 11,
  Ubuntu 20.04 and Fedora 32 have older ones) and the compositor has the
  fifo-v1 protocol. On GNOME, the window then has borders only with the
  32-bit libdecor (`libdecor-0-0:i386` on Debian and Ubuntu,
  `lib32-libdecor` on Arch Linux).

On Debian and Ubuntu, the 32-bit packages need the i386 architecture
first: `sudo dpkg --add-architecture i386 && sudo apt update`. The builds
from GitHub Actions need no SDL3 package: they bring their own
(`libSDL3.so.0`, next to the executable).

### Portable build

The builds from GitHub Actions are portable builds (`--portable`; refer to
"Useful `configure.py` options" in [docs/building.md](../../docs/building.md)). The portable build
starts on more systems than the build machine's:

- It is compiled and linked against the glibc 2.31 of Debian 11, the glibc
  of the Steam Runtime 3 ("sniper"), not against the glibc of the build
  machine. An executable needs the glibc version that it was built against,
  or a later one.
- It brings SDL 3 (`libSDL3.so.0`), built from source against the same
  glibc. The executable looks for it in its own folder first (a `DT_RPATH`
  of `$ORIGIN`, which comes before `LD_LIBRARY_PATH`), so that it uses this
  SDL even when Steam sets `LD_LIBRARY_PATH`. Few distributions have a
  32-bit SDL 3. This SDL loads X11, Wayland, libdecor, PipeWire, PulseAudio
  and ALSA when it starts, so it starts with whichever of them the system
  has. It is linked only to glibc. Its license is in `THIRD-PARTY-NOTICES.txt`.
- It links Debian 11's 32-bit C++ library (GCC 10's `libstdc++.a`)
  statically, for the ragdolls' Jolt Physics, so the build machine needs no
  32-bit C++ library of its own.

The 64-bit build (`ninja linux64`, below) is portable the same way, with
Debian 11's 64-bit (amd64) packages, but for the C++ library: it uses the
system's 64-bit one, which every distribution has.

At the first build, `tools/linux_sysroot.py` downloads the Debian packages
(about 25 MB) and the source of SDL. Each package comes from
`archive.debian.org` or `deb.debian.org`, or else from
`snapshot.debian.org`; the source of SDL comes from GitHub or from
`libsdl.org`. It checks each download against its SHA-256 sum. The system
root is in `build/linux/third_party/sysroot` (`build/linux64/third_party/sysroot`
for the 64-bit build). `tools/linux_sysroot.cmake` (`tools/linux64_sysroot.cmake`)
builds SDL against it.

To make the portable build you need, in addition to the tools above,
CMake, `pkg-config` and `wayland-scanner`: `cmake`, `pkg-config` and
`libwayland-bin` on Debian and Ubuntu, `cmake`, `pkgconf` and `wayland` on
Arch Linux. You do not need the
system's SDL3. You need the 32-bit glibc only for the tests. Keep the
checkout in a folder whose path has no spaces: SDL's build takes the system
root's include folders from `pkg-config`, which splits a path at its spaces,
so the portable build stops with a message there.

To see the glibc version that a build needs, enter
`readelf -V build/linux/chupathingy | grep -o 'GLIBC_[0-9.]*' | sort -uV | tail -1`.
`tools/linux_glibc_check.py`, which the GitHub Actions builds run on every
Linux executable and library they make, fails on any version later than
2.31.

## Build the game

1. Install the tools. On Debian and Ubuntu, after adding apt.llvm.org's
   `llvm-toolchain-<release>-22` repository (its instructions are at
   [apt.llvm.org](https://apt.llvm.org); its script does it with
   `sudo ./llvm.sh 22`), enter:

   ```sh
   sudo apt install clang-22 lld-22 llvm-22 gcc-multilib libc6-dev-i386 \
     python3 ninja-build cmake pkg-config libwayland-bin
   export PATH=/usr/lib/llvm-22/bin:$PATH
   ```

   On Arch Linux, enable the multilib repository and enter
   `sudo pacman -S clang lld lib32-glibc python ninja cmake pkgconf wayland`.
   GitHub Actions builds on Ubuntu 24.04 this way
   (`.github/workflows/build.yml`).
2. Go to the root folder of the repository.
3. Enter `python3 configure.py` (with `--portable` for a build that
   starts on other computers, as the releases are: "Portable build").
4. Enter `ninja linux`.

### 64-bit

`ninja linux64` builds the same game as native x86-64 code,
`build/linux64/chupathingy`, the way the macOS build does (the 64-bit build in
[port/macos/README.md](../macos/README.md): `HALO_64BIT` and the `long`
rewrite, `tools/lp64_build.py`). It needs the 64-bit glibc and SDL3
development files (`libsdl3-dev` on Debian 13 and Ubuntu 25.04 or later,
`sdl3` on Arch Linux) instead of the 32-bit ones, and the 64-bit OpenGL and
sound libraries to start. An SDL3 built by hand is found through
`LIBRARY_PATH` when linking and `LD_LIBRARY_PATH` when starting. With
`--portable`, as the releases are built, it needs neither: it is built
against Debian 11's 64-bit glibc 2.31 and brings its own SDL3, as the 32-bit
portable build does (refer to "Portable build"). It is not
optimised with a profile (the committed profiles are the 32-bit build's).
Its releases are their own download, `chupathingyce-linux64-release.zip`,
which its self-updater asks for. It plays Halo PC's maps (`maps_ce/`,
`maps_md/`, `maps_pc/`) and plays with the 32-bit builds and the other ports over the
network, and it is a dedicated server too (`server/README.md`).

## Start the game

Enter `build/linux/chupathingy`. The small `halo` script beside it starts
`chupathingy`, for shortcuts and scripts made before the rename in 0.9.0.

On a Steam Deck, use the AppImage (`chupathingyce-linux64-release.AppImage`).
The steps are in [docs/install.md](../../docs/install.md#steam-deck).

The game data is the folder that contains `maps/`, from an Xbox disc image
of any version of the game. The game looks for this folder in this
sequence:

1. `paths.data` in `config.toml`.
2. The current folder.
3. The folder of the executable.
4. `assets/` in the current folder, and `assets/` in the repository that
   contains the executable.

If the game finds no data (or finds an empty `maps/`), it asks where to
get it. This occurs at the first start, on the setup screen's Welcome
(launcher.c, in the game's window, before any map loads; builds without
the game browser show the same choices in message boxes):

- "Copy from my Xbox disc image" opens a file picker. Select an Xbox disc
  image (`.xiso` or `.iso`). The game copies `maps/` next to the executable
  and shows the progress. It also copies the disc's Bink movies (`bink/`,
  the `.bik` files), only the ones `bink/` lacks.
- "Add Halo PC or Custom Edition too" opens the same picker for optional
  extras: a Halo PC CD image (`.iso`) fills `maps_pc/` (pc_disc.c), and
  Custom Edition's installer (`halocesetup_en_1.00.exe`) fills `maps_ce/`
  (ce_installer.c). Both read the Microsoft cabinets the maps are packed in
  (cabinet.c). Only maps the folder lacks are written. The game still needs
  the Xbox maps, so it asks again afterward.
- "Make the folders" makes empty `maps/`, `maps_ce/`, `maps_pc/` and
  `maps_md/`, each with a note saying what goes in it, and opens the folder.
  "Check again" looks for the maps.
- "I already have a maps folder" picks a folder elsewhere; `paths.data` is
  set to it.
- B (Backspace or Escape) quits.

A maps folder that isn't the Xbox maps later (Halo PC's ui.map, or none)
opens the setup screen on Maps instead of a message and a quit. Held Shift
or a controller's Back at start, `--setup`, or `launcher.show_at_start =
"always"` open it too, and so does ADVANCED SETUP in the menus' settings
(SETUP in the Xbox menus; `launcher.menu_entry`). In Steam Deck Game Mode it opens only when asked
for: Back held at start, `--setup`, or SETUP. Runs nobody watches
(`debug.hidden_window`, `debug.exit_after`, the null renderer) never show it.
`debug.launcher_test` scripts it for tests and screenshots.

Its Play section picks the mode: vanilla, or a pack with its own `ui.map`,
played as `game.pack_menus` for that run. With two or more installed, the
game asks once (`launcher.mode_choice`: "ask" or "default", with
`launcher.default_mode`); "ask" opens Play at every start. Once a mode
skips the setup screen (Halo CE+ Xbox's menus have no way back of their own),
held Shift or a controller's Back at start opens it again, and the screen
says so. `--play` starts
the default mode and `--mode <id>` that mode, neither asking. A player who
never answered keeps what `game.pack_menus` says, and `HALO_PACK_MENUS` wins
for its run.

Stubbs mode is in the Play section too, for testing, when a `maps_stubbs/`
folder beside `maps/` holds your own Stubbs the Zombie Xbox maps (no game
files come with Chupathingy). It plays as a pack, `game.pack_menus =
"stubbs"`. Its row says "(early)" because it is: the menus and the campaign
run, the levels load in order, and much of the game is still missing or
rough. Halo and the packs are not changed by it.

Either picker finds out what a file is from its contents, not its name.

The game writes the copy to `maps.partial`. When the copy is complete, the
game changes the name to `maps`. If the copy stops before it is complete,
the game asks for the disc image again at the next start. The movies follow
the maps, each written as `<name>.partial` first. A movie that is already in
`bink/` is never replaced, and a movie that can't be copied does not stop the
extraction.

## Files and folders

| Xbox drive | Folder |
| --- | --- |
| `d:\` | The data root: the folder that contains `maps/`. |
| `z:\` | `z/` in the save root. This folder contains the cache (approximately 800 MB of map data) and the saved games. |
| `u:\` | `u/` in the save root. This folder contains the user data. |

The save root is `paths.saves` in `config.toml`. If that setting is empty,
the save root is `$XDG_DATA_HOME/chupathingyce` (usually
`~/.local/share/chupathingyce`). The first time the game starts with that
save root, it copies the saves from the folder earlier versions used
(`$XDG_DATA_HOME/halo-linux` or `~/.local/share/halo-linux`), without the
map cache, which it rebuilds. That folder is left as it was. The file
`shared_saves_checked.txt` in the save root records that the copy was done;
delete it to copy again. A save root set in `paths.saves` or
`HALO_SAVE_ROOT` is never copied into. On macOS, the save root is
`~/Library/Application Support/ChupathingyCE/saves`, and the saves are
copied into it once from the same `halo-linux` folder.

The game makes the folders when it needs them. Names of files and folders
are not case-sensitive, as on the Xbox.

Beside the maps and the saves, the game keeps folders of its own
(`port/linux/src/port_folders.h`), the same on every platform:

| Folder | Contents |
| --- | --- |
| `logs/` in the data root | The logs: `debug.txt`, `halo.log` (Windows) and `crashes/`. Zip this folder for a bug report. `paths.logs` (`HALO_LOG_ROOT`) puts it elsewhere; a save root you name (`paths.saves`, `HALO_SAVE_ROOT`) gets its own `logs/` (with `paths.saves` set only in `config.toml`, the few lines written while the game reads that file still go to the usual place). |
| `data/` in the data root | What a player adds that is not a map: `data/fonts/` holds the player's own fonts (`display.high_res_font`). |
| `cache/` in the save root | What the game can make again; safe to delete. `paths.cache` (`HALO_CACHE_ROOT`) puts it elsewhere. |
| `private/` in the save root | What is the player's alone. |

Until 0.8.0, `debug.txt` and `crashes/` were in the data root itself. The
game does not move or delete them: crash reports waiting there are still
sent, and an old `debug.txt` there is left as it was. An update never
touches these folders.

These files are in the data root:

| File | Contents |
| --- | --- |
| `logs/debug.txt` | The log of the game. At start-up, the game shows the logs folder and the data root in the terminal. A crash writes its report (the faulting address and the calls that led to it) here as well; the `reference address` line at the top of each session places those addresses in the build. |
| `logs/crashes/` | Crash reports that wait to be sent (Linux and macOS; refer to "Crash reports"). |
| `init.txt` | Console commands that the game does at start-up. For example, `map_name levels\a10\a10` starts the first campaign level. |

The settings are in `config.toml` next to the executable. Refer to
"Settings". Internet play's MQTT brokers are in `brokers.txt` next to it
(`network.brokers_file`).

If the game stops because of a fatal signal, it writes the address and a
backtrace to the standard error. To find the function at the address, enter
`addr2line -e build/linux/chupathingy <address>`.

### Crash reports

Releases and nightlies on Linux and macOS also write a crash report when
the game stops because of `SIGSEGV`, `SIGBUS`, `SIGILL`, `SIGFPE` or
`SIGABRT` (`port/linux/src/posix_crash.c`). The report goes to `crashes/`
in the logs folder (`logs/crashes/`; reports from before 0.8.0 wait in
`crashes/` in the data root and are sent from there). When the game starts
the next time, it does what
`crash_reports.upload` says: `"yes"` sends the reports to the Chupathingy
site (`network.browser_url`, `POST /v1/crash`) in the background, `"no"`
deletes them, and `"ask"` asks the player first. `crashes/` keeps at most 8
reports.

A report has the same format as on Windows
(`port/linux/src/crash_report.h`), without a minidump: the build, the
system, the signal, up to 32 calls (each a module and an offset in it, for
example `chupathingy+0x2715b4`), and the last 200 lines of `debug.txt` from before
the crash, with each public IP address replaced with `[address]`. To find
the function of a call on macOS, enter `atos -o chupathingy -l 0x100000000
0x1002715b4` (the offset plus `0x100000000`); on Linux, enter
`addr2line -e chupathingy 0x2715b4`.

Local builds send no crash reports. To test the crash reports with such a
build, set the `HALO_CRASH_REPORTS_ANY_BUILD` environment variable. Android
and the dedicated server have no crash reports.

## Controls

The keyboard and the mouse are a control scheme of their own for the player
of controller 1: each action has up to two keys or mouse buttons, which
Settings > Controls > Keyboard (or `[controls]` in `config.toml`) changes. The
game adds the input of the first gamepad to controller 1. The other
gamepads operate controllers 2 to 4. While one person plays, every gamepad
drives their player in the game as in the menus. With two or more players on this
computer (co-op, or split screen in a network game) and only one gamepad,
that gamepad is controller 2 (player 2) and the keyboard and mouse stay
controller 1. The gamepad changes controller only when none of its buttons
is held. The profile's button layout (Settings > Controls, DEVICE: GAMEPAD)
is the gamepads' only.

Controls Setup (Settings > Controls, or the Xbox menus' pause
menu's CONTROLS) has
every device's controls in one list: DEVICE chooses KEYBOARD/MOUSE or
GAMEPAD (the device used last when it opens), and SHOW chooses the keys'
groups or the mouse's settings, or the controller's settings or buttons.
The controller's BUTTONS
sets each action's button on the controller, named as that controller
names it (RB, R1, Black...): A on an action, then the button wanted; the
action that had it takes the old one, and A confirms. That makes the
profile's button layout Custom, kept in `controls.controller_layout`. A
build without Custom reads it as the default layout. The HUD's and the
menus' button prompts follow the layout. With the Xbox menus, the pause
menu's CONTROLS shows the same two screens (the controller's and the
keyboard's), drawn in the Xbox menus' look.

| Action | Keys and buttons (default) |
| --- | --- |
| move | W, A, S, D |
| aim | mouse (direct aim) |
| fire | left mouse button |
| throw a grenade | right mouse button, G |
| jump (and skip a cutscene) | space |
| crouch | left ctrl, C |
| melee | F, mouse button 4 |
| reload | R |
| action (pick up, hold to swap weapons, enter or leave a vehicle; never reloads) | E |
| change the weapon | mouse wheel, 1 |
| change the grenade | X |
| flashlight | Q |
| zoom | Z, middle mouse button |
| show the scores (hold) | tab |
| pause menu | escape |
| say a line to everyone (text chat) | T |
| say a line to your team | Y |
| the chat's recent lines and players (M mutes one for you) | H |
| talk in voice chat (hold, with `audio.voice_chat = "push_to_talk"`) | V |
| switch the voice channel | B |
| open or close the Delta Guide | F3 (on a Mac, F3 or backslash) |
| take a screenshot | F9, Print Screen |
| save a clip (with `clips.enabled`) | F10 |

Always: \` opens the developer console, F12 releases or captures the mouse,
F11 changes between fullscreen and window.

One movement of the mouse wheel changes the weapon one time. A second
movement after a short pause changes it again.

The debug camera (in a game you play alone or host, not one you joined):
hold backspace for a second, or the controller's black button (RB), to
change between the first-person, flying and following cameras. On the
flying camera, hold the middle mouse button to fly it, as in Custom
Edition and Sapien: your movement keys move it, the mouse looks (with your
sensitivity and inversion), R raises it, F lowers it, and the wheel changes
its speed (up is faster). Let go and it stops; the player doesn't move
while you fly. On a controller, click the right stick to fly and again to
stop: the sticks move and look, the triggers (or R and F) raise and lower
it, and the D-pad's up and down change its speed. `debug_camera_save` in
the developer console writes the view to `camera.txt` in the save folder,
and `debug_camera_load` puts the camera back there. Map scripts can't call
either.

In the menus, the mouse moves a pointer:

- The item below the pointer gets the focus.
- A left click selects the item. On a setting with values, a click on the
  left or right half changes the value. On a button in the key of a screen
  (for example "B = Back"), a click pushes that button.
- On the on-screen keyboard (a profile's name), a left click presses the
  key below the pointer, or pushes the "B =BACK" or "A =ENTER" legend.
- A right click goes back.
- The mouse wheel moves through the items.

The keyboard also operates the menus, with keys of its own: the arrow keys
(and W, A, S, D) move, space or enter selects, escape or backspace goes
back (escape resumes the game from the pause menu), delete deletes. F1 is
the controller's Back and F2 its Start, Tab is Y, C and Q are the black and
white buttons, and X is the right trigger (Online Games' sort). When the game continues, the mouse aims again. A mouse button that you hold from the menu does not fire until
you push it again.

## Menus

The menus are the PC version's (Halo Custom Edition's): its main menu and
every screen it leads to (campaign, profiles, multiplayer with its server
browser, direct IP and server setup, the gametype editor, and the profile's
settings: controls, gamepads, mouse, audio, video, network and colour),
laid out as it has them. Their pictures are the high-res redraws; the few
that are not yet (3D renders, screenshots) are drawn from the Xbox's own
menus where it has the same, else a placeholder, listed in
`port/assets/menus/NON_HANDDRAWN.md`.

The campaign is wired: Campaign, on player 1's profile (the one last used),
continues its saved game, starts a level it has reached at a difficulty (New
Game), or loads or deletes any profile's saved game (Load Game). The
multiplayer screens are wired too: the Server Browser, the map and game type
lists, Server Setup and its START GAME. Direct IP joins a game by its address
(`port/linux/game/direct_join.c`; the Chupathingy menus open it with X on
System Link). A few of the PC version's functions still do nothing here,
such as the Server Browser's filter settings
(`port/assets/menus/UNWIRED.md`). The
screens open, close and move between each other as the PC version's.

`display.menus` chooses one of two menu sets:

- `"chupathingy"` (the default): the Xbox's menus and look with Halo PC's
  screens added where they help, as one set: PROFILES, SETTINGS (Controls,
  Gamepads, Mouse, Audio, Video, Network Setup and Privacy) and QUIT on the main
  menu, the settings pages laid out as the Xbox's screens with its B/A/Y
  prompts, SETTINGS and the host's END GAME in the pause menu, Online Games
  in MULTIPLAYER, and the Xbox's question box for the clipboard invite
  (`port/assets/menus/chupathingy`).
- `"xbox"`: the Xbox's menus, as close to the console as can be, with only
  what this port needs added (Online Games, joining, the host's END GAME,
  the essential prompts).

The Gearbox menus (Halo PC's, `"gearbox"` or the older `"pc"`) were a third
set until 0.9.1. They were retired as a menu set: a file that names them gets
the Xbox menus, the game says so once ("Gearbox menus were retired. You're on
the Xbox menus now. MENU STYLE is in the Guide.") and writes `"xbox"` in its
place. The Delta Guide's SETTINGS has MENU STYLE, and the Xbox menus' EDIT
PROFILE SETTINGS has MORE SETTINGS, which opens it there.
Their screens stay in `port/assets/menus/ce`: the Chupathingy menus are built
from many of them, and the rest are kept for extra screens.

To host the campaign online instead: Multiplayer > CREATE GAME > INTERNET,
switch the chooser in the map list's top row to SINGLEPLAYER, pick a level
and a difficulty, then Server Setup.

Multiplayer > CO-OP CAMPAIGN is the Xbox's cooperative play, which the PC
version does not have: two players on this computer play the campaign in
split screen. Player 1 is the player who chose it, on the current profile.
Player 2 then chooses a profile with their own controller (a gamepad), and
New Game's levels are those either profile has reached. Either player's
controller chooses the level and the difficulty. A co-op game does
not continue a saved game of one player.

Network games have split screen too: up to 4 players on each computer. In
the game lobby, another controller presses START to join, and the new
player's profile is chosen on the ADD PLAYER screen that opens (with any
controller). With one gamepad, choose the lobby's ADD PLAYER button first:
until then that gamepad shares controller 1 with the keyboard. Two players on one profile get different names from the host. A
player's B in the lobby leaves the game alone, and the last player of the
computer leaves it for all of them. In the game, each player's pause menu
opens on their part of the screen, and its LEAVE GAME is theirs: their part
of the screen stays until the game ends. A game under way shows its own
screen before JOIN GAME, with ADD PLAYERS (or another controller's START):
whoever led the way there, on a gamepad or the keyboard and mouse, is
player 1 and already in the top-left quarter. Each other player presses A
in their quarter and picks a profile; B in a filled quarter takes that
player out. A on a picked quarter goes back, and JOIN GAME brings them all
into the game.

With the PC menus, the pause menu (escape) has SETTINGS after RESUME GAME,
which opens the profile's settings: in the campaign the game stays paused,
in a multiplayer game it goes on. A multiplayer game's host also gets END
GAME, which ends the game as its time limit does: the players stay, and
after the carnage report the host picks the next map and gametype (PICK
GAME). LEAVE GAME of the host still ends the game for everyone. The buttons
go into the map's own pause menu, so the buttons of a custom map stay. The
Xbox's pause box is drawn as it is, its middle longer to hold them; a custom
map's box keeps its size, and what is below its list moves down. The few
pictures of the settings that come from the main menu's map are not drawn
there.

With the Xbox's menus, the host of a multiplayer game (one hosted from this
computer, not a dedicated server) gets END GAME in the pause menu too, after
RESUME GAME: RESUME GAME, END GAME, LEAVE GAME. It ends the game as with the
PC menus, and the Xbox's postgame screens then pick the next game. Other
players' pause menus are as the Xbox's.

The menus are XML files in `port/assets/menus` (`tools/ce_menus.py` writes
them from the PC version's tags), which the game contains. To change them,
put files in a `menus` folder next to `config.toml`: a file with the same
path replaces one of the game's, and another `.xml` file is added.
`port/assets/menus/README.md` describes the files. If a file has a problem,
the game uses the Xbox's menus and the log names the file, the line and the
problem.

### Vehicles on Halo PC maps

On a Halo PC (Custom Edition) map, the game puts the vehicles where Halo PC
puts them. Each vehicle of such a map has a list of the gametypes that it is
for (slayer, capture the flag, king of the hill, oddball), with two marks for
each gametype: the vehicle is there by default, or the vehicle can be there.

- The gametypes of the game (their vehicle setting is Warthogs) and the
  setting `Default` put all the vehicles that are there by default for the
  gametype. These are the vehicles of the map, also the vehicles that only
  this map has (a jet, a walker).
- The settings Ghosts and Scorpions put only the vehicles of that type that
  can be there.
- With a number for each type, the game puts that number of each type, at
  the places of the vehicles that can be there. A vehicle that only this map
  has is there when it is there by default.
- The setting None puts no vehicles.
- A vehicle that the script of the map makes is always made.

For only Warthogs on such a map, set the number of each type in the gametype
editor.

`HALO_HS_DUMP=1` writes the scripts of a map to the standard error stream
when the map loads. `HALO_NETWORK_TEST_BANSHEES=<n>`,
`HALO_NETWORK_TEST_VEHICLES=<set>` and `HALO_NETWORK_TEST_WEAPONS=<set>` set
the vehicles and the weapons of a test game (`game/network_test.c`).

## Settings

The settings are in `config.toml` next to the executable
(`build/linux/config.toml`). At the first start, the game writes the file
with a comment for each setting and its default value, commented out:

```toml
[display]
# ...
# Which menus to use: "chupathingy" or "xbox".
# Put your own menus in a menus folder next to config.toml.
# Restart Chupathingy after a change.
# menus = "chupathingy"
```

A setting that is commented out follows the default of the version that
runs, so a new version with a different default changes it. To choose a
value, remove the `# ` at the start of the line and change the value. Only
the settings that you (or the Settings menu) change are lines without `#`;
those stay as they are, also if a later version changes the default. To get
the default values again, delete the file.

The game reads the file once, when it starts: restart the game after you
edit it. The volumes (`audio.volume`, `audio.music_volume`,
`audio.effects_volume`) are the exception: a change to them saved while the
game runs applies within a second. If a key is not correct, or a value has the wrong type, the game
writes the line to the log and uses the default value. If a line has a
mistake that TOML cannot read, such as a word without quotes (`menus = pc`
for `menus = "pc"`) or `True` for `true`, the game skips that line, reads
all of the others, and the log names the line and the likely fix. If you
change the value of a line but do not remove its `# `, the line does
nothing, and the log names it. Words such as `"borderless"` can be in any
case; a word that a setting does not know is in the log, with what the game
uses in its place. The Settings menu (Controls, Display, Audio and Online)
changes the useful settings, writes them into the file (only their lines
change: the line of a setting at its default loses its `#`) and applies
them at once, but `audio.enabled`, and `display.menus` from the next main
menu. A new version adds its new settings to the file, commented out.

Earlier versions wrote every setting as a value. The first start of this
version updates such a file once (`config_version = 2` at the top
marks it): a setting that holds the default of this version is commented
out, so that it follows the default. A setting with another value stays,
also the default of an earlier version (`"xbox"` for `display.menus`, the
default before 0.8.0), which you may have chosen; the log names it. (The
default before 0.5.2b, `"pc"`, was the Gearbox menus, which are now the
Xbox menus, with a one-time notice.) The log has one
line that tells how many lines changed.

A version from before `config_version`, run on a file of this layout, adds
each commented-out setting again as a value at its own default, so that the
file holds the setting twice: `# key = default` and `key = value`. Such a
value is taken out (with the comment the older version wrote above it) only
when the player answers "Use the new settings" to the question below; "Keep
mine" leaves it, and a value that is no default stays in either case.

When a version changes the default of settings that a `config.toml` has
untouched (commented out, or not there), the game asks once, before the
window opens, in a message box on the desktop and on Android: "Use the new
settings" or "Keep mine" (Return and Escape). It lists the changes in words
(smoother edges, sharper shadows, the Chupathingy menus, on Android a
larger audio buffer, since 0.8.1b a fixed port for hosting, UDP 2302, a
hosted game starting alone and Headphone 3D). Until it is answered, the settings keep their old values and
the file is left as it is. "Keep mine" writes the old values into
`config.toml`; "Use the new settings" lets them follow the new defaults. The
answer is `game.defaults_answered` (the number of the last set of changes
asked about); the question does not come again for those, and a later
version asks only about its own changes. A new
`config.toml` has the new defaults and is not asked. A run without anyone to
answer (a hidden window, a test) logs the question and keeps the old values.
The dedicated server never asks and keeps its own defaults.

Each setting has an environment variable. The environment variable changes
the setting for one start of the game. It has priority over the file.

| Setting | Default | Environment variable | Function |
| --- | --- | --- | --- |
| `display.mode` | `""` | `HALO_DISPLAY_MODE` | `"fullscreen"`: the display, taken at the mode of `display.resolution` (the nearest the display has), or at its desktop mode. `"borderless"`: a window over the whole desktop, whose mode does not change. `"windowed"`: a window of `display.window_size`. Empty: `display.fullscreen` decides (`true`: borderless). When it is set, `display.fullscreen` is ignored, and the log says so if both are set. F11 changes between the window and the fullscreen mode. Video Setup sets it. |
| `display.fullscreen` | `true` (macOS: `false`) | `HALO_FULLSCREEN` | `true`: borderless, as `display.mode = "borderless"`. `false`: a window, as `display.mode = "windowed"`. Used only when `display.mode` is empty. |
| `display.resolution` | `"native"` | `HALO_RESOLUTION` | What fullscreen and borderless draw at: `"native"`, the display's own resolution, or `"<width>x<height>"`, such as `"1920x1080"`, 640x480 or more. Fullscreen sets the display to it. Borderless draws at it and scales the picture to the display, where the display has room for it. The picture has 480 lines of the game and the width of the resolution's shape. A window draws at its own size instead. Video Setup's Resolution sets it, from the display's modes; it shows with Fullscreen and Borderless. |
| `display.refresh_rate` | `0.0` | `HALO_REFRESH_RATE` | Fullscreen's refresh rate in Hz: the display's mode nearest it, at `display.resolution` (or the display's own size). `0`: the display's own rate. Only Windows and X11 can change it. Wayland, XWayland, gamescope, macOS and Android keep their own rate. Borderless and windowed keep the desktop's. The log names the mode taken. config.toml only. |
| `display.resolution_scaling` | `"native"` | `HALO_RESOLUTION_SCALING` | `"native"`: the game draws at the resolution of the window, or of the display (or `display.resolution`) fullscreen. `"original"`: the game draws the 640x480 picture of the Xbox and scales it up to the window or the display, whatever `display.mode` is. Video Setup sets it. |
| `display.window_size` | `""` | `HALO_WINDOW_SIZE` | The size of the window, as `"<width>x<height>"`, such as `"1920x1080"`, 640x480 or more. You can change the size of the window; the game's picture takes its shape. Empty: `display.window_scale` decides. Video Setup's Window Size sets it, from sizes of each shape (4:3, 16:10, 16:9 and 21:9) that fit the desktop; it shows with Windowed. |
| `display.window_scale` | `2` | `HALO_WINDOW_SCALE` | Used when `display.window_size` is empty: the size of the window, as a multiple of 640x480. |
| `display.vsync` | `true` | `HALO_NO_VSYNC=1` sets `false` | `true`: each frame waits for the display. |
| `display.skip_intro` | `false` | `HALO_SKIP_INTRO` | `true`: skip the intro movie on startup and load straight into the main menu. In SPV3 mode it skips SPV3's own startup movie (`attract.bik`). |
| `display.vrr` | `"off"` | `HALO_VRR` | For a variable refresh display: `"on"` shows the frames with vsync and holds them 3 a second under the refresh rate (`display.max_fps` where lower), `"auto"` only where gamescope or a Linux display's DRM output says VRR is active (`port/linux/src/vrr.c`), `"off"` as before. The choice and its reason are logged as they change. |
| `display.max_fps` | `0` | `HALO_MAX_FPS` | The most frames each second. With vsync on, a limit under the display's refresh rate holds too: OpenGL gives the window a swap interval of 2 to 4 where the limit divides the refresh rate (60 at 120 Hz; not with SDL's Wayland driver or `present_mode = "adaptive"`), and the clock keeps it elsewhere and with bgfx; a limit at or over the refresh rate is the display's rate. `0`: twice the display's refresh rate (on Android, 120). `-1`: no limit, which can hang some Intel graphics (Raptor Lake), resetting the desktop's graphics too, and heats a phone. Under gamescope (the Steam Deck's Game Mode) with OpenGL, a limit at the display's refresh rate is given to the window as vsync, so the frames stay in step with the display and don't judder. A whole fraction of it (30 at 60 Hz) works the same way with SDL's x11 driver. With the Wayland driver the clock keeps the limit, because SDL takes any interval above 1 as 1 there. The log says when this applies. Everywhere else, and with bgfx, the clock keeps the limit as before. |
| `display.stats_log` | `false` | `HALO_STATS_LOG` | `true`: a line a second in the log with the frame rate (`fps=` the frames drawn, `shown=` the ones that went to the window), the mode, the map, the renderer and the size of the 3D view (`STATS fps=120.2 shown=120.2 mode=Slayer map=bloodgulch gpu="Adreno (TM) 735" res=1068x480`), for a bug report or to compare two builds. Nothing is drawn and nothing is sent. |
| `display.anti_aliasing` | `"msaa2x"` on 64-bit computers, `"off"` on 32-bit ones, Android and the server | `HALO_ANTI_ALIASING` | The smoothing of jagged edges, which the Xbox did not have. `"off"`: none, as on the Xbox. `"fxaa"` or `"smaa"`: a pass over the 3D view after the game draws it. The HUD and the menus stay sharp. SMAA is the sharper and costs more. `"ssaa2x"`: the game draws at two times the resolution in each direction (at most the GPU's largest texture), and the picture is scaled down. The GPU does four times the work. Not with `display.resolution_scaling = "original"`. `"msaa2x"`, `"msaa4x"` or `"msaa8x"`: each pixel of the 3D view has that many samples (at most the GPU's). On Android, `"smaa"` gives FXAA and `"ssaa2x"` none. A change applies from the next frame. Refer to "Anti-aliasing" in "What operates". |
| `display.renderer` | `"gl"` | `HALO_RENDERER` | What draws the game. `"gl"`: OpenGL. `"bgfx"`: a test renderer under the same D3D8 interface, chosen on the RENDERER row of the display settings (OPENGL (DEFAULT), VULKAN (BGFX, TESTING), METAL (BGFX, TESTING), D3D11 (BGFX, TESTING), D3D12 (BGFX, TESTING), OPENGL (BGFX, TESTING)) and after a restart: Metal on macOS, Vulkan on Windows and Linux. On Windows, `"d3d11"` draws with Direct3D 11 instead, for testing on computers whose Vulkan is missing or bad, and `"d3d12"` with Direct3D 12 (the same shaders as Direct3D 11's); when chosen each falls back to bgfx's OpenGL, then OpenGL. On Windows and Linux, `"bgfx-gl"` draws with bgfx's own OpenGL backend (OpenGL 4.3 or newer), for testing; it falls back to OpenGL too. With `"bgfx"` on Windows, a Vulkan that does not start (or that `display.vulkan_blocklist` skips, or whose last start closed early) is replaced by Direct3D 11 for that start, then bgfx's OpenGL, then OpenGL; on Linux such a Vulkan goes to bgfx's OpenGL, then OpenGL, and elsewhere (FreeBSD, Android) to OpenGL. It is in every 64-bit desktop build (macOS, Windows x64, Linux x64, FreeBSD) and, to test, the Android build (see the Android README); not the 32-bit builds or consoles. If bgfx can't start (no working Vulkan driver, say), the game says so in the log and draws with OpenGL instead. The log names the backend and the GPU. Known differences: `display.crt_filter` is bgfx only, and with Vulkan, Direct3D 11 or Direct3D 12 and MSAA on, OpenSauce post-processing effects that need depth don't draw. Read at start-up. |
| `display.metal_asked` | `false` | `HALO_METAL_ASKED` | macOS only. Set by the game after it asks once, at start-up, whether a player on Metal (`display.renderer = "bgfx"`, which 0.9.1's setup screen offered with no testing mark) wants to switch back to OpenGL. Yes writes `"gl"` and the game draws with OpenGL from that start; No keeps Metal. A player already on OpenGL gets the flag without a question, so choosing Metal later asks nothing. |
| `debug.gpu_flush_draws` | `-1` | `HALO_GPU_FLUSH_DRAWS` | Flush the GPU's pipeline every this many draws. `-1`: every 3 on Intel graphics with Mesa's driver, which can otherwise hang in the game's long runs of small draws and reset the desktop's graphics too. `0`: never. |
| `debug.gpu_visibility_readback` | `"auto"` | `HALO_GPU_VISIBILITY_READBACK` | How the lens flare and light glow tests get their results. `auto`: read on the CPU, except on NVIDIA's driver, which copies them into a mapped buffer. AMD's driver loses results that way (no sun flares or light glows). `cpu` or `buffer` forces one. |
| `debug.door_portals_log` | `false` | `HALO_DOOR_PORTALS_LOG` | Logs the level portals each door covers when it is paired with them (`source/objects/door_portals.c`). |
| `debug.time_code` | `false` | `HALO_TIME_CODE` | Draws the time code the cutscene scripts turn on (`time_code_show`): the ticks since it started, in the top-left corner, as Bungie's tools showed it. The Xbox's game never drew it. |
| `display.interpolation` | `true` | `HALO_INTERPOLATION` | `true`: one frame for each refresh of the display. `false`: 30 frames each second, as on the Xbox. Video Setup's Frame Rate sets it (30 (Xbox) is `false`, the others `true`). Refer to "Frame rate". |
| `display.direct_camera` | `true` | `HALO_DIRECT_CAMERA` | `true`: in first person, on foot, the view points where the player aims in each frame, not where the last tick left it. Refer to "Frame rate". Not in Video Setup: config.toml only. |
| `display.field_of_view` | `70.0` | `HALO_FIELD_OF_VIEW` | How wide the first-person view is, in degrees across a 4:3 picture: `70`, as on the Xbox, from `50` to `120`. On a wider screen the view shows more at the sides, as before. Zoomed in, the view is the Xbox's own (a 2x scope shows what it shows at `70`), so the scope's reticle and marks line up with the world as on the Xbox. Only the first-person view changes: cutscenes, the third-person views and the game itself (aim, auto-aim, what each machine sends) do not. Video Setup's Field of View sets it in the menus. |
| `display.viewmodel_field_of_view` | `0.0` | `HALO_VIEWMODEL_FIELD_OF_VIEW` | How wide the first-person weapon and arms are drawn, in degrees as `display.field_of_view`: `0` (the default) follows `display.field_of_view`, as before; `50` to `120` draws them at that width whatever the view's, so a wide view does not stretch them. `70`: the weapon as on the Xbox. Drawing only. |
| `display.vehicle_field_of_view` | `0.0` | `HALO_VEHICLE_FIELD_OF_VIEW` | The view's width in a vehicle's seat (driver, gunner or passenger, first or third person), in degrees as `display.field_of_view`: `0` (the default) keeps it as before: a first-person seat follows `display.field_of_view` and a third-person one keeps the game's own; `50` to `120` sets its own for both. Getting in or out eases the view between the two over half a second. Death, cutscenes and scripted cameras keep the game's own. Drawing only. Video Setup's View has Vehicle FOV. |
| `display.reticle_scale` | `1.0` | `HALO_RETICLE_SCALE` | The reticle's size, `0.5` to `2.0`: `1.0` is the Xbox's. On top of `display.reticle_scales_with_fov`. Video Setup's View: Reticle Size; the Guide and the setup screen have it too. |
| `display.crosshair_position` | `"retail"` | `HALO_CROSSHAIR_POSITION` | Where a player's aim point and crosshair are drawn. `"retail"`: the middle of the title-safe frame, as on the Xbox (in split screen, the middle of the view with `display.hud_safe_zone` other than `"xbox"`). `"lowered"`: a tenth of the view's height below its middle. The view's frustum moves with it (off-center, as a tiled screenshot's), so what is aimed at stays under the crosshair; nothing about the game or the shots changes. In first person and vehicles. While zoomed the view snaps back to centered (by design, as Halo 3 does), so the scope is drawn in the middle; nor in a cutscene. Not on the original Xbox. The Guide and the setup screen: Crosshair. |
| `display.hud_safe_zone` | `"auto"` (consoles: `"xbox"`) | `HALO_HUD_SAFE_ZONE` | How far the HUD sits from the screen's edges. `"xbox"`: the title-safe frame, 48 columns and 36 lines in from a 640x480 screen's edges (a wider screen's columns as much wider), as on the Xbox; in split screen each view's HUD is laid out in its share of that frame with 4 pixels next to the lines between views, so it sits far from the screen's edges and close to the middle (the retail Xbox's compute_window_bounds does the same). `"pc"`: 8 in, as Halo PC. `"auto"` (the default on the desktop and Android): the Xbox's in a game alone, Halo PC's in split screen. Two numbers, `"24 18"`: the columns and lines, 8 to 48 and 8 to 36. In split screen, other than `"xbox"`, each view's window (its size kept) is put in the middle of its view (compute_window_bounds) and its HUD sits the same distance in from each of the view's edges, so its crosshair, aim, first-person weapon and timer are in the view's middle and every view looks the same; `"xbox"` keeps the Xbox's lopsided views. Drawing only: the game and what is sent are the same. `display.crosshair_position = "centered"`, which did this for the crosshair alone, is retired: a file with it gets `"retail"`, and `"xbox"` here becomes `"auto"`, said in the log. Local only. The range and the two-number form follow Chimera's `chimera_safe_zones` (SnowyMouse). The consoles (the original Xbox, the Xbox 360, the Wii U, the Switch) default to `"xbox"`: TVs overscan, and tighter margins can push the HUD off the picture. Also on the original Xbox, in config.toml. |
| `display.mcc_hud_safe_zone` | `false` | `HALO_MCC_HUD_SAFE_ZONE` | `true`: an MCC map's corner and edge-center HUD elements sit in `display.hud_safe_zone`'s frame, as a stock map's corners do. `false`: MCC's own frame, nearer the screen's edges. Interface: MCC Safe Zones. Desktop and Android (no MCC maps on the consoles). |
| `display.first_person_weapon` | `true` | `HALO_FIRST_PERSON_WEAPON` | `false` hides your weapon and arms in first person. Drawing only: they still animate, light and fire as before. Video Setup's View: Weapon Model; the Guide and the setup screen have it too. |
| `display.reticle_scales_with_fov` | `true` | `HALO_RETICLE_SCALES_WITH_FOV` | `true`: the weapon's reticle is drawn smaller in a wider `display.field_of_view` and larger in a narrower one, as the world is, so it still covers the weapon's spread. At `70`, the Xbox's, it is the Xbox's size. Only in first person; while zoomed, the scope's picture (its mask, ticks, brackets and zoom label) keeps the Xbox's size, so its parts stay together. `false`: the reticle keeps the Xbox's size at any field of view. Video Setup's Reticle Follows FOV sets it. |
| `display.far_clip_distance` | `1024.0` | `HALO_FAR_CLIP_DISTANCE` | How far the world is drawn, in world units: `1024`, as on the Xbox, up to `10000`. Raise it on large maps that cut off in the distance (Extinction, Hugeass). It is a floor under the map's own far clip, so it holds across map loads and joins, in single player and multiplayer; scripts and `init.txt` can raise the clip further but not below it. Only the picture changes: the game itself, what each machine sends and the near clip do not. Fog can still end the view sooner. Depth precision at a distance gets coarser as the value grows (about 9 units at 3000, 95 at 10000), so distant overlapping surfaces may flicker at the largest values. |
| `display.custom_edition_far_clip` | `true` | `HALO_CUSTOM_EDITION_FAR_CLIP` | `true` (the default) draws Custom Edition and HaloMD maps (OpenSauce ones too) to 2250 world units, as Chimera draws every map; `false` keeps 1024, as Halo PC did. It is a floor like `display.far_clip_distance`, and the larger of the two wins. The Xbox's own maps are never changed. Only the picture changes. |
| `display.match_timer` | `"off"` | `HALO_MATCH_TIMER` | A multiplayer game's clock on screen. `"remaining"`: the time left, or the time played when the game has no time limit, so it shows on every server. `"elapsed"`: the time played. `"off"`: the time left shows only on the scoreboard (hold BACK, or tab), as on the Xbox. An older `true` reads as `"remaining"` and `false` as `"off"`. |
| `display.match_timer_position` | `"top"` | `HALO_MATCH_TIMER_POSITION` | Where the match timer goes: `"top"` (centered at the top of the view) or `"bottom_right"` (the view's bottom right corner, like later Halo games). Each split-screen player gets their own. |
| `display.high_res_hud` | `true` | `HALO_HIGH_RES_HUD` | `true`: the HUD (meters, counters, panels and their outlines, the motion sensor, reticles, waypoints, scopes) is drawn from the high-res assets in `port/assets/hud`, 8x the size of the maps' bitmaps. The bitmaps with English text keep the maps' own. `false`: the maps' own bitmaps. |
| `display.title_font` | `"classic"` | `HALO_TITLE_FONT` | The font of the menus' titles, with `display.high_res_text` on. `"classic"`: Chupathingy Titles, Newtown respaced to sit where Halo's titles do, so the titles look like Halo's own. `"cyborg"`: Cyborg Interface Gothic, the menu text's font. It covers the Xbox menus' title pictures, the titles our menus add (`port/assets/menus/ce/port`, or `ce/port_cyborg`) and the overlay screens' titles (Online Games, the Delta Profile, the setup screen). A change shows at once. On Text in Video Settings, and in the setup screen. The consoles have `"classic"` only (`HALO_CONSOLE_NO_TITLE_CHOICE`). `"halo"`: the screens' titles in Halo's own lettering, made on your machine from your own `ui.map` by the title tool (`src/title_tool.c`) and kept in memory, nothing saved or shared; the main menu's items, the carnage report and our own titles stay classic, as does any title your `ui.map` doesn't have as the English maps do. |
| `display.high_res_text` | `true` | `HALO_HIGH_RES_TEXT` | `true`: the menus' and HUD's text is drawn with the fonts in `port/assets/fonts` (Cyborg Interface Gothic, in place of the maps' Interstate) at the resolution the game draws at, laid out as before, and the menus' titles are drawn from the high-res pictures in `port/assets/titles` (or `port/assets/titles_cyborg`: `display.title_font`). `false`: the maps' bitmap fonts and titles. It covers the game's own text only: the Server Browser and the moderation overlays use the system's fonts in any case. The console (the `~` key) is drawn in Hack Bold (`port/assets/fonts`), a little smaller, with it on. For the blocky look of the Xbox, also set `display.resolution_scaling = "original"`. |
| `display.high_res_text_fields` | `true` | `HALO_HIGH_RES_TEXT_FIELDS` | With `display.high_res_text`: `true` draws each letter from a multi-channel signed distance field (`port/third_party/msdfgen`), made once at 48 texels to the em (a font's ASCII and Latin-1 letters ahead, on a worker thread, as the font loads; any other letter as it is first drawn, within a slice of the frame's time or else by the worker, the letter drawn rasterized meanwhile) and decoded by the pixel shader, so the text is sharp at any size and any resolution and nothing is made again when the window's size changes; the menus, the HUD, the console and the chat alike, and a player's own font too. `false`: the letters rasterized for the window's size, as before. The original Xbox draws the maps' own fonts, and a console's own renderer keeps the rasterized letters. Based on work by goatbutt and the OpenH1 team. |
| `display.console_style` | `"dropdown"` | `HALO_CONSOLE_STYLE` | The console (the `~` key). `"dropdown"`: a deep navy panel that slides down from the top of the screen, `display.console_height` of it, and works like a shell. Its prompt is `name@chupathingy:map $` (your profile's name, the map or `menu`; the host part is left out below 1000 pixels wide). You type commands as words: `game_speed 2`, `sv_say hello there` (a command whose last value is text takes the rest of the line), quotes for text, and a call inside parentheses as a value; `(game_speed 2)` still works (`port/linux/game/console_shell.c`). `clear` or Ctrl+L clears it, `help` lists the commands, `help <command>` shows one, `!!` runs the last command again, Ctrl+R searches the history, Ctrl+A, Ctrl+E, Ctrl+U and Ctrl+W edit as in bash, and Tab completes as zsh does (what the candidates share, then a list in columns, then each in turn). It keeps every line since the game started (PgUp, PgDn and the mouse wheel scroll it), wraps long lines, echoes each command after its prompt, and words the script compiler's errors as a shell does (`game_speed: needs 1 value (usage: game_speed <number>)`, `chupathingy: command not found: sv_ (did you mean sv_say?)`), in red, with warnings in amber. `"classic"`: the Xbox's console, its prompt, lines and words as retail, with Home, End, Ctrl+Left, Ctrl+Right and the clipboard. With `display.high_res_text` on, its text is Hack Bold, a little smaller. Either style keeps its commands across restarts (the save root's `private/console_history.txt`) and a controller's B or Back closes it. The game keeps running underneath. Video Setup's Interface has Console. The original Xbox keeps its own console. |
| `display.console_height` | `0.45` | `HALO_CONSOLE_HEIGHT` | How much of the screen's height the drop-down console covers, `0.2` to `0.9`. |
| `display.high_res_font` | `""` | `HALO_HIGH_RES_FONT` | The player's own font file (`.ttf` or `.otf`) for the high-res text and the menu text of Online Games, in place of the built-in fonts (`port/assets/fonts/fonts.json`). A relative path is in `data/fonts/` in the data root (a path that leaves that folder is refused); an absolute path is used as it is. A file that is missing or is not a font is logged, and the built-in font is drawn. A change applies while the game runs. |
| `display.high_res_font_large` | `""` | `HALO_HIGH_RES_FONT_LARGE` | As `display.high_res_font`, for the large text only (the font tags with the role `large` in `fonts.json`: `ui\large_ui`, `ui\interstate`; Online Games' large menu text). Empty: `display.high_res_font`. |
| `display.hdr` | `false` | `HALO_HDR` | `true`: the back buffer that the 3D view is drawn into holds half floats (`GL_RGBA16F`) in place of 8 bits a channel, so that the light the game adds up (blended lights, glows, fog, particles) is kept past white in place of being clipped, and the glows the game draws in [0, 1] though they stand for light (teleporters, light fixtures, energy shields, plasma bolts, the weapon's displays, a flashing meter, the motion tracker's blips) go past white. Before the HUD and the menus, a tone mapping pass brings it back into the display's range (`display.hdr_tone_mapping`). The HUD and the menus do not change, and with it off nothing does. A change applies from the next frame. HDR in the display settings; HDR SETUP has the rest. Desktop only. Refer to "HDR" in "What operates". |
| `display.ray_tracing` | `"off"` | `HALO_RAY_TRACING` | Opt-in: a Vulkan side path beside OpenGL on the same GPU (`VK_KHR_ray_query`, shared images through `GL_EXT_memory_object_fd`): `"shadows"` the sun's shadows of the objects (in place of their projected ones), `"ao"` and ray-traced ambient occlusion and reflections (shaded from the screen). Against the level's render geometry and the objects' render models as drawn (skinned on the GPU, refit each frame; alpha-tested surfaces by their texture's alpha); `HALO_RT_GEOMETRY=collision` traces round 1's collision geometry instead. RAY TRACING on Video Setup's and the Guide's MODERN LIGHTING pages, live (UNAVAILABLE while bgfx draws; not shown without ray queries); `display.ray_tracing_quality` its cost. `src/posix_modern_lighting_rt.c`. Drawing only. |
| `display.glow`, `display.glow_intensity`, `display.glow_threshold` | `"off"`, `0.45`, `0.6` | `HALO_GLOW`, `HALO_GLOW_INTENSITY`, `HALO_GLOW_THRESHOLD` | Opt-in: `"on"` a seven-level bloom from the threshold (linear light; past white with `display.hdr`), so that lights, self-lit surfaces, plasma and muzzle flashes glow; `"shafts"` and the sky's light streaked toward the sun (OpenGL only: bgfx draws it as `"on"`). OpenGL (`src/modern_lighting.c`) and bgfx (`src/d3d8_bgfx.inl`'s `bg_glow`). |
| `display.lighting_unit_floor` | `0.8` | `HALO_LIGHTING_UNIT_FLOOR` | The online brightness floor: in a network game the darkest `display.ray_tracing` may make a player's, a vehicle's or a projectile's pixel (0.5 to 1.0). |
| `display.hdr_output` | `false` | `HALO_HDR_OUTPUT` | With `display.hdr`, `true`: HDR goes to a display that has it (the operating system's HDR must be on: on Windows, "Use HDR"). The `bgfx` renderer makes an HDR10 swap chain (RGB10A2, SMPTE ST 2084; Direct3D 11, Vulkan and Metal); OpenGL asks for a floating-point window (scRGB), read at start. The tone mapping then goes up to the display's headroom over paper white, and the light past white is shown brighter than white. Without an HDR display the picture is as with `false`; an OpenGL driver without such a window gets an 8-bit one. With NVIDIA's driver on Windows, OpenGL needs the NVIDIA Control Panel's "Vulkan/OpenGL present method" at "Prefer layered on DXGI Swapchain", or a fullscreen window turns black, then oversaturated: `bgfx` is the better route. |
| `display.hdr_tone_mapping` | `"neutral"` | `HALO_HDR_TONE_MAPPING` | With `display.hdr`, the curve that brings the light into the display's range. `"neutral"`: the picture is as without HDR up to the knee (80% of white on an SDR display; white itself on an HDR display), and the light past it rolls off to the peak in place of being clipped. `"aces"`: the ACES filmic curve (Narkowicz's fit), with more contrast and darker shadows. `"reinhard"`: the extended Reinhard curve on luminance, softer and darker. |
| `display.hdr_exposure` | `1.0` | `HALO_HDR_EXPOSURE` | With `display.hdr`, the light of the 3D view is multiplied by this before the tone mapping, from `0.25` to `4.0`. |
| `display.hdr_paper_white` | `0` | `HALO_HDR_PAPER_WHITE` | With `display.hdr_output`: how bright the game's white (surfaces, the HUD, the menus) is on the HDR display, in nits, `80` to `500`. `0` is the display's own SDR white as the system reports it (Windows' SDR content brightness; 203 nits where it says nothing). HDR BRIGHTNESS in HDR SETUP. |
| `display.hdr_peak` | `0` | `HALO_HDR_PEAK` | With `display.hdr_output`: the brightest highlight, in nits, `400` to `10000`. `0` asks the display (its headroom over its SDR white). HDR PEAK in HDR SETUP. |
| `display.hdr_ui_nits` | `0` | `HALO_HDR_UI_NITS` | With `display.hdr_output`: the white of what is drawn over the tone mapped view (the HUD, the menus, the screen flashes), in nits, `80` to `500`, never brighter than the peak. `0` is the paper white's: the picture as before. HUD BRIGHTNESS in HDR SETUP. |
| `display.look` | `"chupathingy"` (the original Xbox: `"xbox"`) | `HALO_LOOK` | How the game looks. `"chupathingy"`: every setting at its own default, the best this port draws. `"xbox"`: the original game's look, which gives the settings it names the Xbox's values where config.toml and the environment don't set them: `display.shadow_resolution` 128, `display.light_effects` `"off"`, `display.doors_block_light` false, `display.scoreboard_background` false, `display.high_res_hud` false, `display.high_res_text` false and `display.hud_safe_zone` `"xbox"` (each where the build has it). A value set by hand wins, and a `[tuning]` preset's value comes before the look's. Drawing only. Video Setup's LOOK. Refer to "Look" in docs/settings.md (`config_look_apply` in `port/linux/src/port_config.c`). |
| `display.shadow_resolution` | `256` (the server: `128`) | `HALO_SHADOW_RESOLUTION` | The size of the maps that the shadows of the objects are drawn in, in pixels each way: `128`, `256`, `512` or `1024` (other values go down to one of these). The game draws the shadow of each object into a map of 128x128 pixels, blurs it and projects it onto the ground. On a large screen, the edges of these shadows show steps that move when the object moves. A larger map makes the edges smooth; the blur is made wider to match, so the shadows are as soft as on the Xbox. Each doubling adds two passes of the blur. `128`: as on the Xbox. |
| `display.shadow_filtering` | `true` | `HALO_SHADOW_FILTERING` | `true`: the objects' shadows are blurred, as on the Xbox. `false`: they are drawn sharp, which can look good with a larger `display.shadow_resolution`. The console global `rasterizer_shadows_convolution` changes it until the setting changes again. Video Setup's Advanced has Soft Shadows. |
| `display.anisotropic_filtering` | `0` | `HALO_ANISOTROPIC_FILTERING` | Sharper textures on surfaces seen at a slant, such as floors and walls in the distance: `0` (off, as on the Xbox), `2`, `4`, `8` or `16` (other values go down to one of these, and to the most the graphics can do). Applies to the flat textures that have mip levels (not to the cube maps the game looks up by direction); the menus and HUD look the same. |
| `display.full_model_detail` | `false` | `HALO_FULL_MODEL_DETAIL` | `true`: every model (characters, vehicles, weapons, scenery) is drawn with its most detailed geometry at any distance, instead of the simpler versions the game uses for models far away. Drawing only: the game itself is unchanged. `false`: as on the Xbox. |
| `display.menus` | `"chupathingy"` | `HALO_MENUS` | `"chupathingy"` (the default): the Xbox's menus with Halo PC's PROFILES, SETTINGS and QUIT, the settings pages, and Online Games, in the Xbox's look. `"xbox"`: the Xbox's menus, as close to the console as can be, with Online Games. `"gearbox"` (or the older `"pc"`), the retired Gearbox menus: the Xbox menus, said once, then written as `"xbox"`. The Halo PC screens are built from the files in `port/assets/menus` and a `menus` folder next to `config.toml`. A file that sets `"xbox"` (the default before 0.8.0) keeps it. Refer to "Menus". |
| `display.version_watermark` | `false` | `HALO_VERSION_WATERMARK` | `true`: the build's version ("0.7.5a (5c1a363)"), which the main menu shows small and faint in the bottom right corner, is shown there while playing too: handy for screenshots and bug reports. |
| `display.player_names` | `"none"` | `HALO_PLAYER_NAMES` | In multiplayer, whose names are drawn above their heads: `"all"`, `"allies"`, `"enemies"` or `"none"`. Only where the game's host allows it (its `network.allow_player_names`, a dedicated server's `allow_player_names`); a host that says nothing (OpenCE's, an older build) allows none, and a name shows only on the player aimed at, as on the Xbox. An ally's name is drawn above the triangle the game shows over teammates. An enemy's name shows only within the motion sensor's reach, while the enemy is in sight and not camouflaged, so it never shows where an enemy hides. The gametype's motion tracker setting also applies: no names if it shows no players, only allies' if it shows only friends. |
| `display.player_name_scale` | `1.0` | `HALO_PLAYER_NAME_SCALE` | How large the players' names are drawn: `1.0` is three quarters of the size of the HUD's text, from `0.25` to `4`. With high-res text, larger names are rasterized at their size, so they stay sharp. |
| `display.follow_camera` | `"off"` | `HALO_FOLLOW_CAMERA` | In multiplayer, when a dead player's camera follows a living player from behind once the original death camera is done (3 seconds): a teammate in a team game, the killer (or the leader) in a game without teams. LB and RB (Q and E, or the mouse wheel, on the keyboard) switch who, and a "FOLLOWING" line near the bottom says who; it returns to the player's own view on respawn. `"long_waits"`: only when the wait to respawn is long (`display.follow_camera_after`), the player is out of lives or odd man out, or the game type holds spawns until its next round; a short respawn keeps the original death camera. `"always"`: after every death. `"off"`: the original death camera only, as on the Xbox. Only where the game's host allows it (its `network.allow_follow_camera`, a dedicated server's `allow_follow_camera`); a host that says nothing (OpenCE's, an older build) allows none. Split screen: each player's own. |
| `display.follow_camera_after` | `5.0` | `HALO_FOLLOW_CAMERA_AFTER` | For `display.follow_camera`'s `"long_waits"`: how many seconds of the wait to respawn must be left once the death camera is done for the camera to follow someone. |
| `display.powerup_timers` | `false` | `HALO_POWERUP_TIMERS` | `true`: a small line of the HUD's text near the top of the view shows the seconds left on the player's active camouflage, overshield and full spectrum vision while one is on ("CAMO 12   OVERSHIELD 41"). The overshield's time is what is left of it above full: it counts down only in multiplayer, where it drains, so in campaign it shows none. Split screen: each player's own. `false`: none, as the original game. |
| `display.medals` | `false` | `HALO_MEDALS` | `true`: in a multiplayer game, each medal you earn shows as its icon at the end of the kill's line in the HUD's messages ("You killed Sarge" and a Double Kill after it), by the rules of `port/linux/src/medal_rules.h`, with the site's icons (`port/assets/medals`). Medals no kill's line took get a line of their own. A build without the icons (every console build: they need the game list) shows each medal's name as a line instead. Off by default, as Halo shows none; nothing in the game changes. The Delta Guide's SERVICE RECORD has the same switch. Medals are counted for the reports and your service record either way. |
| `display.loading_screen` | `true` | `HALO_LOADING_SCREEN` | Keep the original loading screen (the picture with the glow that crosses it) up for a while when a level loads, as loading from the Xbox's disc did; the port's loads are usually over before it shows. How long is set for each kind of game below; the default is no wait. Press A (Space or Enter on the keyboard) to skip the rest of the wait; a load that is still running finishes first. Also when the level is already loaded (a restart). Never for the main menu or a saved film. `false`: every level loads as fast as it can. |
| `display.loading_screen_campaign_seconds` | `0.0` | `HALO_LOADING_SCREEN_CAMPAIGN_SECONDS` | The least seconds the loading screen stays up when a campaign level loads on this machine alone, split screen co-op too, up to 30. A load that takes longer shows for as long as it takes. `0`: no wait. A value set in 0.8.0's `display.loading_screen_min_seconds` is moved to this setting the first time the game starts. |
| `display.loading_screen_multiplayer_seconds` | `0.0` | `HALO_LOADING_SCREEN_MULTIPLAYER_SECONDS` | The same for every other game: split screen multiplayer, system link, online and network co-op, on a machine that joins and on one that hosts and plays, up to 5: while the loading screen is held, the machine hears nothing from the network, and a host drops a machine it hears nothing from for 15 seconds. Machines already finish loading at their own times. Never on the dedicated server. `0`: no wait. |
| `display.prepare_shaders` | `true` | `HALO_PREPARE_SHADERS` | Make a map's shaders while its loading screen is up, so the game doesn't stop for a moment to make one the first time something new is drawn: a new area, a weapon, an effect. Each map has a list of what it draws: the stock maps' comes with the game (`port/assets/shaders/stock.keys`), and the game keeps every map's own list in `cache/shader_keys`, so a custom map's shaders are ready from its second load on. The loading screen waits up to 5 seconds for them, its glow showing how far they are. What's left is made in play by bgfx's compile threads, or by an OpenGL driver that compiles in parallel; other drivers make it at its first draw, as before. The OpenGL and bgfx renderers; not the consoles yet. `false`: each shader is made when it is first drawn; the map's list in `cache/shader_keys` is still kept, so its shaders are ready once this is on again (and `tools/shader_keys.py` records with it off). |
| `display.join_screen` | `true` | `HALO_JOIN_SCREEN` | While Online Games joins a game or downloads its map, the loading screen (its sweep looped: `game/loading_screen.c`) with what is going on, the download's progress and B to cancel, back to the list (`game/browser_screen.c`). `false`: the small panel and the download dialog over the list. |
| `display.xbox_loading_picture` | `true` | `HALO_XBOX_LOADING_PICTURE` | `true`: the loading screen shows the Xbox's own picture, `xbox_loading.tga` in your maps folder (a PAL disc's `loading.tga` works too; NTSC discs have none), and Chupathingy's own when there is none, as after a manual install without the disc's file. `false`: always Chupathingy's. The setup screen's disc import saves a PAL disc's picture as `maps/xbox_loading.tga`. A picture that is not an uncompressed 24-bit TGA of 320 by 240 is skipped. On the Xbox 360 and the Wii U too; not on the original Xbox, which shows the disc's picture. |
| `display.scoreboard_team_layout` | `"teams"` | `HALO_SCOREBOARD_TEAM_LAYOUT` | How the multiplayer scoreboard (hold BACK, or tab) lists a team game's players. `"teams"`: a column for each team, red on the left and blue on the right. `"score"`: all the players in order of score. With more players than fit, the mouse wheel and Page Up / Page Down scroll the scoreboard. |
| `display.scoreboard_background` | `true` | `HALO_SCOREBOARD_BACKGROUND` | `true`: the multiplayer scoreboard (hold BACK, or tab) has a panel behind its text, for clearer text. |
| `display.scoreboard_icons` | `true` | `HALO_SCOREBOARD_ICONS` | The scoreboard's icons: platform logos and the Delta mark of verified players (SCOREBOARD ICONS in Settings and the Guide). `false`: just names and scores. |
| `display.scoreboard_platforms` | `"auto"` | `HALO_SCOREBOARD_PLATFORMS` | A small logo of each player's platform (Windows, macOS, Linux, Android, Steam Deck, Xbox and so on) before their name on a network game's scoreboard, for players whose client sends it over Delta Peer; other players (OpenCE, retail) get no logo. `"auto"`: shown with the Chupathingy menus only, since the Xbox menus stay close to the originals. `"on"`: with any menus. `"off"`: never. |
| `display.delta_profile` | `true` | `HALO_DELTA_PROFILE` | Delta Profile in the game: the DELTA row of Profiles (the Chupathingy menus) the "Delta:" line on a Halo profile, and Online Games' Start. `false` hides them all, and Start opens the profile's web page as before, or Link Profile while this copy is not linked. Refer to `docs/delta-implementation.md`, Delta Profile in the game. |
| `display.online_games_view` | `"public"` | `HALO_ONLINE_GAMES_VIEW` | The view Online Games opens on in a session (LB and RB switch, and the last one stays): `"all"`, `"public"` (CHUPATHINGY + PUBLIC: every game but OpenCE's dedicated servers), `"chupathingy"` (our servers and Delta hosts) or `"opence"` (OpenCE's dedicated servers). |
| `display.opence_empty_servers` | `"folded"` | `HALO_OPENCE_EMPTY_SERVERS` | The empty OpenCE dedicated servers in Online Games' ALL and OPENCE views: `"folded"` puts them in one EMPTY SERVERS row at the end (A opens and closes it; closed each session), `"shown"` lists each one at the end. |
| `display.profile_names` | `true` | `HALO_PROFILE_NAMES` | On the scoreboard, the postgame report and the lobby, players who share their Delta profile (`network.share_profile`) show by the profile's name, in games on Delta. `false`: every player by their game name. OpenCE players, and what OpenCE players see, are unchanged. |
| `display.verified_mark` | `true` | `HALO_VERIFIED_MARK` | In games on Delta, the scoreboard shows a small Delta mark (an outline triangle) beside players whose Delta profile is proven, in the platform logos' column, and an @, a Delta or a triangle at the front of anyone else's game name is left out. `false`: no mark. OpenCE players see plain names either way. |
| `display.developer_flames` | `true` | `HALO_DEVELOPER_FLAMES` | In games on Delta, a blue flame on the helmet of a verified player whose certificate carries the developer mark (docs/delta/link.md, "Device identity"), drawn at the head marker from a blue copy of the map's own flame sprite. Drawing only. `false`: none. |
| `display.ping_meter` | `false` | `HALO_PING_METER` | In a network game (multiplayer or co-op), your ping at the top right with four bars: green below 80 ms, yellow below 150, red above. It's the same number as the scoreboard's Ping column, measured by the host. Before the host sends one, it shows the round trip this machine times itself. When the host has sent nothing for two seconds, it shows "Connection problem". The host sees "Max ping", its slowest player's. Hidden in the menus, at the game's end and during cutscenes. Nothing is sent for it. Not on the original Xbox yet. Based on Lord BirchWood's latency meter. |
| `display.show_quit_players` | `true` | `HALO_SHOW_QUIT_PLAYERS` | `true`: players who quit stay on the multiplayer scoreboard (hold BACK, or tab) and the score in the corner, as in the original game. `false`: they are left off, and the players still in the game are ranked among themselves, as OpenCE does. Only what this machine draws changes. |
| `display.scoreboard_background_color` | `"16, 16, 16, 150"` | `HALO_SCOREBOARD_BACKGROUND_COLOR` | The colour of the scoreboard's panel: `"red, green, blue, alpha"`, each from `0` to `255`. Alpha `0` is see-through, `255` is solid. |
| `display.pause_change_teams` | `true` | `HALO_PAUSE_CHANGE_TEAMS` | In a team game, the pause menu's CHANGE TEAMS (Halo PC's, in every menu set): it asks the host to put you on the other team, and the chat says what came of it. Needs a Chupathingy host (docs/delta/peer.md, Team changes). `false` hides it. |
| `display.pause_controls` | `true` | `HALO_PAUSE_CONTROLS` | The pause menu's CONTROLS, in every menu set: the controller's buttons and the keyboard's keys (Controls above). `false` hides it. |
| `display.server_messages` | `true` | `HALO_SERVER_MESSAGES` | `true`: a warning or notice from a Delta server is drawn as a banner over the game; `false` hides the banner. The message is written to `debug.txt` either way. Kicks and bans are not affected. |
| `display.server_message_text_color` | `""` | `HALO_SERVER_MESSAGE_TEXT_COLOR` | The banner's text colour, `"#RRGGBB"` or `"#RRGGBBAA"`. Empty, or a value that does not parse (logged once): the default, light for a notice and amber for a warning. Applies to both kinds. |
| `display.server_message_border_color` | `""` | `HALO_SERVER_MESSAGE_BORDER_COLOR` | The banner's outline colour, `"#RRGGBB"` or `"#RRGGBBAA"`. Empty, or a value that does not parse: the default, blue for a notice and amber for a warning. Applies to both kinds. |
| `display.server_message_background_color` | `""` | `HALO_SERVER_MESSAGE_BACKGROUND_COLOR` | The banner's background colour, `"#RRGGBB"` or `"#RRGGBBAA"`. Empty, or a value that does not parse: the default, dark blue. |
| `chat.enabled` | `true` | `HALO_CHAT` | Text chat in network games: with other Chupathingy players over Delta Peer's `chat`, and with OpenCE players over their own chat, which the host bridges (`docs/delta/peer.md`, Chat). T says a line to everyone, Y to your team; Enter sends, Escape cancels, and while you type the keyboard drives nothing else. The lines show at the lower left above the motion sensor, in the HUD's message font and tint (a size smaller, with a heavier shadow), four at a time, and fade after 6 seconds; H shows the last ones and the players, where up and down choose one and M mutes them for you alone. Hosting, `/mute <player> [minutes]` and `/unmute <player>` typed as a line mute a player for everyone (until they leave unless minutes are given); typed in someone else's game they are never sent. `false`: no chat at all, neither said nor shown; the server's own lines still show (as `display.server_messages` says). Nothing of what is said is written down. |
| `chat.show` | `"all"` | `HALO_CHAT_SHOW` | Which players' lines show: `"all"`, `"team"` (your team's alone) or `"off"` (none; you can still talk). |
| `chat.filter` | `"mask"` | `HALO_CHAT_FILTER` | Blocked words in the lines you are shown: `"mask"` stars them out, `"hide"` leaves such a line out, `"show"` shows it as sent. The words are the blocked names list's (`server/blocked_names.txt`, built in) and your own (`chat.filter_file`). Nobody is told and nobody is kicked. |
| `chat.filter_file` | `"chat_filter.txt"` | `HALO_CHAT_FILTER_FILE` | Your own blocked words, a file in the save folder: a word a line (blocked anywhere in a word), or `whole <word>` (only as a whole word); `#` starts a comment. |
| `chat.streamer_mode` | `false` | `HALO_CHAT_STREAMER_MODE` | `true`: other players' names in chat show as their team (or "Player"), and blocked words are starred out even with `chat.filter = "show"`. |
| `chat.quick_messages` | `"Nice shot\|Need backup\|On my way\|Thanks\|Good game\|Sorry"` | `HALO_CHAT_QUICK_MESSAGES` | A controller's quick lines, separated by `\|`: D-pad up shows the next, D-pad down says it (to your team in a team game). Empty: none. |
| `display.per_pixel_lighting` | `false` | `HALO_PER_PIXEL_LIGHTING` | `false`: the models (characters, weapons, vehicles, scenery) are lit at each vertex and the light is blended between them, as on the Xbox. The light across a curved surface then shows facets, and a point light that passes close lights only the vertices it reaches. `true`: the models are lit at each pixel by the same lights (the ambient light, two distant lights and two point lights), which changes their look. |
| `display.camo_weapon_fix` | `false` | `HALO_CAMO_WEAPON_FIX` | `true`: your camouflaged first-person weapon is drawn in the front of the depth range, so a wall close by never cuts it away. `false`: as on the Xbox, where it is drawn after the world and walls cut it. Drawing only. |
| `display.plasma_sparks` | `false` | `HALO_PLASMA_SPARKS` | `true`: the blue sparks off a live plasma grenade are drawn, at any frame rate. On the Xbox they never showed: a particle that plays one short sequence ran its frame out in its first update, a whole tick, before it was drawn, so the native builds showed them only above 30 frames a second. `false`: as on the Xbox, at any frame rate (`source/effects/particles.c`). Settings: Video Setup, Advanced, and the Guide. |
| `display.ragdolls` | `false` | `HALO_RAGDOLLS` | `true`: a character killed plays its death animation and falls limp partway through it, as in Halo 2 and Halo 3 (the ragdoll starts from the animated pose and motion as the body falls or meets the level, and is pulled toward the animation for a quarter second; a body an explosion, a melee blow or a vehicle's hit throws into the air plays its airborne death animation as it flies and goes limp as it meets the ground or a wall; one left on its feet goes limp at once), and comes to rest where it lands, instead of its death animation's last pose. Each body is a rigid body ragdoll on Jolt Physics (`port/third_party/jolt`), made from the dying character's own model, collision model and animation graph (`game/ragdolls.c`, `game/physics_jolt.cpp`). Only the picture: the body's place, hit boxes, saved games and the network are as before, and each machine simulates its own. Four fall at once at most, twelve are kept. If the physics runs out of memory, the bodies are laid down as on the Xbox and ragdolls stay off until the setting is turned off and on again; the game goes on. `false`: as on the Xbox. `debug.ragdolls` (`HALO_RAGDOLLS_DEBUG`) logs them and lets the console's `ragdolls` tests run. Builds with Jolt only (`HALO_PORT_RAGDOLLS`). Settings: Video Setup, Advanced, and the Guide. The idea is from jojoxdk's Halo 1 MCC Box3D Physics Mod. |
| `display.doors_block_light` | `true` | `HALO_DOORS_BLOCK_LIGHT` | `true`: a closed door stops a dynamic light behind it (a plasma bolt, an explosion, a flashlight in the next room) from lighting the walls and objects on your side. Each door is matched with the level portals it covers once it has rested at each end of its travel; a moving door lets light through. Drawing only: the AI's sense of light and the network are unchanged (`source/objects/door_portals.c`). `false`: the light comes through the door, as on the Xbox. This replaces the old `debug.doors_pass_light` key, which is gone. |
| `display.light_effects` | `"auto"` | `HALO_LIGHT_EFFECTS` | Light from projectiles, muzzle flashes, glowing emitters and held weapons, with soft falloff, blocked by walls. `"high"`: all of it. `"low"`: only the shots and muzzle flashes. `"off"`: the game's own lighting, as on the Xbox. `"auto"`: `"high"`, or `"off"` on a software renderer. Drawing only. LIGHT EFFECTS in the display settings. Based on chestahh's dynamic lighting in GulchCE (`port/linux/game/lighting_config.c`). Desktop only. |
| `display.theme` | `"blue"` | `HALO_THEME` | The colors of the Delta Guide and the setup screen: `"blue"` (HALO BLUE), `"green"` (DASHBOARD GREEN), `"orange"` (VISOR ORANGE), `"live"` (LIVE ORANGE) or `"red"` (CHUPATHINGY RED). A change shows at once. |
| `display.particle_limit` | `4096` (the Switch: `2048`, the Xbox 360 and the original Xbox: `1024`) | `HALO_PARTICLE_LIMIT` | The most particles alive at once (sparks, smoke, casings, debris). When it is full, the oldest makes room for a new one. The Xbox had 1024. `0`: the port's own 8192. On the original Xbox 1024 is its pool's, so at it a full pool makes no new particle, as retail (`particles.c`). Changes at once. |
| `display.particle_ticks` | `false` (consoles: `true`) | `HALO_PARTICLE_TICKS` | `true`: particles not attached to an object move once a 30 Hz tick, as on the Xbox, and are drawn smoothly between ticks. That saves collision tests. `false`: they move every frame, which is smoother at high refresh rates. Takes effect at the next map. |
| `display.dynamic_light_limit` | `0` (consoles: `8`; the original Xbox: `0`) | `HALO_DYNAMIC_LIGHT_LIMIT` | The most dynamic lights (muzzle flashes, plasma, explosions) that light the level at once. The biggest on screen light the walls and floor; the rest light only the objects near them. `0`: no limit, as on the Xbox. Changes at once. |
| `display.specular_light_limit` | `0` (consoles: `2`; the original Xbox: `0`) | `HALO_SPECULAR_LIGHT_LIMIT` | Of those lights, the most that also add their shine to metal and wet floors. The first-person weapon's go first. `0`: no limit, as on the Xbox. Changes at once. |
| `tuning.preset` | `"retail"` | `HALO_TUNING_PRESET` | Several performance knobs at once. `"retail"`: none changed. `"lan-party"`: `display.dynamic_light_limit` 16, `display.specular_light_limit` 4, `display.particle_limit` 2048, `display.particle_ticks` true, `tuning.present_mode` `"adaptive"`. `"potato"` (the setup screen's PERFORMANCE: POTATO): the limits 8, 2 and 1024, `display.particle_ticks` true, `display.shadow_resolution` 128, `display.anisotropic_filtering` 0, `display.anti_aliasing` `"off"`, `display.per_pixel_lighting` false, `display.light_effects` `"off"`, `display.resolution_scaling` `"original"`. The original Xbox has its own column (`xbox_preset` in `config_tuning_knobs`): `"lan-party"` the light limits 4 and 1, `tuning.effects` `"reduced"`, `tuning.shadow_pixels` 60, `tuning.object_cull_pixels` 4, `tuning.present_mode` `"adaptive"`; `"potato"` the light limits 2 and 1, `display.particle_limit` 512, `tuning.particle_thinning` 2, `tuning.effects` `"minimal"`, `tuning.shadow_pixels` 120, `tuning.object_cull_pixels` 8, `tuning.present_mode` `"adaptive"`. The preset gives a knob its value only where config.toml and the environment don't: those keys stay the one place each value lives, and a preset never raises a build's own limit. Drawing only. Refer to "Tuning". |
| `tuning.present_mode` | `"vblank"` | `HALO_PRESENT_MODE` | With V-Sync: `"vblank"` waits for the display. `"adaptive"` shows a late frame at once (a swap interval of -1, or the original Xbox's `*_OR_IMMEDIATE` intervals); a driver that refuses it waits, and the log says so. OpenGL and Vulkan (FIFO_RELAXED: bgfx's and the Android Vulkan renderer's) on Windows, Linux and Android, and the original Xbox; Direct3D 11 waits, as the log says; not with VRR. Not in the Mac's config.toml, where neither OpenGL nor Metal can. Read at start. |
| `tuning.particle_thinning` | `1` | `HALO_PARTICLE_THINNING` | Draws one in this many (1 to 4) of the loose particles in view: on no object, nor the first-person weapon (`render_particles.c`), and the particles of particle systems on no object (`particle_systems.c`). Chosen by the particle's slot, so each is drawn or not for its whole life. A thinned particle still counts as drawn (the game deletes one not drawn for a while) and takes its first sprite's local random number as before: only its sprite is not built. In a network game it thins only past 1024 loose particles in view, and never a particle system's. Changes at once. |
| `tuning.effects` | `"full"` | `HALO_TUNING_EFFECTS` | `"reduced"` leaves out `lights_render_specular`, the specular lightmaps, the reflection masks, mirrors (and the mirror's own view) and reflections, and the detail objects. `"minimal"` also leaves out the decals (all five layers), the weather's sprites (after its update), the contrails and the lens flares with their occlusion tests. In a network game the detail objects, weather, contrails and lens flares are drawn. Changes at once. |
| `tuning.shadow_pixels` | `30` | `HALO_SHADOW_PIXELS` | The size (30 to 400) an object must look on screen, in pixels across, to cast a shadow: the Xbox's `OBJECT_SHADOW_MINIMUM_PIXELS` by default. Above 30 an object too small for one is passed over before its lighting is prepared, and a shadow fades in over 15 pixels from the new size. Changes at once. |
| `tuning.object_cull_pixels` | `0` | `HALO_OBJECT_CULL_PIXELS` | Objects that look smaller than this (0 to 16 pixels across) are left out of the rendered list (`find_rendered_objects`), before they are lit or cast a shadow. Never one with a child or a widget, nor the camera's own. In a network game only items (weapons, equipment, garbage). `0` keeps every one. Changes at once. |
| `tuning.texture_cache` | `"auto"` | none | The original Xbox only: the texture cache in MB, held between 19 MB and what the memory class allows (a 128 or 256 MB console's own size; on a 64 MB console what is free with the main loop's reserve still left). `"auto"`: the console's own. Read at start. |
| `display.crt_filter` | `false` | `HALO_CRT_FILTER=1` sets `true` | `true`: a CRT look over the picture (scanlines, curvature, a phosphor mask). Only the `bgfx` renderer has it for now. |
| `display.vulkan_blocklist` | `true` | `HALO_VULKAN_BLOCKLIST` | Windows and Linux, with the `bgfx` renderer: skip Vulkan drivers known to be broken or slow on older computers (nouveau's Vulkan before Turing, NVIDIA older than 470, Mesa's Vulkan for Ivy Bridge, Haswell and Bay Trail, software Vulkan) and draw with OpenGL (on Windows, Direct3D 11 first). `false` tries Vulkan anyway. |
| `display.gl_buffer_ring` | `false` | `HALO_GL_BUFFER_RING` | Desktop builds, OpenGL: `true` streams each frame's vertices and indices through a ring of three buffers made once, each reused when a fence says the GPU is done with it, instead of orphaning the 32 MB stream buffer and 8 MB index buffer every frame (new storage from the driver each time). For OpenGL crashes or stutters on Linux with Mesa. Off while it is tested. The log says `renderer: stream buffers in a ring of 3` when it is on. Read at start-up. |
| `audio.enabled` | `true` | `HALO_NO_AUDIO=1` sets `false` | `false`: no audio device. The sound continues without output. |
| `audio.volume` | `1.0` | `HALO_VOLUME` | The master volume. |
| `audio.music_volume` | `1.0` | `HALO_MUSIC_VOLUME` | The music's volume, of the master volume. |
| `audio.effects_volume` | `1.0` | `HALO_EFFECTS_VOLUME` | The volume of the other sounds (effects and speech), of the master volume. |
| `audio.loudness` | `"xbox"` | `HALO_AUDIO_LOUDNESS` | `"xbox"`: every sound plays at half of the mix (-6 dB), as the original Xbox's output did, and the limiter acts only on a mix over twice full scale. `"louder"`: the whole mix into a limiter at -1 dBFS, as before 0.9.2. A settings file from before 0.9.2 is asked once which to keep. Audio Setup and the Delta Guide's SETTINGS: Loudness. Changes at once. |
| `audio.device` | `"default"` | `HALO_AUDIO_DEVICE` | The output the sound plays on, by the name the system gives it (Audio Setup's Output Device lists the connected ones). `"default"`: the system's default output, followed as it changes. A device that is not connected plays on the default, and the setting is kept for when it is back. Desktop only. |
| `audio.buffer_frames` | `2048` on macOS, `1024` on Android, `512` elsewhere | `HALO_AUDIO_BUFFER_FRAMES` | The audio device's buffer, in sample frames at 48 kHz, from `64` to `8192`. Larger rides out stalls that would cut the sound out; smaller has less delay (512 is 11 ms, 1024 is 21 ms, 2048 is 43 ms). |
| `audio.channels` | `"auto"` | `HALO_AUDIO_CHANNELS` | `"stereo"`, `"5.1"` or `"7.1"`: surround sound as with Dolby Digital on the Xbox. The game sends its 2D sounds to the center and back speakers as the Xbox did, 3D sounds are panned around the front and back speakers (and the sides on 7.1), and the reverberation plays from all of them. `"auto"`: 5.1 on a device of 6 channels, 7.1 on one of 8, else stereo (a device of some other count is more likely an audio interface's outputs than speakers). The LFE channel is left to the receiver's bass management, as on the Xbox. Read when the game starts. Desktop only. Audio Setup: Speakers. |
| `audio.hrtf` | `"on"` (consoles: `"off"`) | `HALO_AUDIO_HRTF` | `"on"`: 3D sounds are rendered for headphones (binaural, with head-related transfer functions): each is filtered as the head and ears would hear it from its direction, the far ear a little later, so it sounds in front, behind, to the side, above or below you instead of between your ears. This matches the Xbox, which filtered every 3D sound for direction, on TV stereo too, so it is the default; it is the Xbox's own HRTF, nine bands and a delay per ear fitted to recordings of an Xbox (`src/dsound_xbox_hrtf.inl`). Close sounds (your own footsteps and weapons) stay centered as with the stereo pan. `"auto"`: on when the output's name says it is headphones (a headset, AirPods, "Headphones"), checked again when the output changes. `"off"`: the stereo pan, for speakers if Headphone 3D sounds odd on them. Stereo output only; changes take effect at once. Audio Setup: Headphone 3D. |
| `audio.hit_sounds` | `false` | `HALO_HIT_SOUNDS` | `true`: a short tone (the map's own "ting") when your shot or blow hits another player in a multiplayer game, as Halo PC's HUD played, on the host and as a client. `false`, the default, is the Xbox's: none. Audio Setup: Hit Sounds; the Guide and the setup screen have it too. On a map without a ting (the Xbox's), the ting comes from the player's own Custom Edition `sounds.map` in `maps_ce`, else Halo PC's own `sounds.map` in `maps_pc`, else `audio.hit_sound_file`, else none (port/linux/game/hit_sound.c). |
| `audio.hit_sound_file` | `""` | `HALO_HIT_SOUND_FILE` | A sound file (WAV 16-bit PCM, or Ogg Vorbis, any length; its first 2 seconds play) for hit sounds on maps without a ting, when neither Custom Edition's `sounds.map` (in `maps_ce`) nor Halo PC's (in `maps_pc`) is there. A name alone means a file in `data/sounds` next to the maps folder. Empty, the default: none. |
| `audio.doppler` | `true` | `HALO_AUDIO_DOPPLER` | `true`: moving sounds are Doppler shifted, higher coming at you and lower going away (a Warthog, a Banshee, a projectile going past), from the velocities the game gives each sound, as the Xbox's DirectSound shifted them. `false`: every sound plays at its own pitch. Audio Setup: Doppler. |
| `audio.reverb` | `true` (the Steam Link: `false`) | `HALO_REVERB` | `true`: the sounds of the world reverberate as the place the player is in does: the sound environments of the maps (a corridor, a cave, a large hall, outdoors) set the reverberation, as the I3DL2 reverb of the Xbox did. A sound behind a wall or a door is muffled in it too. `false`: no reverberation (sounds behind a wall are still muffled). |
| `audio.resampling` | `"xbox"` (the Steam Link: `"linear"`) | `HALO_AUDIO_RESAMPLING` | How the sounds, most of them recorded at 22 kHz, are brought to the output's 48 kHz. `"xbox"`: the Xbox's own short low pass (four frames each side), as the OpenH1 team recorded it on an Xbox: a little of each sound's images above its band comes through, as it did on the Xbox. `"sinc"`: a longer windowed sinc low pass keeps each sound's band (flat to about 9 kHz for a 22 kHz sound) and nothing above it. `"linear"`: linear interpolation, as before OpenCE's build 130: the top of each sound's band is duller (-4 dB at 8 kHz) and images of the band reach up to 22 kHz, a brighter, grainier sound. A file that names `"sinc"` from before v0.9.1a is asked about once. |
| `audio.voice_chat` | `"off"` | `HALO_VOICE_CHAT` | Voice chat: `"off"`, `"push_to_talk"` (hold V, or the D-pad right) or `"open_mic"`. The microphone opens only when you first talk. Voice goes through the game's host over Delta Peer and is never recorded. Desktop and Android. |
| `audio.voice_channel` | `"team"` | `HALO_VOICE_CHANNEL` | The channel you talk on: `"party"`, `"team"`, `"proximity"` (players near you, who hear you from where you stand) or `"everyone"` (where the host allows it). B, or the D-pad left, switches it. |
| `audio.voice_volume`, `audio.voice_volume_party`, `audio.voice_volume_team`, `audio.voice_volume_proximity`, `audio.voice_volume_everyone` | `1.0` | `HALO_VOICE_VOLUME`, `HALO_VOICE_VOLUME_PARTY`, `HALO_VOICE_VOLUME_TEAM`, `HALO_VOICE_VOLUME_PROXIMITY`, `HALO_VOICE_VOLUME_EVERYONE` | Other players' voices, and each channel's, from 0.0 to 2.0. A channel at 0 is off: the host sends you none of it. |
| `audio.voice_input_device` | `""` | `HALO_VOICE_INPUT_DEVICE` | The microphone, by its system name. Empty: the system's. |
| `audio.voice_open_mic_level` | `0.01` | `HALO_VOICE_OPEN_MIC_LEVEL` | How loud you must be for open mic to send, from 0.001 to 1.0. |
| `audio.voice_positional` | `true` | `HALO_VOICE_POSITIONAL` | `true`: proximity voices come from where the players are, with the game's 3D sound (and Headphone 3D). `false`: a plain pan and fade. |
| `display.voice_speakers` | `true` | `HALO_VOICE_SPEAKERS` | Who is talking in voice chat, small, at the top right. Your own channel shows there while you talk either way. |
| `network.voice` | `true` | `HALO_NET_VOICE` | Relay voice chat in games you host. Only players who turned voice on talk or hear it. |
| `network.voice_party`, `network.voice_team`, `network.voice_proximity`, `network.voice_everyone` | `true`, `true`, `true`, `false` | `HALO_NET_VOICE_PARTY`, `HALO_NET_VOICE_TEAM`, `HALO_NET_VOICE_PROXIMITY`, `HALO_NET_VOICE_EVERYONE` | The channels players may talk on in games you host. |
| `network.voice_lobby` | `true` | `HALO_NET_VOICE_LOBBY` | In games you host, everyone hears everyone in the lobby and after a game. |
| `network.voice_range`, `network.voice_kbps` | `15`, `24` | `HALO_NET_VOICE_RANGE`, `HALO_NET_VOICE_KBPS` | How near is near for proximity voice, in world units (5 to 100), and the voice quality in kbps (8 to 64). Higher quality costs you more upload for each talker and each listener. |
| `input.mouse_sensitivity` | `1.0` | `HALO_MOUSE_SENSITIVITY` | The multiplier for the mouse aim. |
| `input.mouse_vertical_sensitivity` | `0.0` | `HALO_MOUSE_VERTICAL_SENSITIVITY` | The multiplier for the vertical mouse aim. `0`: the same as `input.mouse_sensitivity`. |
| `input.invert_mouse` | `false` | `HALO_MOUSE_INVERT=1` sets `true` | `true`: the vertical mouse aim is inverted. The Pillar of Autumn's look test sets it too when you answer it with the keyboard and mouse. |
| `input.keyboard_prompts` | `true` | `HALO_KEYBOARD_PROMPTS` | Not in the menus: every button prompt follows the device used last. While the keyboard or mouse was used last (or, on the desktop, no controller is connected), the prompts show keys, as Halo PC's did: the HUD's messages name the bound key in brackets ("Hold [E] to pick up"), "Hold BACK for score" names the scoreboard key, and the menus' button pictures ("A = SELECT") become key caps of the keys that press them (Enter, Backspace, Tab, E). With the Chupathingy menus the keys are named in capitals, as the Xbox names BACK ("Hold [SPACE] to jump", "Hold TAB for score"); the Xbox's menus keep Halo PC's wording ("[Space]", 'Hold "Tab" for score'). A controller's button press switches them back. `false` keeps the controller's buttons everywhere, whatever was used last. |
| `input.button_style` | `"auto"` | `HALO_BUTTON_STYLE` | The buttons the prompts show (`src/ui_overlay.c`): `"auto"`, the device used last; else one style for every pad: `"duke"`, `"xbox"`, `"playstation"` or `"switch"` (the keyboard keeps its key caps). The Duke's, and the PlayStation's and Switch's face buttons, are DKrumpp's HD buttons (`port/assets/buttons_hd`, in the builds with `HALO_HD_BUTTONS`); an Xbox pad's are snapchipper's. |
| `input.button_look` | `"gem"` | `HALO_BUTTON_LOOK` | DKrumpp's buttons in the menus and the Delta Guide: `"gem"` or `"flat"`. |
| `input.hud_buttons` | `"classic"` | `HALO_HUD_BUTTONS` | A game's prompts' buttons (`game/hud_buttons.c`): `"classic"`, the map's own pictures; `"hd"`, `input.button_style`'s in the flat look, where the map's picture goes. |
| `input.mouse_aim_assist` | `false` | `HALO_MOUSE_AIM_ASSIST` | `true`: the magnetism of the controller also operates for the mouse. `false`: when the mouse moved after the right stick, the view is not slowed or dragged by a target. The autoaim of the bullets operates in both cases. |
| `input.mouse_zoom_sensitivity` | `1.0` | `HALO_MOUSE_ZOOM_SENSITIVITY` | How fast the mouse turns while zoomed in, on top of the zoom's own slowing (the turn divided by the magnification, as before): `1` (100%) as before, `0.5` half as fast, `0.1` to `4`. Controls Setup's mouse settings have Zoom Sensitivity. |
| `input.stick_zoom_sensitivity` | `1.0` | `HALO_STICK_ZOOM_SENSITIVITY` | The same for the controller's right stick. Controls Setup's controller settings have Zoom Sensitivity. |
| `input.gyro_aim` | `"false"` | `HALO_GYRO_AIM` | Aim with the controller's gyroscope, read through SDL's sensors: a DualSense, DualShock 4, Switch Pro Controller or Joy-Con, the Steam Deck's own controls (with Steam Input off for the game). `"true"`: always; `"zoom"`: only while zoomed in; `"false"`: never. Each local player uses their own controller. The turn is added to the view as the mouse's is (`src/gyro_aim.c`: the bias learnt while the controller lies still, small motion smoothed and a deadzone, from Lord BirchWood's Vita port). Controls Setup's controller has a GYRO page. |
| `input.gyro_sensitivity_horizontal`, `input.gyro_sensitivity_vertical` | `1.0`, `1.0` | `HALO_GYRO_SENSITIVITY_HORIZONTAL`, `HALO_GYRO_SENSITIVITY_VERTICAL` | How far the view turns for the controller's turn, from 0.25 to 10. On the desktop and Android `1` is the same angle as the controller turned; each platform keeps its own scale, and the Switch's `1` turns 1.5 times as far (its host scales the sensor). |
| `input.gyro_invert_horizontal`, `input.gyro_invert_vertical` | `false`, `false` | `HALO_GYRO_INVERT_HORIZONTAL`, `HALO_GYRO_INVERT_VERTICAL` | Invert the gyroscope's left and right, or its up and down. The stick's invert is separate. |
| `input.gyro_horizontal_axis` | `"yaw"` | `HALO_GYRO_HORIZONTAL_AXIS` | What turns the view left and right: `"yaw"`, turning the controller, or `"roll"`, tilting it like a steering wheel. |
| `input.gyro_deadzone` | `0.75` | `HALO_GYRO_DEADZONE` | Motion slower than this, in degrees a second, does not turn the view. From 0 to 10. |
| `controls.<action>` | (the table in "Controls") | `HALO_KEY_<ACTION>` | The keys and mouse buttons of an action, up to two, separated by a comma: `move_forward`, `move_backward`, `strafe_left`, `strafe_right`, `jump`, `crouch`, `fire`, `throw_grenade`, `melee`, `reload`, `zoom`, `switch_weapon`, `switch_grenade`, `action`, `flashlight`, `scoreboard`, `pause`. Keys by their names (`"W"`, `"Space"`, `"Left Ctrl"`, `"F1"`), and `"Mouse Left"`, `"Mouse Right"`, `"Mouse Middle"`, `"Mouse 4"`, `"Mouse 5"`, `"Wheel"` (either way), `"Wheel Up"`, `"Wheel Down"`. |
| `controls.controller_layout` | `""` | `HALO_CONTROLLER_LAYOUT` | The controller's Custom button layout, which Controller Buttons writes: `"action=button"` for each action, separated by commas (`jump`, `switch_grenade`, `action`, `switch_weapon`, `melee`, `flashlight`, `throw_grenade`, `fire`, `crouch`, `zoom`; `A`, `B`, `X`, `Y`, `LB`, `RB`, `LT`, `RT`, `LS`, `RS`, LB and RB being the Duke's White and Black). An action left out keeps its default button; no button is ever on two actions. Used by profiles whose button layout is Custom. Empty: the default layout. |
| `game.downloaded_maps` | `""` | `HALO_DOWNLOADED_MAPS` | Maps to play as downloaded maps, until the game downloads maps itself: their names as the game names them (`bloodgulch`, `hugeass@ce`), separated by commas, or `"*"` for all the maps. The scripts of a downloaded map cannot change the settings of the player or the games of other players. `debug.txt` names what the game refused. |
| `game.mods` | `true` | `HALO_MODS` | Play the mods in the `mods` folder beside `maps`: Halo Editing Kit tag files (sounds for now) over a map's own, as a resource pack, in a load order `mods/load_order.toml` keeps. Nothing happens while the folder is empty, and the log says so. Local games only: a network game plays the map's own tags until the host's content can be checked. `mods_list`, `mods_reload` and `mods_enable` at the console. See [docs/mods.md](../../docs/mods.md). |
| `game.pack_menus` | `""` | `HALO_PACK_MENUS` | Play with an Xbox map pack's own menus, by the pack's folder name: `"cex"` loads `maps_cex/ui.map` (Halo CE+ Xbox's) in place of the game's `ui.map`, its multiplayer maps being the pack's (`<file>@cex`) and its scripts allowed to start the pack's own levels when the library knows the pack, and its movies played from `maps_cex/bink/` when it has them. Empty: the game's menus. Takes effect after a restart. Refer to "Xbox map packs" in [docs/maps.md](../../docs/maps.md#xbox-map-packs). |
| `game.bomb_spawns` | `""` | `HALO_BOMB_SPAWNS` | Where a Bomb or Grifball game you host puts the bomb on a map: `"<map> <x> <y> [<z>]"` (the map as a playlist names it: `bloodgulch`, `timberland@ce`), entries separated by commas. The bomb rests on the first ground under the point (from a little over its height, when given). A map not named has the game's own spot: Blood Gulch's halfway between its teleporters' exits, any other map's halfway between the goals. Only the host's setting counts. |
| `game.bomb_arm_time` | `1.0` | `HALO_BOMB_ARM_TIME` | In a Bomb or Grifball game you host, the seconds the bomb takes to arm once it is planted in the enemy goal, up to 10. A defender who reaches it in time saves it, and it resets with no score. `0`: it scores the moment it is planted. |
| `game.bomb_open_pitch_speed` | `0` | `HALO_BOMB_OPEN_PITCH_SPEED` | Everyone's speed in a Grifball: Open Pitch game you host, in percent (50 to 200; the carrier's 115% on top stops at 200). `0`: the game type's own, 175. |
| `game.bomb_open_pitch_carrier_health`, `game.bomb_open_pitch_carrier_resistance` | `0`, `0` | `HALO_BOMB_OPEN_PITCH_CARRIER_HEALTH`, `HALO_BOMB_OPEN_PITCH_CARRIER_RESISTANCE` | The bomb carrier in a Grifball: Open Pitch game you host: health in percent of everyone's, damage resistance in percent. `0`: the game type's own, 400 each (the carrier lives through one melee blow, not two). |
| `game.bomb_open_pitch_carrier_shields` | `"none"` | `HALO_BOMB_OPEN_PITCH_CARRIER_SHIELDS` | The bomb carrier's shields in a Grifball: Open Pitch game you host: `"none"`, `"normal"` or `"overshield"`. |
| `game.bomb_open_pitch_fumble` | `true` | `HALO_BOMB_OPEN_PITCH_FUMBLE` | `true`: in a Grifball: Open Pitch game you host, a melee blow that doesn't kill the bomb carrier knocks the bomb out of their hands. |
| `game.console_log` | `"important"` | `HALO_CONSOLE_LOG` | What the console shows on the screen. `"important"`: bans, players that the host drops for cheating, the reasons that the game refuses a command, and the asserts that stop the game. `"all"`: all the lines. `"none"`: only the asserts that stop the game. The output of a command always shows. `debug.txt` gets all the lines. The developer console's own output is drawn only while the console is open (`terminal_render 2`, the default); `terminal_render 1` draws it all the time and `0` never. |
| `game.move_old_map_folders` | `"ask"` | `HALO_MOVE_OLD_MAP_FOLDERS` | Moves maps from the old `maps/ce` and `md_maps` folders into `maps_ce/`, `maps_md/` and `maps_pc/` beside `maps/`: `"ask"`, `"yes"` or `"no"`. |
| `launcher.show_at_start` | `"when_needed"` | `HALO_LAUNCHER_SHOW` | When the setup screen opens before the game: `"when_needed"` (the first start, missing maps, `--setup`, or Shift or a controller's Back held at start) or `"always"`. Refer to "Start the game". |
| `launcher.hold_to_open` | `true` | `HALO_LAUNCHER_HOLD` | `true`: Shift or a controller's Back held at start opens the setup screen. |
| `launcher.menu_entry` | `true` | `HALO_LAUNCHER_MENU_ENTRY` | `true`: ADVANCED SETUP in the menus' settings starts the game again on the setup screen. `false`: it is left out. |
| `launcher.mode_choice`, `launcher.default_mode` | `"ask"`, `"vanilla"` | `HALO_LAUNCHER_MODE_CHOICE`, `HALO_LAUNCHER_DEFAULT_MODE` | With more than one way to play (a pack with its own menus): `"ask"` picks on the setup screen at each start, `"default"` starts `launcher.default_mode` (`"vanilla"`, or a pack's id such as `"cex"`). Refer to "Start the game". |
| `game.language` | `""` | `HALO_LANGUAGE` | The language of the menus: `ja`, `de`, `fr`, `es` or `it`. Empty: English. |
| `game.vehicle_multiplier` | `1` | `HALO_VEHICLE_MULTIPLIER` | The number of each vehicle of a map in the multiplayer games that this machine hosts: `1` to `4`. Refer to "More vehicles". |
| `game.vehicle_multiplier_maps` | `""` | `HALO_VEHICLE_MULTIPLIER_MAPS` | The maps that `game.vehicle_multiplier` is for: the names of their files, with commas between them (`"hugeass,coldsnap"`). Empty: all maps. |
| `game.unlock_all_levels` | `false` | `HALO_UNLOCK_ALL_LEVELS` | `true`: a profile created afterward starts with all the campaign levels finished on all the difficulties. `false`: a new profile starts at The Pillar of Autumn, and each level opens when you finish the level before it, as on the Xbox. Existing profiles keep their progress. To start a profile over, type `profile_reset_campaign` in the console. |
| `game.start_with_one_player` | `true` (`false` on the dedicated server) | `HALO_START_WITH_ONE_PLAYER` | A system link, internet or split screen game you host can start with you alone: press START GAME in the lobby. Others can join it in progress. `false` waits for a second machine (split screen: a second player), as on the Xbox. It is in config.toml and the setup screen's ALL, not the menus. Players who had it off are asked once, after an update, whether to use the new default. First written by Mootjuh as `debug.solo_game`. |
| `lua.scripts` | `false` | `HALO_LUA_SCRIPTS` | Run mods' Lua scripts made for Chimera's Lua API, from the `lua` folder beside `maps` in Chimera's layout (`lua/scripts/global`, `lua/scripts/map/<map>.lua`, `lua/modules`, `lua/data`), and a map pack's own from `lua/<pack>` while its menus are in use (`game.pack_menus`). A script reads and writes files in its own `data` folder only, and loads modules from its own `modules` folder only. What a script asks for that the game does not do yet is written to `debug.txt` once, as `lua: ...`. A pack mode chosen at the setup screen runs its own `lua/<pack>` scripts even with this off; your global and map scripts still need it. The desktop builds only. |
| `lua.twiddlings` | `true` | `HALO_LUA_TWIDDLINGS` | With `lua.scripts`: let the scripts read and change the game's memory through Twiddlings, which turns the Halo PC addresses they use into this game's: a map's tags, and the Halo PC globals the game knows. Any other address reads 0 and a write to it is refused, each written to `debug.txt` once. `false`: every read is 0 and every write is refused. |
| `paths.data` | `""` | `HALO_DATA_ROOT` | The data root. Refer to "Start the game". |
| `paths.saves` | `""` | `HALO_SAVE_ROOT` | The save root. Refer to "Files and folders". |
| `paths.logs` | `""` | `HALO_LOG_ROOT` | The logs folder (`debug.txt`, `halo.log`, `crashes/`). Empty: `logs/` in the save root when `paths.saves` is set, else in the data root. Refer to "Files and folders". |
| `paths.cache` | `""` | `HALO_CACHE_ROOT` | The cache folder. Empty: `cache/` in the save root. |
| `network.address` | `""` | `HALO_NET_ADDRESS` | The IPv4 address of this machine for system link. Refer to "Play on one computer". |
| `network.broadcast` | `""` | `HALO_NET_BROADCAST` | IPv4 addresses, with commas between them, that get the broadcasts of the game. Empty: 255.255.255.255. |
| `network.online` | `true` | `HALO_NET_ONLINE` | `true`: internet play. `false`: system link on the local network only. |
| `network.join_from_clipboard` | `"never"` | `HALO_NET_JOIN_FROM_CLIPBOARD` | An invite link on the clipboard when the game comes to the front: `"ask"` asks over the menus whether to join its game (with its name and map when the game list knows them; No is kept for that invite), `"always"` joins it, `"never"` leaves it. `true` and `false`, from older versions, mean `"always"` and `"never"`. Network Settings in the Chupathingy menus. |
| `network.copy_to_clipboard` | `false` | `HALO_NET_COPY_TO_CLIPBOARD` | `true`: when this copy starts to host a game, its invite link goes on the clipboard. `false`: the game leaves the clipboard alone; the link is in the log. Network Settings in the Chupathingy menus. |
| `network.map_downloads` | `"ask"` | `HALO_NET_MAP_DOWNLOADS` | A Custom Edition map a game you join needs and you don't have, from the community map repositories (maps.halonet.net and its mirrors, as Chimera downloads from them). `"ask"`: the Online Games screen offers to download it (Yes, No, Don't ask again, which writes `"always"` or `"never"` here). `"always"`: downloaded without asking. `"never"`: the game only says which map is missing. Network Settings in the PC menus. The map is checked before it goes in `maps_ce`: refer to "Halo PC maps" in [docs/maps.md](../../docs/maps.md#halo-pc-maps). Not on the dedicated server. |
| `network.maps_url` | `"https://maps.chupathingy.org"` | `HALO_NET_MAPS_URL` | Chupathingy maps, asked for a missing Custom Edition map when the community map repositories don't have it, and whose blacklist every map is held to. Its lists are signed, so a copy of them elsewhere works too. Empty: none. Refer to "Chupathingy maps" in [docs/maps.md](../../docs/maps.md#halo-pc-maps). Desktop and Android. |
| `network.map_downloads_from_host` | `"off"` | `HALO_NET_MAP_DOWNLOADS_FROM_HOST` | A missing Custom Edition map from the game's host, peer to peer, when neither the community repositories nor Chupathingy maps give it: `"off"`, `"ask"` (each time, with the disclaimer: the map comes straight from the host, not from us, and we haven't checked it; Don't ask again writes `"always"` or `"off"`) or `"always"`. The file goes into `maps_quarantine`, and into `maps_ce` only after quick checks and the blacklist. MAPS FROM HOSTS in Network Settings and the setup screen. Refer to "From the host" in [docs/maps.md](../../docs/maps.md#halo-pc-maps). Desktop and Android. |
| `network.map_downloads_from_host_limit` | `512` | `HALO_NET_MAP_DOWNLOADS_FROM_HOST_LIMIT` | The largest map taken from a host, in MB (16 to 768). |
| `network.ce_servers` | `false` | `HALO_NET_CE_SERVERS` | Experimental: the console's `ce_connect <address>[:port]` joins a Halo Custom Edition 1.0.10 server and `ce_disconnect` leaves (port/linux/game/ce_session.c). Not finished: no menu, and only the map, chat and the message of the day so far. Off by default. |
| `network.map_share` | `false` | `HALO_NET_MAP_SHARE` | Map sharing: a player who joins without your Custom Edition map, and asks for it, gets it from your game, a dedicated server's or one you host from the menus. Only the map your game is on now, only the map file (never `bitmaps.map`, `sounds.map` or `loc.map`), only to machines in your game, over TCP port 5153. Off by default. Refer to "Map sharing". |
| `network.map_share_upload` | `1024` | `HALO_NET_MAP_SHARE_UPLOAD` | The most map sharing sends, in KB a second, shared by everyone downloading at once (16 to 20480). A game you host from the menus sends 256 unless you set it. |
| `network.playlist_downloads` | `"ask"` | `HALO_NET_PLAYLIST_DOWNLOADS` | When you join a game of a verified playlist, its map set (refer to [docs/playlist-maps.md](../../docs/playlist-maps.md)): `"ask"` says which of its maps you don't have and offers to download them (Yes, No, Don't ask again, which writes `"always"` or `"never"` here); `"always"` downloads them without asking; `"never"` doesn't check. Each file is checked against the signed list before it goes in its folder. Separate from `network.map_downloads`. Desktop and Android. |
| `network.tunnel_port` | `2302` on the desktop and Android, `0` on the consoles and the server | `HALO_NET_TUNNEL_PORT` | The UDP port for internet play. At its default, every copy of the game starts on a port it selects, and moves to 2302 when it hosts an internet game (Server Setup, or the game's start); if another program has 2302, the next free port up to 2306; if all are taken, the selected port stays. The log names the port. A port that you set (in the file, Server Setup's PORT, or the environment variable) is used from the start, to join as well as to host, and no other is tried. `0`: the game selects a port each run, also to host. Refer to "Internet play". |
| `network.allow_upnp` | `true` | `HALO_NET_ALLOW_UPNP` | `true`: internet play can ask the router to forward its port (UPnP). `false`: the game does not ask. Refer to "Internet play". |
| `network.protocol` | `"auto"` | `HALO_NET_PROTOCOL` | Delta Peer, the messages between Chupathingy machines beside OpenCE's protocol (UDP port 5160; `docs/delta/peer.md`). `"auto"`: Delta with the machines that speak it, plain OpenCE with the others. `"opence"`: Delta off. `"delta"`: as `"auto"` for now. |
| `network.chat` | `"on"` | `HALO_NET_CHAT` | Text chat in the games this copy hosts: `"on"`, `"team"` (team lines alone) or `"off"`. |
| `network.team_change` | `"off"` | `HALO_NET_TEAM_CHANGE` | In the team games this copy hosts, whether players may change teams during the game: `"off"` (players keep their team, as on the Xbox), `"balanced"` (only while neither team ends up more than `network.team_change_margin` players bigger) or `"allow"`. Chupathingy players see CHANGE TEAMS in the pause menu only when it is on. A player changes at most every 10 seconds and never leaves a team empty; they respawn on the new team with no death or penalty counted. |
| `network.team_change_margin` | `1` | `HALO_NET_TEAM_CHANGE_MARGIN` | With `"balanced"`, the most players one team may have over the other after a change (0 to 16). |
| `network.keep_parties_together` | `true` | `HALO_NET_KEEP_PARTIES_TOGETHER` | In team games this copy hosts, a party's players go to one team where the teams stay within one player of each other (Delta Peer's party teams; docs/delta/peer.md). Late joiners move only before they spawn. |
| `network.allow_follow_camera` | `false` | `HALO_NET_ALLOW_FOLLOW_CAMERA` | In the games this copy hosts, whether players may watch a living player's view while they wait to respawn (`display.follow_camera`). `false` plays as the Xbox did: the death camera alone. Chupathingy clients are told over Delta Peer (the host's rules). |
| `network.allow_player_names` | `false` | `HALO_NET_ALLOW_PLAYER_NAMES` | In the games this copy hosts, whether players may show names above heads (`display.player_names`). `false` plays as the Xbox did: a name shows only on the player aimed at. Chupathingy clients are told over Delta Peer (the host's rules). |
| `network.late_join_hold` | `false` | `HALO_NET_LATE_JOIN_HOLD` | In the games this copy hosts, whether a player who joins a game in progress waits for the next game, watching through the follow camera (at most 5 minutes). `false` spawns them at once, as Halo does. Not the split-screen wait (`network.late_join_wait`). Chupathingy clients are told over Delta Peer (the host's rules). |
| `network.air_turn_aim` | `false` | `HALO_NET_AIR_TURN_AIM` | In the games this copy hosts or plays alone, whether a shot fired while turned around in mid-air goes where the player aims (the "180 glitch" fixed). A player's aim is held within its body's aiming bounds, and a body turned away in mid-air doesn't turn back until it lands, so the shot leaves at that bound's angle. `true` shoots along the view's aim, from no further back than the eye. `false` plays as the Xbox did. Chupathingy clients are told over Delta Peer (the host's rules) and fire their own shots by it; a host that says nothing gets the Xbox's shot. It lifts aim holding wherever it happens, on the ground too (during some animations), not only in mid-air. In a mixed game only players on a build that knows the rule (HOST_RULES 0x10) get the fix: OpenCE, Custom Edition, console and older Chupathingy players fire as on the Xbox, but a machine with the rule on draws every player's shots by it, so their turned shots are drawn going where they look. That's only what is drawn; hits follow each shooter's own machine. |
| `mpbots.count` | `0` | `HALO_MPBOTS_COUNT` | The multiplayer bots (`game/mpbots.c`, `game/mpbots_lobby.c`) in a split screen game: 0 to 15 join its lobby, as far as the game has room. Each bot is the one player of a virtual machine of the game's server, with no connection; its controls come from `mpbots_update_actions` each tick. The bots go for the game's objectives (the flag, the hill, the ball, the race's next point) and roam the map in Slayer, on the paths the campaign's AI finds over the map's navigation (`game/ai_nav.c`), with their path searches on a helper thread; fighting, items, vehicles and team tactics come in the next parts (Chupathingy #1000). Bots are never players of the statistics: a game with bots in it (or one they were in since its map loaded) isn't recorded for Delta Stats nor reported to the game list. Desktop builds and Android (`HALO_MPBOTS`, `include/halo_port_features.h`). |
| `mpbots.teams` | `"even"` | `HALO_MPBOTS_TEAMS` | In a split screen team game: `"even"` evens the teams with the players, `"against"` puts every bot on the team the players are not on. The players may change teams in the lobby, and the bots follow. |
| `network.max_machines_per_address` | `0` | `HALO_NET_MAX_MACHINES_PER_ADDRESS` | In the games this copy hosts, the most machines that may join from one internet address (1 to 16); a machine past it is refused with OpenCE's "too many players from your address" code (13). `0`: no limit. Local network addresses (10/8, 172.16/12, 192.168/16, 127/8, 169.254/16) are never limited; carrier-grade NAT (100.64/10) is counted. Internet play's peers are counted by the address their tunnel comes from, not their stand-in address. A dedicated server uses its own `max_machines_per_address` (8 by default). |
| `network.chat_legacy` | `true` | `HALO_NET_CHAT_LEGACY` | In the games this copy hosts, OpenCE players chat too, over their own text chat, which the host bridges to Delta chat (`docs/delta/peer.md`, Chat): they see every line and theirs reach everyone, under the same rules. Follows `network.chat` (off there is off for them too). `false`: OpenCE players get no chat here. |
| `network.opence_welcome` | `false` | `HALO_NET_OPENCE_WELCOME` | In the games this copy hosts, each OpenCE player gets one line in their chat a few seconds after they first spawn, once each time they join: that this is a Chupathingy game ("A Chupathingy server. It plays better on Delta: chupathingy.org"). Chupathingy players never see it. GAME SETUP's HOST RULES has it as LEGACY WELCOME. |
| `network.chat_filter` | `true` | `HALO_NET_CHAT_FILTER` | In the games this copy hosts, a line with a blocked word (the blocked names list's) is not passed on, and its sender is told. Nobody is kicked. |
| `network.share_profile` | `false` | `HALO_NET_SHARE_PROFILE` | `true` (SHARE MY PROFILE): the other Chupathingy players of a game see your verified Delta name and this copy's player ID (its game list profile), over Delta. `false`: they see your game name. |
| `network.share_presence` | `true` | `HALO_NET_SHARE_PRESENCE` | While you play a Delta game that has an invite, tell the game list which game about once a minute (`POST /v1/presence` with this copy's player key and the game's invite), so your Delta profile shows it. The site shows the game only to people the player allows and the invite only to those allowed to join. Nothing from the menus, never another player's key, never for a game whose host doesn't speak Delta. The profile's "Show when I'm playing" hides it too. Not on the consoles yet. |
| `network.platform_limits` | `"on"` | `HALO_NET_PLATFORM_LIMITS` | `"on"`: Delta hosts keep a game to the players this platform takes (an original Xbox joins up to 32). `"off"`: this machine joins games of any size. |
| `network.host_platform_limits` | `true` | `HALO_NET_HOST_PLATFORM_LIMITS` | `true`: a game this machine hosts keeps to the players its Delta machines' platforms take. `false`: their limits are ignored, for testing. |
| `network.public_lobby` | `true` | `HALO_NET_PUBLIC_LOBBY` | `true`: the server browser. Public games are listed, and Join Game > Server Browser shows them. `false`: no games are listed or shown. Refer to "Server browser". |
| `network.doorbell` | `true` | `HALO_NET_DOORBELL` | `true`: with this copy linked to Delta, invites, friend requests and friends coming online show up right away. Internet play's connections to our own brokers (mqtt.chupathingy.org, doorbell.chupathingy.org in `brokers.txt`) also listen for a ring from the site; the ring carries nothing personal and only makes the copy ask the site sooner. `false`: friends are checked on the usual schedule only. Refer to docs/delta/link.md, "The doorbell". |
| `network.ping_games` | `true` | `HALO_NET_PING_GAMES` | `true`: Online Games pings the listed games whose hosts answer pings, before joining (the host sees your public address, as when you join). `false`: no pings; only the estimated ones (`~85`). Refer to docs/delta/list.md, "Pings before joining". |
| `network.host_public` | `true` | `HALO_NET_HOST_PUBLIC` | `true`: a new game of Create Game > Internet starts as PUBLIC. `false`: it starts as PRIVATE. LISTING in Server Setup changes it for each game. Refer to "Server browser". |
| `network.coop_friendly_fire` | `"on"` | `HALO_NET_COOP_FRIENDLY_FIRE` | Whether the players of an online co-op game hurt each other: `"off"`, `"on"`, `"shields_only"` or `"explosives_only"`. FRIENDLY FIRE in co-op's Server Setup writes its choice here. Their AI allies they always can, as in the campaign. |
| `network.block_mouse_aim_assist` | `false` | `HALO_NET_BLOCK_MOUSE_AIM_ASSIST` | The host's policy on aiming assist for the mouse and keyboard in a game this machine hosts. `false`: each player's own `input.mouse_aim_assist` decides. `true`: the view's magnetism is off for a player aiming with the mouse, whatever their setting, in the game; the players' own settings are never changed. Clients are told when they join and when it changes (network version 32); a client honors the policy of any host that sends one, and, until a host of version 32 or later speaks, treats the mouse's magnetism as blocked. The bullets' autoaim is unaffected. |
| `network.hit_line_of_sight` | `false` | `HALO_NET_HIT_LINE_OF_SIGHT` | Hits through walls are checked and logged; refused only when this is `true`. `true`: in a game this machine hosts, a client's hit on a target with a wall between them is refused, as a hit the shooter could not have made. A shot needs a clear line from where the host had the shooter (their view, their head, or the gun of the vehicle seat they drive or gun) to the target where the shooter saw it, its edges included; an explosion needs one from where it went off, so a grenade thrown around a corner still hits. Glass and what the projectile goes through don't block it, and a projectile that homes in or falls in an arc may go around or over. Melee and vehicle hits are not checked. The host's log counts these refusals with the others. `false` (the default since 0.9.3, while the check is reworked: it refused some clear shots): the host still looks for the line, deals the hit anyway, and logs one line for each hit it would have refused (`damage: no line of sight: shooter <slot> target <slot or -1> shot|explosion <distance> logged`; slots and the distance only), at most 5 such lines each 30 seconds, refused or logged; the 30-second summary counts the logged-only hits and the lines held back. Only the host checks; nothing changes for the players who join. Refer to `NETCODE.md`. |
| `network.late_join_wait` | `5` | `HALO_NET_LATE_JOIN_WAIT` | In the games this copy hosts, how many seconds a machine that joins a game in progress waits after its first player is in, so the players on its other controllers can join too (split screen), 0 to 30. It starts sooner when the machine has four players; 0 starts it at once. Only the host reads it. |
| `network.pregame_load_timeout` | `90` | `HALO_NET_PREGAME_LOAD_TIMEOUT` | In the games this copy hosts, how many seconds past the end of the lobby's countdown the game waits for a machine that hasn't said it has the map loaded. Then that machine is dropped (as a machine that times out is) and the game starts without it, so one machine can't hold the lobby. The log names it by its machine number. 0 to 3600; `0` waits for ever, as before. Only the host reads it. |
| `network.host_cheats` | `false` | `HALO_NET_HOST_CHEATS` | `false`: in a public internet game you host, once another machine is in it, your developer console and cheats cannot change the game. `true`: they can, and Online Games shows "Host cheats on" for the game. LAN and private games always allow them. |
| `network.host_console_objects` | `32` | `HALO_NET_HOST_CONSOLE_OBJECTS` | How many objects your console and cheats may make in each network game you host (`cheat_all_vehicles`, `object_create` and the like). Past it they are refused. At most 8 while an original Xbox plays. `0`: no limit. |
| `network.coop_player_collisions` | `true` | `HALO_NET_COOP_PLAYER_COLLISIONS` | Whether the players of an online co-op game bump into each other. `false`: they walk through each other, so that one cannot block a doorway or stand on another; they still bump into the AI's characters. PLAYER COLLISIONS in co-op's Server Setup writes its choice here. |
| `network.coop_ally_friendly_fire` | `true` | `HALO_NET_COOP_ALLY_FRIENDLY_FIRE` | Whether the players of an online co-op game you host hurt their AI allies (Marines, Captain Keyes) with their hits. `false`: they don't; the AI's own hits on its allies are as ever. OpenCE's ALLY FRIENDLY FIRE (network version 33), sent to every machine in the game's settings. |
| `network.coop_enemies_mode` | `"per_player"` | `HALO_NET_COOP_ENEMIES_MODE` | Online co-op's extra enemies: `"none"`; `"per_player"`, each squad of enemies that a level places grows by `network.coop_enemies` for each player past the first; or `"multiplier"`, each squad is `network.coop_enemies_multiplier` times as large, for any number of players. The extra enemies stand around the squad's places, and those that a dropship has no seats for drop out of it after its passengers. EXTRA ENEMIES in co-op's Server Setup writes its choice here. |
| `network.coop_enemies` | `50` | `HALO_NET_COOP_ENEMIES` | The extra enemies per player, a percentage from `25` to `200`: for each player past the first, each squad of enemies gets this much of itself more (`100`: as many again, so four players meet four times the squad), up to 8 times the squad however many players there are. PER PLAYER in co-op's Server Setup writes its choice here. |
| `network.coop_enemies_multiplier` | `2` | `HALO_NET_COOP_ENEMIES_MULTIPLIER` | The static multiplier of the enemies, `2` to `32`: each squad of enemies is this many times as large. MULTIPLIER in co-op's Server Setup writes its choice here. |
| `network.coop_public` | `false` | `HALO_NET_COOP_PUBLIC` | `true`: an online co-op game (Create Game > Internet, a SINGLEPLAYER map) starts as PUBLIC. `false`: it starts as PRIVATE. LISTING in co-op's Server Setup writes its choice here. Refer to "Server browser". |
| `network.browser_url` | `"https://stats.chupathingy.org"` | `HALO_NET_BROWSER` | The game list server: Online Games, the Server Browser's listed games, Link Profile, stats and crash reports. Empty: none. A file that still names `https://halo.milenko.org`, the old default, follows the new one. |
| `network.brokers_file` | `"brokers.txt"` | `HALO_NET_BROKERS_FILE` | The file of the public MQTT brokers that let the machines of an invite find each other, and that carry the listings of the server browser: next to `config.toml`, unless a full path. One `host:port` on each line, up to 5; `#` starts a comment. |
| `network.stun_servers` | Google and Cloudflare | `HALO_NET_STUN` | The public STUN servers (`host:port`, with commas between them) that give the internet address of a machine. |
| `bots.count` | `0` | `HALO_BOTS` | The number of bots in the multiplayer games that this machine hosts. `0`: no bots. Refer to "Bots". |
| `bots.fill` | `0` | `HALO_BOTS_FILL` | The games that this machine hosts have this number of players: bots fill the places that people do not have. A bot goes when a person joins and comes back when a person goes. `0`: `bots.count` bots. Refer to "Bots". |
| `bots.skill` | `5` | `HALO_BOT_SKILL` | How good the bots are, from `1` to `10`: `1` easy, `5` normal, `7` hard, `9` legendary, `10` near perfect. The levels went from `1` to `5` before: the old `5` is `10`, and the old `3` is between `5` and `6`. |
| `bots.balance` | `false` | `HALO_BOTS_BALANCE` | `true`: the score moves the skill of each bot in the range of `bots.skill_spread`, down for a team that is ahead and up for a team that is behind. Refer to "Bots". |
| `bots.skill_spread` | `0` | `HALO_BOT_SKILL_SPREAD` | How many levels below `bots.skill` a bot can be, from `0` to `9`. Each bot gets its skill for the game from that range: `bots.skill = 10` with a spread of `4` gives bots from `6` to `10`. `0`: all the bots have `bots.skill`. Refer to "Bots". |
| `network.public_address` | (empty) | `HALO_NET_PUBLIC_ADDRESS` | A host setting: the address players reach this machine's games at (`host` or `host:port`; the port defaults to `network.tunnel_port`), for a host behind a relay or tunnel. While hosting, it is advertised to the game list, invites and Online Games pings in place of the STUN address, UPnP is not asked, and the host sends nothing to joining players' addresses first: it answers them where they are heard from. Joining someone else's game is unchanged (STUN, UPnP and hole punching as usual). |
| `network.announce` | `"latest"` | `HALO_NET_ANNOUNCE` | The OpenCE network version that the games you host announce. `"latest"` follows the newest one the signed legacy table proves for hosting, between games and with no restart. A number pins it, such as `32`. Refer to `docs/delta/versioning.md`, "Auto-announce". |
| `network.legacy_table` | `""` | `HALO_LEGACY_TABLE` | For testing, and for admins: a legacy table file, not signed, next to `config.toml` unless a full path. Its row for the wire of the build sets the OpenCE network versions that the game announces and joins, in place of the signed tables. The log shows a warning at start. Refer to `docs/delta-implementation.md` (Local override). Empty: none. |
| `network.list_hosted_games` | `true` | `HALO_NET_LIST_GAMES` | `true`: the system link games this machine hosts are listed on `network.browser_url` (stats.chupathingy.org), where anyone can find and join them. Only public games without a password are listed. `false`: they are kept to invites and the local network, and no carnage report of them is sent. |
| `network.direct_ip_host` | `false` | `HALO_NET_DIRECT_IP_HOST` | `true`: the games this machine hosts answer a game search from an internet address too (no more than four answers a second), so a player joining by the address (DIRECT IP, `connect`) finds the game at once. `false`: only the local network's and internet play's searches are answered; a Direct IP player still joins, after about 5 seconds. |
| `network.report_hosted_games` | `true` | `HALO_NET_REPORT_HOSTED` | The stats of the games this machine hosts: a listed game's carnage report, its Delta Stats (`network.report_events`) and the host's own players' claims of their lines. `false`: none of them are sent, and the game stays listed (`network.list_hosted_games`). On the PRIVACY page of Network Settings (Chupathingy menus) and the setup screen's Network tab. |
| `network.report_joined_games` | `true` | `HALO_NET_REPORT_GAMES` | When an internet game this machine joined ends, the game sends `network.browser_url` its scores as this machine saw them, with this copy's player ID, and confirms this machine's players' lines in the host's report of the game (`POST /v1/claim`), which puts the game on their profiles. `false`: neither, for games this machine joins. Games it hosts are still reported and confirmed (unless `network.report_hosted_games` is off). On the PRIVACY page of Network Settings (Chupathingy menus) and the setup screen's Network tab. |
| `network.report_events` | `true` | `HALO_NET_REPORT_EVENTS` | Delta Stats: the games this machine hosts are recorded (kills with weapons and positions, accuracy, medals, objectives, vehicles, pickups) and sent to `network.browser_url` when each ends. Players are their names, never a hardware ID or an address; an OpenCE player is only their name, team and that game's score, place, kills and deaths. `false`: no events are recorded or sent. On the PRIVACY page of Network Settings (Chupathingy menus) and the setup screen's Network tab. The carnage report of a hosted game is separate: it is sent while the game is listed (`network.list_hosted_games`), unless `network.report_hosted_games` is off, which stops both. Refer to `docs/delta/stats.md`. |
| `discord.application_id` | the application of the project (Chupathingy) | `HALO_DISCORD_APPLICATION` | The Discord application the game shows as. Empty: no Discord. |
| `discord.presence` | `"full"` | `HALO_DISCORD_PRESENCE` | What Discord shows: `"full"` (game type, map, score, players, time, pictures), `"minimal"` (only "Playing Chupathingy") or `"off"`. Network Setup in the PC menus. |
| `discord.show_server_name` | `true` | `HALO_DISCORD_SHOW_SERVER_NAME` | `true`: Discord shows the name of the network game. |
| `discord.show_join` | `true` | `HALO_DISCORD_SHOW_JOIN` | `true`: while this machine hosts a public game (in the server browser, no password), Discord friends can join it: Join and Ask to Join on your profile, and a Join card for an invite sent in a chat. |
| `discord.accept_join_requests` | `false` | `HALO_DISCORD_ACCEPT_JOIN_REQUESTS` | `true`: the game accepts every Ask to Join for the public game you host. `false`: Discord handles the request. |
| `discord.register_launch` | `true` | `HALO_DISCORD_REGISTER_LAUNCH` | `true`: once connected to Discord, the game tells it how to start Chupathingy, as Discord's own SDK does. Then Discord shows Join to friends whose game is closed, and starts the game for it. Windows: `HKEY_CURRENT_USER\Software\Classes\discord-<application>`. Linux and FreeBSD: `discord-<application>.desktop` in `~/.local/share/applications`. macOS: the app becomes the handler of `discord-<application>://`. An entry of another program's is left alone. `false`: nothing is registered. |
| `update.auto` | `true` | `HALO_UPDATE_AUTO` | `true`: at start-up, the game looks for a new version. Refer to "Updates". `false`: the game does not look. |
| `update.channel` | `"release"` (a test build: `"testing"`, a nightly: `"nightly"`) | `HALO_UPDATE_CHANNEL` | Which builds to update to. `"release"`: releases. `"testing"`: test builds and releases. `"nightly"`: nightlies, test builds and releases. Refer to "Update channels". |
| `update.offer_64bit` | `true` | `HALO_UPDATE_OFFER_64BIT` | The 32-bit Windows build only. `true`: on 64-bit Windows, when the game looks for a new version, it offers the 64-bit build once. `false`: it doesn't, and "Keep 32-bit" writes this. |
| `crash_reports.upload` | `"ask"` | `HALO_CRASH_REPORTS` | Desktop builds (releases and nightlies). `"yes"`: the game sends a report of each crash to the developers, through `network.browser_url`. `"no"`: the game sends no reports. `"ask"`: the game asks after the next crash (on Linux and macOS, when it starts the next time) and writes the answer here. On the PRIVACY page of Network Settings (Chupathingy menus) and the setup screen's Network tab. Refer to "Crash reports" below and in [port/windows/README.md](../windows/README.md#crash-reports). |
| `debug.update_answer` | `""` | `HALO_UPDATE_ANSWER` | The answer to the update question, for automatic tests: `yes`, `no` or `never`. Empty: the game asks. |
| `debug.random_seed` | `0` | `HALO_RANDOM_SEED` | The random seed of the games that this machine hosts, and of their bots. With the same seed, a game with only bots is the same each time. Use this setting to compare two builds. `0`: a new seed for each game. |
| `debug.dump_url` | `""` | `HALO_DUMP_URL` | Where SEND MY LOGS sends them, for tests. Empty: the log dump site. |
| `debug.log_full_paths` | `false` | `HALO_LOG_FULL_PATHS` | `true`: folder paths are written whole in `debug.txt` and the console, with this computer's account name. `false`: your home folder is written as `~` (`%USERPROFILE%` on Windows). Don't post a `debug.txt` written with this on. Takes effect at the next start. |
| `debug.medal_test` | `""` | `HALO_MEDAL_TEST` | Tests: medals shown on the first player's HUD every 4 seconds, by their keys split by spaces (`"double_kill killing_spree"`), with `display.medals` on. |
| `debug.voice_test` | `""` | `HALO_VOICE_TEST` | Voice chat tests: `"tone"` (a 440 Hz tone) or a WAV file (16-bit, 48 kHz) in place of the microphone, and each voice heard logged once a second. Release builds ignore it. |
| `debug.audio_probe`, `debug.audio_capture_seconds` | `""`, `0.0` | `HALO_AUDIO_PROBE`, `HALO_AUDIO_CAPTURE_SECONDS` | Sound checks (`port/linux/game/audio_probe.c`): a probe file to run, which loads its map, plays its sounds at its spots, records them and quits (compare with `tools/audio_probe_compare.py`); or this many seconds of each game's sound recorded, with a log of the player's position and every sound started. |
| `debug.network_test_items`, `debug.network_test_pickup_every`, `debug.network_test_melee`, `debug.network_test_bomb`, `debug.network_test_bomb_save` | `0.0`, `0.0`, `0.0`, `0.0`, `false` | `HALO_NETWORK_TEST_ITEMS`, `HALO_NETWORK_TEST_PICKUP_EVERY`, `HALO_NETWORK_TEST_MELEE`, `HALO_NETWORK_TEST_BOMB`, `HALO_NETWORK_TEST_BOMB_SAVE` | More automatic test steps, each every this many seconds: every machine logs its items for `tools/item_sync_check.py`, the pickup repeats, a melee blow between two players, and in a Bomb test the last player is stood on the bomb and then put in the goal (with `_save`, a defender saves it as it arms). `0`: never. |
| `debug.exit_after` | `0.0` | `HALO_EXIT_AFTER` | The game stops after this number of seconds. `0`: never. |
| `debug.screenshot_directory`, `debug.screenshot_every` | `""`, `0` | `HALO_SCREENSHOT_DIR`, `HALO_SCREENSHOT_EVERY` | The game writes each Nth frame to this folder as a BMP file. |
| `debug.screenshot_window` | `false` | `HALO_SCREENSHOT_WINDOW` | `true`: those screenshots are of the window as shown, with the overlay's screens (Online Games and others) on the frame. |
| `debug.hidden_window`, `debug.null_renderer` | `false` | `HALO_HIDDEN_WINDOW`, `HALO_NULL_RENDERER` | `true`: no visible window, or no graphics. |
| `debug.frame_log` | `""` | `HALO_FRAME_LOG` | A file to write a line to for each frame drawn once a determinism replay's game has started: the tick, the frame's microseconds, the game thread's CPU microseconds (`-1` where not known). The fixed benchmark, `tools/bench.py`, reads it to compare builds and renderers (bgfx against OpenGL) over the same ticks. Empty: none. |
| `debug.freeze_at_tick` | `0` | `HALO_FREEZE_AT_TICK` | The game stops at this tick of a map, as `game_speed 0` does, and keeps drawing it, so every run shows the same moment: `tools/renderer_gate.py` compares OpenGL's and bgfx's pictures this way. With it, the console's `screenshot <name>` saves the next frame as `screenshots/<name>.png`. `0`: never. |
| `debug.frame_hitches` | `0` | `HALO_FRAME_HITCHES` | Log each frame in a map's first minute that comes more than this many milliseconds after the one before it, then how many there were: the measure of what was still made in play. `33` is two frames at 60 Hz; a software renderer needs more. `0`: none. |
| `debug.draw_every_shader` | `false` | `HALO_DRAW_EVERY_SHADER` | Draw a map's first frame first, unseen, through every shader its tags hold, so its shader list (`display.prepare_shaders`) has them all: how `tools/shader_keys.py` makes the stock maps' list. Based on work by goatbutt and the OpenH1 team. |
| `debug.gpu_stats`, `debug.gpu_trace_frame`, `debug.gpu_trace_constants`, `debug.gpu_dump_shaders`, `debug.texture_dump_directory`, `debug.texture_log`, `debug.gl_debug`, `debug.texture_no_cache` | off | `HALO_GPU_STATS`, `HALO_GPU_TRACE`, `HALO_GPU_TRACE_CONSTANTS`, `HALO_GPU_DUMP_SHADERS`, `HALO_TEXTURE_DUMP`, `HALO_TEXTURE_LOG`, `HALO_GL_DEBUG`, `HALO_TEXTURE_NO_CACHE` | Tools to find problems in the graphics: counts for each frame, all the GL state of one frame, the GLSL code, the textures. |
| `debug.gpu_draw_list`, `debug.gpu_capture` | off | `HALO_GPU_DRAW_LIST`, `HALO_GPU_CAPTURE` | The draw list: with it on, the console's `draw_list` (or `draw_list <name>`) writes the next frame's draws and clears to `logs/draw-list-<name>.txt`, one line each with its vertex shader (id and code hash), pixel shader (combiner hash), textures (format, size, pixel hash), target, viewport, states, primitive count and what the renderer did with it (drawn, or skipped and why). OpenGL and bgfx write the same form from the same state, so `python3 tools/draw_hash.py lists a.txt b.txt` names the first draw two renderers or two builds did differently at one camera spot (`debug_camera_load`). `debug.gpu_trace_frame` writes the list of its frame too. On bgfx the list also notes each view and bgfx's times for it; with `debug.gpu_capture` on Metal (and the game started with `MTL_CAPTURE_ENABLED=1` in its environment) the frame is also captured beside it as a `.gputrace` for Xcode (a few hundred MB). For Vulkan or Direct3D 11, start the game from RenderDoc and capture there (RenderDoc's own key). With the `bgfx` renderer `debug.gpu_stats` also logs each vertex and pixel shader pair a draw was left out for, once, and why (failed, or not made yet), and the game's `rasterizer_wireframe` draws the triangles' edges as on OpenGL. |
| `debug.bgfx_telemetry` | `false` (`true` in bgfx tester builds) | `HALO_BGFX_TELEMETRY` | With the `bgfx` renderer, the numbers a tester's debug.txt needs: at the start the build, renderer, GPU, driver, window and present mode; each minute bgfx's handles in use against its limits (textures, frame buffers, buffers, programs, shaders, uniforms, occlusion queries), any memory bgfx reports, the frame times (min, average, 99th percentile, max) and the shaders and pipelines made in that minute with the slowest; and one loud line the first time bgfx cannot make a handle of a kind. A bgfx tester build is one whose version ends in `-bgfx.<n>` (made by hand from the bgfx-testing branch): it also draws with `bgfx` by default, OpenGL one choice away on the RENDERER row, and never asks Mac players about Metal. |
| `debug.discord_log` | `false` | `HALO_DISCORD_LOG` | Log each activity sent to Discord, without the invite. |
| `debug.menu_open` | `""` | `HALO_MENU_OPEN` | Start on this screen of the menus (`main_menu/settings_select/...`, as `port/assets/menus` names it), a player profile being edited, to look at it. A settings screen's `#view=<name>` opens that nested list (`#view=buttons`). |
| `debug.draw_hash`, `debug.draw_hash_trace` | `false`, `-1` | `HALO_DRAW_HASH`, `HALO_DRAW_HASH_TRACE` | The draw-stream hash: each frame, a line in the log with a hash of every draw and clear the game gave the renderer in order (`stream`), the same in any order (`set`) and the frame's colours (`picture`, OpenGL only), to show that a change to the renderer draws the same frames. `tools/draw_hash.py` compares two settings of a build this way on frozen views. With `_trace`, every draw of the first frame at that tick is logged with its parts' hashes, to find what differs. Consoles: with their developer tools only. |
| `debug.fixed_step` | `false` | `HALO_FIXED_STEP` | A repeatable run for the draw hash: every frame is one tick (a thirtieth of a second) of game time however long it took to draw, and each game starts from the same random numbers (`debug.determinism_seed`), so frame by frame two runs show the same moment. With `display.interpolation` on. Consoles: with their developer tools only. |
| `debug.gpu_skip_vertex_shaders`, `debug.gpu_debug_expression`, `debug.gpu_debug_flat`, `debug.gpu_debug_texture0` | off | `HALO_GPU_SKIP_VS`, `HALO_GPU_DEBUG_EXPR`, `HALO_GPU_DEBUG_FLAT`, `HALO_GPU_DEBUG_T0` | Tools to find problems in the graphics: skip the draws of a vertex shader, or replace the output of all pixel shaders with a GLSL expression (for example `t0.rgb`). |
| `debug.map_repositories` | `""` | `HALO_MAP_REPOSITORIES` | Tests: the community map repositories a missing map is asked from, their addresses split by spaces (`tools/test_map_repo.py`'s fake one). Empty: HaloNet's. |
| `debug.network_test`, `debug.network_test_start`, `debug.network_test_kill`, `debug.network_test_score`, `debug.network_test_shoot`, `debug.network_test_shoot_walls`, `debug.network_test_vehicle`, `debug.network_test_pickup`, `debug.network_test_pickup_weapon`, `debug.network_test_fall`, `debug.network_test_bomb_in_goal`, `debug.network_test_bomb_throw`, `debug.network_test_bomb_keep`, `debug.network_test_mcc_request`, `debug.network_test_team_change`, `debug.network_test_pause`, `debug.network_test_moderate`, `debug.network_test_moderate_time`, `debug.network_test_local_players`, `debug.network_test_split_leave`, `debug.network_test_password`, `debug.network_test_invite_file`, `debug.network_test_name`, `debug.test_input` | off | `HALO_NETWORK_TEST`, `HALO_NETWORK_TEST_START`, `HALO_NETWORK_TEST_KILL`, `HALO_NETWORK_TEST_SCORE`, `HALO_NETWORK_TEST_SHOOT`, `HALO_NETWORK_TEST_SHOOT_WALLS`, `HALO_NETWORK_TEST_VEHICLE`, `HALO_NETWORK_TEST_PICKUP`, `HALO_NETWORK_TEST_PICKUP_WEAPON`, `HALO_NETWORK_TEST_FALL`, `HALO_NETWORK_TEST_BOMB_IN_GOAL`, `HALO_NETWORK_TEST_BOMB_THROW`, `HALO_NETWORK_TEST_BOMB_KEEP`, `HALO_NETWORK_TEST_MCC_REQUEST`, `HALO_NETWORK_TEST_TEAM_CHANGE`, `HALO_NETWORK_TEST_PAUSE`, `HALO_NETWORK_TEST_MODERATE`, `HALO_NETWORK_TEST_MODERATE_TIME`, `HALO_NETWORK_TEST_LOCAL_PLAYERS`, `HALO_NETWORK_TEST_SPLIT_LEAVE`, `HALO_NETWORK_TEST_PASSWORD`, `HALO_NETWORK_TEST_INVITE_FILE`, `HALO_NETWORK_TEST_NAME`, `HALO_TEST_INPUT` | Automatic tests of system link (`game/network_test.c`). Refer to `NETCODE.md`. |
| `debug.map_fetch_folder`, `debug.map_fetch_result`, `debug.map_fetch_name`, `debug.map_fetch_held`, `debug.map_fetch_maximum` | `""`, `""`, `""`, `""`, `512` | `HALO_MAP_FETCH_FOLDER`, `HALO_MAP_FETCH_RESULT`, `HALO_MAP_FETCH_NAME`, `HALO_MAP_FETCH_HELD`, `HALO_MAP_FETCH_MAXIMUM` | The map bot's fetch (`debug.network_test = "fetch:<host>"`): the folder the map goes in, the result file (empty: `result.json` in the folder), the map it came for (its file's name; empty for any), the map versions already held (8 hex digits each, commas between), and the largest map taken in MB (up to 512). Refer to "Map sharing". |
| `debug.test_gamepads` | 0 | `HALO_TEST_GAMEPADS` | Virtual gamepads (SDL's, up to 4) for tests of split screen: `debug.test_input`'s `menu:` script presses their buttons and sticks as `pad<n>:<button>` (`pad2:a`, `pad1:rs_left`) and takes them out and back with `pad<n>:unplug` and `pad<n>:plug`. |
| `debug.join_screen` | `""` | `HALO_JOIN_SCREEN_PREVIEW` | The join screen over the main menu once, with nothing joined, for tests and screenshots: `"connecting"` or `"downloading"`, then `":<game name>"` if you like. B closes it. |
| `debug.prompt_device` | `""` | `HALO_PROMPT_DEVICE` | Draws every button prompt for one device, whatever is used, for screenshots and tests: `keyboard`, `xbox`, `playstation`, `nintendo`, `steam_deck`, `wiiu` or `steam_controller` (`src/ui_overlay.c`). Empty: the device used last, as `src/xinput_sdl.c` tells it (a Steam Deck and a Steam Controller by Valve's USB numbers, `include/halo_prompt_schemes.h`). |
| `debug.determinism`, `debug.determinism_hashes`, `debug.determinism_positions`, `debug.determinism_ticks`, `debug.determinism_seed` | off | `HALO_DETERMINISM`, `HALO_DETERMINISM_HASHES`, `HALO_DETERMINISM_POSITIONS`, `HALO_DETERMINISM_TICKS`, `HALO_DETERMINISM_SEED` | The input-replay check of the simulation (`game/determinism_check.c`, `tools/test_determinism.py`): `record:<file>` writes every tick's player actions, `replay:<file>` plays them back, with a line of hashes of the game's state after each tick, and each player's unit position, velocity and vitality (for the trick replays, `tools/test_tricks.py`). A recording keeps its seed and the host's rules that change the simulation (`network.air_turn_aim`), and a replay plays by those, whatever its own settings say. |
| `debug.ce_replay_check` | `false` | `HALO_CE_REPLAY_CHECK` | The check of the Custom Edition corrections' replay (`game/ce_replay.c`, `tools/test_ce_replay.py`): in a game hosted here, the first player's biped is run again every half second from a snapshot of its state, as a server's correction runs it, and the log says how far the replay ends from the game's own run. It changes the game it checks, so it runs only in a solo game (never with other players or on a Custom Edition server). Off by default. |
| `controls.walk` | `""` | `HALO_KEY_WALK` | A walk key: while held, the keyboard moves at half speed, as a stick pushed halfway does, so a keyboard player can walk as a controller's can. Empty, the default, is none, as before. Controls Setup's Movement: Walk. |
| `controls.delta` | `"F3"` (macOS: `"F3, Backslash"`) | `HALO_KEY_DELTA` | The keys that open and close the Delta Guide (`game/guide.c`), separated by commas: `"F3"` to `"F8"` (F9 and F10 are the screenshot and clip keys), or another key the game doesn't use (never \`, the console's). On a Mac, F3 is Mission Control and the F keys are the Mac's own unless fn is held, so the Mac's default adds the backslash key (`Backslash`), and the Delta Guide's prompts there show it. The Delta Guide's SETTINGS has OPEN KEY to pick. Not on the consoles yet. |
| `controls.delta_button` | `true` | `HALO_DELTA_BUTTON` | The first player's controller Guide button opens the Delta Guide, where SDL can read it (Steam and the Xbox Game Bar may keep it). Split screen's other players never open it, and it doesn't open over chat typing. The Delta Guide's SETTINGS has GUIDE BUTTON, named as the controller in use names it (PS BUTTON, HOME BUTTON, STEAM BUTTON). |
| `controls.screenshot` | `"F9"` | `HALO_KEY_SCREENSHOT` | Saves a screenshot (`src/capture.c`): what the window shows, the HUD, the Delta Guide, Online Games and the other overlay screens included (not the black bars, and not the toast of the screenshot before), at the window's size, as a PNG in `<data root>/screenshots/`, named `<map>_<YYYY-MM-DD_HH-MM-SS>.png`. Print Screen always works too. With OpenGL it is read back without waiting for the GPU; the bgfx renderer's screenshot of the window waits for it, a one-frame hitch per screenshot. Written on a thread of its own. Desktop only (`HALO_CONSOLE_NO_CAPTURE`). |
| `controls.capture_buttons` | `false` | `HALO_CAPTURE_BUTTONS` | A controller takes screenshots too: its Share button, or Back and the right stick together. Back and the left stick save a clip. |
| `controls.clip` | `"F10"` | `HALO_KEY_CLIP` | Saves the last `clips.seconds` as an MP4 in `<data root>/clips/`, named as screenshots are, when `clips.enabled` is on (`src/capture_clips.c`). |
| `clips.enabled`, `clips.seconds` | `false`, `30` | `HALO_CLIPS`, `HALO_CLIPS_SECONDS` | Keep the last 5 to 120 seconds of the game encoded in memory, picture and sound, for `controls.clip`: H.264 where the system has an encoder FFmpeg can drive (the hardware's on macOS through VideoToolbox, up to 1920x1080 at 60; Windows's own through Media Foundation, up to 1280x720 at 30), else FFmpeg's MPEG-4 Part 2 (up to 1280x720 at 30), which browsers and Discord don't play; AAC sound. The renderer scales and reads the frame back behind fences and lends it to an encoder thread; nothing runs while off. Read at start. `debug.clips_software` forces the software encoder, for tests. |
| `delta.hold_back` | `false` | `HALO_DELTA_HOLD_BACK` | Holding Back (a controller's, or F1) about 0.6 s in the menus opens the Delta Guide. While it is on, the menus get Back only once it is let go (a tap), never for a hold, so a hold on the main menu doesn't also ask to quit. Off by default, as the Xbox's Back acts on press. |
| `delta.menu_item` | `false` (Android: `true`) | `HALO_DELTA_MENU_ITEM` | The Delta Guide on the main menu (DELTA before QUIT, in the Chupathingy menus), and under ONLINE GAMES in the Multiplayer menu, each opening it on PARTY. Off by default: the Delta Guide is summoned like an overlay (its key, the Guide button, Back held), and the main menu says so instead (`delta.hint_shown`). On by default on Android, where a touch screen has no Guide button. The Delta Guide's SETTINGS has SHOW IN MENUS. It takes effect the next time the menus load. |
| `delta.hint_shown` | `0` | `HALO_DELTA_HINT_SHOWN` | How many times the main menu has said how to open the Delta Guide ("Press F3 for the Delta Guide", or a controller's way when one was used last: "Hold Back for the Delta Guide" with `delta.hold_back`, else "Press the Guide button", never on a Mac, where macOS often keeps the Home button; each button named as that controller names it: "Hold Share" and "Press the PS button" on a PlayStation controller, "Hold Minus" and "Press the Home button" on a Nintendo one). It says so the first 3 times the main menu is reached (counted once drawn), then no more, and never with `delta.menu_item` on. |
| `delta.pause_menu` | `true` | `HALO_DELTA_PAUSE_MENU` | The Delta Guide in the pause menu of a multiplayer game or a network co-op game, after CONTROLS, in both menu sets. A campaign played on one machine (alone or split screen) has none in its pause menu. |
| `delta.guide_background` | `"auto"` | `HALO_DELTA_GUIDE_BACKGROUND` | What the Delta Guide draws behind its panel: `"plain"`, a dark shade over the game, `"cellwall"`, the Xbox dashboard's cell wall (a mesh inside a slowly turning sphere, as the TeamUIX site draws it) in the theme's colors (the dashboard's own per skin, from Theseus), or `"auto"`, the cell wall with Dashboard Green and the shade with the other themes. The Delta Guide's SETTINGS has BACKGROUND (AUTO, PLAIN, CELLWALL). OpenGL ES 2 builds draw the shade. |
| `delta.confirm_button` | `"bottom"` | `HALO_DELTA_CONFIRM_BUTTON` | The controller button that picks in the Delta Guide: `"bottom"`, the Xbox's A, or `"right"`, as Nintendo's controllers have it, with the bottom one going back. The Guide's prompts show the buttons that way while it is open. Only the Delta Guide: the game's own menus, the HUD and the keyboard's Enter and Escape keep theirs. The Delta Guide's SETTINGS has CONFIRM BUTTON (GUIDE, under CONTROLLER). |
| `delta.rumble` | `false` | `HALO_DELTA_RUMBLE` | A short buzz on the first player's controller when A is pressed in the Delta Guide where it does nothing (no A in the prompt bar). Off by default, as the game's own menus have none. The Delta Guide's SETTINGS has RUMBLE (GUIDE, under CONTROLLER). |
| `delta.notify_in_game` | `false` | `HALO_DELTA_NOTIFY_IN_GAME` | The Delta Guide's notifications (a new invite or friend request) during a game. They always show in the menus. |
| `delta.notify_online` | `false` | `HALO_DELTA_NOTIFY_ONLINE` | A notification in the menus when a friend comes online. Never during a game. |
| `delta.bring_party` | `true` | `HALO_DELTA_BRING_PARTY` | The Delta Guide's BRING PARTY TO MY GAME: when you lead a party, the games you join or host are told to its members, who follow you (each can stay with B). |
| `delta.follow_leader` | `"ask"` | `HALO_DELTA_FOLLOW_LEADER` | When your party's leader goes to a game: `"ask"` gives you a few seconds to stay and then follows, but in a game you stay unless you press join. `"always"` follows when the seconds run out, in a game too. `"never"` doesn't offer it. FOLLOW LEADER in the Delta Guide's PARTY. |
| `debug.party_test` | `""` | `HALO_PARTY_TEST` | Party steps once the menus are up, separated by commas, for tests: `"create"`, `"join:<code>"`, `"invite:<handle>"` or another action. |
| `debug.delta_open` | `false` | `HALO_DELTA_OPEN` | Opens the Delta Guide once the menus or a map are up, for tests and screenshots. |
| `debug.delta_toast` | `""` | `HALO_DELTA_TOAST` | Shows a test notification with this text once the main menu is up. |
| `debug.delta_section` | `""` | `HALO_DELTA_SECTION` | The section `debug.delta_open` opens on, by name (`PARTY`, `CLAN`). Empty: the first. |
| `debug.delta_row` | `-1` | `HALO_DELTA_ROW` | With `debug.delta_open`, chooses this row of the section it opened on once the row is there, for screenshots. |
| `debug.battery` | `""` | `HALO_BATTERY` | A battery for the Delta Guide's card to show, for screenshots: its percent, with `c` after it while charging (`"40"`, `"40c"`). Empty: the real one. The card shows the battery only on one or charging (a laptop or a handheld), from 15% down in the warning color; a desktop shows nothing. |
| `debug.delta_test` | `""` | `HALO_DELTA_TEST` | Buttons pressed in the Delta Guide once `debug.delta_open` opened it, one at a time, separated by `;` (`up`, `down`, `left`, `right`, `a`, `b`, `x`, `y`, `lb`, `rb`, `start`, `back`, `lt`, `rt`), for tests. Debug builds only: a release build (`--release`) ignores it. |
| `debug.chat_test` | `""` | `HALO_CHAT_TEST` | A script of text chat for the tests (`game/chat.c`): `"<seconds>:<what>[:<text>]"` steps separated by `;`, from when this copy is in a game: `all` and `team` say a line, `server` says one as the host's server, `mute` and `unmute` mute a machine as a moderator does (the host), `localmute` mutes one for this copy, `log` and `close` open and close the log, `type` shows a line being typed. |
| `debug.structure_culling` | `true` (`false` on a console with `HALO_CONSOLE_NO_STRUCTURE_CULLING`) | `HALO_STRUCTURE_CULLING` | Skips the level's surfaces that are off screen or face away. Turn it off to draw them as the original game does, to check whether a missing wall comes from this. Read as each map loads. |
| `debug.touch_targets` | `false` | `HALO_TOUCH_TARGETS` | Outlines the tap targets of the menus (item green, value blue, list slot yellow, legend button red, the band beside the slots of a list orange, keys of the on-screen keyboard white), marks where the last finger went down and the last tap landed for 3 seconds, and logs each tap with the target that it hit (for a value, also where it splits into previous and next): to judge the accuracy of touch. |
| `debug.solo_game` | retired | `HALO_SOLO_GAME` | The older name of `game.start_with_one_player`. An old config.toml that has it still loads: a `true` moves to `game.start_with_one_player` once, and the old line is taken out. `HALO_SOLO_GAME=1` still turns `game.start_with_one_player` on for one run. |
| `controls.guide`, `controls.guide_button`, `guide.*`, `debug.guide_*` | retired | `HALO_KEY_GUIDE`, `HALO_GUIDE_*` | The names of the Delta Guide's settings until 0.9.1. An old config.toml that has them still loads: each value a player chose moves to its new name (`controls.delta`, `controls.delta_button`, `delta.*`, `debug.delta_*`) once, the old lines and the empty `[guide]` section are taken out, and nothing is asked. The old environment variables still work when the new one isn't set. |
| `debug.network_latency`, `debug.network_loss`, `debug.network_corrupt`, `debug.network_corrupt_stream`, `debug.network_corrupt_after` | `0` | `HALO_NETWORK_LATENCY`, `HALO_NETWORK_LOSS`, `HALO_NETWORK_CORRUPT`, `HALO_NETWORK_CORRUPT_STREAM`, `HALO_NETWORK_CORRUPT_AFTER` | The game holds all the data that it receives for this number of milliseconds, ignores this percentage of the datagrams, and damages this percentage of the datagrams it receives, and this percentage of its reads of streams, at random (bytes changed, cut short, stretched or replaced), from this many seconds after the start. Use the first two to test the netcode as on the internet, and the others to test that nothing another machine sends can crash the game (a damaged stream is closed, so a little goes a long way; a host's messages to its own client are damaged too, so start damaging once the game has started). |
| `debug.show_all_games` | `false` | `HALO_SHOW_ALL_GAMES` | Online Games and the Server Browser list every game, including those this build can't join (newer or older network versions, GOAT H1 games closed to other builds), marked by version, for tests. Off, they list only games you can join. |
| `debug.telnet_console`, `debug.telnet_console_port` | `false`, `2323` | `HALO_TELNET_CONSOLE`, `HALO_TELNET_CONSOLE_PORT` | The game listens on 127.0.0.1, on this port, for a script console (connect with telnet). The console has no password, so only this computer can reach it. |

With Mesa drivers, the game sends its GL calls through the GL thread of
Mesa. To stop this, set the environment variable `mesa_glthread=false`.

### Tuning

The `[tuning]` section (`config_tuning_apply` in `port_config.c`) holds the
performance knobs that change only what is drawn, never the simulation, so
a game plays the same on every machine whatever they say. Every default is
the build's own, which is the retail game on the desktop and the original
Xbox; the Xbox 360, Wii U and Switch already start with their own light and
particle caps.

The knobs are the settings themselves. `tuning.preset` does not copy them
into `[tuning]`: it changes what an unset knob means, so
`display.particle_limit` and the others keep working as before and stay the
one place each value lives. A knob given by `config.toml` (as a value, not
commented out) or by its environment variable keeps that value; the others
take the preset's, or their default. A preset never raises a limit above
the build's own default (the Xbox 360's 1024 particles stay 1024 in
`"lan-party"`). Writing a knob from the menus makes it the player's;
setting it back to its default (Defaults, `config_reset`) makes it follow
the preset again.

Each knob is checked: a number out of its range is held in it (the light
limits 0 to the renderer's most, `display.particle_limit` 0 to the particle
pool, `tuning.texture_cache` 19 to 512 MB before the console's own limit),
and a word that is none of a knob's is its default, each said once in the
log. Nothing in it can stop the game from starting.

The log lines, short and the same on every build, so they can be searched:

    tuning: at=boot preset=potato lights=8(preset) specular=2(preset) particles=512(hand) ... present=vblank
    tuning: differs from the defaults: preset=potato lights=8(preset) specular=2(preset) particles=512(hand) ...
    tuning: change particles=4096->512(hand)
    tuning: at=map preset=potato lights=8(preset) ...
    tuning: did lights=-2.1 shine=-1.0 sprites=-35.2 shadows=-3.0 passes=-shine,-reflections (a frame, over 300 frames)

A value is followed by where it came from when that is not the default:
`(preset)`, `(hand)`, `(clamped)` or `(invalid)`. `at=map` is written at each
map's start (`game_initialize_for_new_map`). `did` is written every 300
frames while a knob or limit leaves something out (`render_tuning_count`
in `source/render/render.c`, counted where each is left out): a frame's
average of the dynamic lights let go (`lights`) and lit without their shine
(`shine`), the particles let go or not made (`particles`), the loose
particles' sprites thinned (`sprites`), the shadows (`shadows`, those the
Xbox's 30 pixels would have cast) and objects (`objects`) left out, and the
passes `tuning.effects` left out (`passes`), with `a network game` when the
holds below apply. A crash report's JSON has the
log's last line as `"tuning"` (from `preset=`), and Send my logs sends it
as a `tuning` field and in its note. The dedicated server has no knobs and
writes none of these lines.

Fairness: in a network game `display.particle_limit` is held at the Xbox's
1024 or more (`source/effects/particles.c`), since smoke and dust hide
players, and the log says so once (`tuning: display.particle_limit 512 held
at 1024 in a network game`). The light limits only choose which lights
light the level; every light still lights the players near it.

The drawing knobs (`render_tuning` in `source/render/render.c`, read again
when the settings change) are held the same way in a network game:
`tuning.particle_thinning` only thins past the Xbox's 1024 loose particles
in view and never a particle system's mist, steam or smoke;
`tuning.effects` always draws the detail objects, weather, contrails and
lens flares; and `tuning.object_cull_pixels` leaves out only items lying
around, never a player, vehicle, projectile or anything that could be
cover. The decals, the shine and reflections that `tuning.effects` leaves
out and `tuning.shadow_pixels` are not held: they are cosmetic, local
and never sent. Each holding is said once a value (`tuning: effects=minimal draws
the grass, weather, contrails and lens flares in a network game`). A
determinism replay (`debug.determinism`) counts as a local game for them,
so `tools/test_determinism.py --tuning-most` and `tools/bench.py` see all
they do. They leave out only sprites and passes, after the game's own
bookkeeping for them, so the simulation is the same: `--tuning-most`
replays a retail recording with every knob at its most and checks every
tick's hashes.

The ideas for these four come from Bruno Santana's modified build of Lord
BirchWood's Vita port. The code here is our own.

Not knobs yet: explosion particles, decal draw distance and
tire tracks. Each needs engine work, sized first by testers'
`console.perf_log` lines.

## Updates

The builds from GitHub Actions (refer to [docs/install.md](../../docs/install.md#download))
can update themselves. At start-up, the game asks GitHub for the latest
release. The game does not wait for the answer. If the latest release is not
newer, the game does nothing.

If the latest release is newer, the game asks: "Do you want to update?"

- Select "Yes" to update. The game downloads the release for this platform,
  replaces its files and starts the new version. The old files get the
  extension `.old`. The new version deletes them.
- Select "No" to continue. The game asks again at the next start.
- Select "Do not ask again", then "Yes", to stop the questions. The game
  writes `auto = false` in the `[update]` section of `config.toml`. To get
  the questions again, set `auto = true`.

### Update channels

`update.channel` picks the builds the game updates to: `"release"` (the
default), `"testing"` or `"nightly"`. The test builds and the nightlies look
for updates too, and start on their own channel.

- Release reads the latest release, as above.
- Testing also reads the testing channel's list,
  `releases/download/testing/updates.json`, on the fixed `testing`
  pre-release. The list names the newest test build's files on its own
  pre-release (`v0.9.1-testing`).
- Nightly also reads the nightly channel's list,
  `releases/download/nightly/updates.json`.

The game offers the newest of these, and never a build older than the one it
runs. Versions are in this order: by their numbers, then the hotfix letter,
then a release before all test builds and nightlies of its version. The test
builds and the nightlies are `<version>-testing.<serial>` and
`<version>-nightly.<serial>`. The serial is the time the build was made
(`202611101530`, UTC). They are in the order they were built, whatever their
channel:

    0.9.0d < 0.9.1-nightly.202611100400 < 0.9.1-testing.202611101200
           < 0.9.1-nightly.202611110400 < 0.9.1 < 0.9.2-testing.202611200900

So after a test build, a player who goes back to Release keeps it until the
next release newer than it.

A channel's list has `"channel": "testing"` or `"nightly"`, and its version
must be that channel's. It is signed like a release's (`updates.json.sig`),
by the prerelease key (`src/update_prerelease_key.h`) or a release key. The
prerelease key is trusted for the testing and nightly lists only, never for a
release's list or zip. A release's list says `"channel": "release"` from
0.9.1 on; the builds before it skip that field. Android checks a channel's
list only on Android 13 or later (Ed25519); before that it offers releases
only.

The 32-bit Windows build on 64-bit Windows also offers the 64-bit build,
once. The 32-bit graphics drivers crash much more often. "Yes" installs the
64-bit build of the new version, or of the version you have, and your saves
and settings stay. "Keep 32-bit" writes `offer_64bit = false` in the
`[update]` section of `config.toml`, and the game doesn't ask again.

Under gamescope (the Game Mode of the Steam Deck), the game does not ask,
because a system dialog stops the game there. The main menu's version line
says the new version is out, and the log has it. To update, pick INSTALL
UPDATE in Settings > Network Setup > Updates (it shows up once a new version is
found), or UPDATE on the setup screen's UPDATES tab. Both show the download
and any error on the page itself, with no window or dialog, so they work in
Game Mode too.

An update that finishes downloading during a game waits: the files are put
in place and the game restarts only once you are back at the main menu (a
host's game would otherwise end for everyone). The page and the version line
say so meanwhile.

After an update, the game restarts as the same process (on Linux it
`execve`s the new version, with the same arguments, as it exits), so Steam
and gamescope keep the game's window. If the game dies before that, a small
watcher process it left behind starts the new version instead. An AppImage is replaced by the new one under its own name and
mode, and the old one waits as `<name>.old` until the new version starts. If
the new version can't be started (its folder is mounted `noexec`, say), the
game says so on the page and keeps running.

A packaged install (a package manager's, such as the AUR's
`chupathingy-bin`) never updates itself. A package turns it on with a file
named `packaged` next to the executable, `HALO_PACKAGED=1` in the
environment, or a build made with `configure.py --packaged`. Then
`update.auto` is off and stays off, and a newer release only puts "update
Chupathingy with your package manager" on the main menu's version line and in
the log (`auto = false` in `config.toml`, or `HALO_UPDATE_AUTO=false`, stops
that look too). On Linux, the maps, `config.toml` and the logs go in the save
root's usual place, `~/.local/share/chupathingyce`, as an AppImage's do. So do
those of a game in any folder it cannot write, unless that folder has its own
`maps/` or `config.toml`.

The game downloads through HTTPS. It examines the certificate of the server
against the certificate authorities of the system: on Linux, the bundle of
the distribution (`src/posix_update.c`, with Mbed TLS); on Windows, the
certificate store of Windows (WinHTTP). The folder of the executable must
let the game write to it.

The game installs only files that the release key signed. First, it reads
the list of update files of the release (`updates.json`) and examines the
signature of the list (`updates.json.sig`). Then it downloads the file that
the list gives for this platform and examines its size and SHA-256 against
the list. A release from before version 0.8.0 has no list. For such a
release, the game examines the signature of the zip (`<zip>.sig`).

The AppImage (`chupathingyce-linux64-release.AppImage`) updates as one
file. The game downloads the new AppImage that the signed list names, checks
its size and SHA-256, and puts it in place of the AppImage it runs from,
with the same file name, so a renamed AppImage or a menu shortcut to it keeps
working. The old AppImage is kept as `<name>.old` until the next start. The
folder of the AppImage must let the game write to it. A release without a
list, or with no AppImage in its list, is not installed over an AppImage:
the game says to download the new AppImage instead. A packaged AppImage
(`HALO_PACKAGED=1`) never updates itself.

The macOS application does not replace itself yet. When a newer release is
out, it offers the release page, where you download the new application.

Builds that you make yourself have no build number. They do not look for
updates.

## Frame rate

The game calculates its world at 30 Hz, as on the Xbox. On the Xbox, the
game showed one frame for each calculation (tick). This port shows one frame
for each refresh of the display, for example at 60, 120 or 240 Hz.

Each frame shows the world between the last two ticks
(`game/render_interpolation.c`):

- After each tick, the game keeps the camera, the position of each part of
  each object, and the first-person weapon.
- Each frame mixes the last two ticks. The mix agrees with the time since
  the last tick.
- Rotations use quaternions. Positions and scales are linear.
- A teleport, a respawn or a cut of the camera does not mix. It jumps.
- After a long frame (several ticks in one frame), the camera mixes the
  last tick only, as the objects do.
- In cinematics, a camera that moves with an object (the lifepod in a30,
  a Pelican) moves with the object as it is drawn.
- In a network game, the beam of another player's flashlight follows their
  aim a little behind (two thirds of the way in a tick). Their input comes
  a tick late now and then, so their unit stops for a tick and turns twice
  as far in the next. The beam on the walls showed each of those as a jump.
- In a first-person vehicle seat, the part of the view that the vehicle
  moves (the limits and the leveling of the seat) mixes with the vehicle.
  Only your own turn mixes by the times of the frames. Thus the view is
  smooth at all frame rates, also at rates that do not divide a tick
  (144, 165, uncapped).

Thus the frames are one tick (33 ms) after the calculation. The calculation
does not change.

The direction of the view is an exception. The game reads the mouse and the
sticks in each frame. In first person, on foot, each frame points the view
where the player aims at that time (`display.direct_camera`). Thus the view
turns in the frame that the mouse moves. In a vehicle and in cinematics, the
view mixes as the other things do. Your flashlight turns with the view too
when no weapon in your hands carries it (empty-handed, or holding the flag
or the oddball): it hangs on your unit's head, which is drawn a tick behind. On Android, the view mixes as before.

To get 30 frames each second, set `display.interpolation = false`.

To see the frame rate:

1. Push \` to open the developer console.
2. Enter `display_framerate true`.

In the game of another host, the console runs only the commands that change
nothing of the game (such as `display_framerate`), and the game puts back
cheats, the game speed and the settings of the drawing that show more of
the world (such as `rasterizer_wireframe`). Refer to `NETCODE.md`.

The frame rate shows at the bottom right of the screen. It is the mean over
half a second.

## System link

The Xbox game lets 16 players on 4 machines play a system link game. This
port lets up to 128 players on up to 128 machines play. Each machine can
have up to 4 players (split screen).

One player can start a split screen game or a system link game: the lobby
does not wait for a second player or a second machine (the Xbox game did),
and other machines can join the game in progress. A player who is alone can
also start a team game. A dedicated server keeps its own rules. Refer to
[docs/dedicated-server.md](../../docs/dedicated-server.md).

- `include/halo_port_limits.h` sets the limits.
- `include/halo_port_capacity.h` sets the memory for the limits. The game
  state is 16 MB at `0x81A00000` (3.3 MB on the Xbox). The pools of objects,
  effects, particles, contrails, lights and sounds are also larger.

Obey these rules:

- All the machines in a game must use a build with the same limits.
- The port uses protocol version 2. It does not see the Xbox game or older
  builds of the port. They do not see the port.

These are the differences from the Xbox:

- The host waits up to 60 seconds (15 seconds on the Xbox) for the other
  machines to load the map.
- If a machine does not read the messages of the host for two seconds, the
  host removes it from the game.
- The saved games contain all the game state. Thus a saved game is 16 MB.
  Saved games from older builds of the port do not operate.
- In campaign and in games of up to 16 players, the game removes garbage
  (bodies, dropped weapons) as on the Xbox. In larger games, it keeps more
  garbage, in proportion to the players.
- The lobby shows the local machine and the first three remote machines.
  The other machines are also in the game.
- In free-for-all games, each player is a team.

Linux, Windows and Android machines can play in the same game. Each machine
simulates the players from the same inputs, and the host does not correct
all of the game. Thus each machine must calculate the same floating-point
results, and all the ports:

- Compile without fused multiply-add (`-ffp-contract=off`).
- Use the math functions of musl (`port/include/halo_math.h`,
  `port/third_party/musl-math`), not the math functions of the system.

### Play on one computer

More than one copy of the game can play on one computer. Each copy must
have a different loopback address. A copy with an address gets no
broadcasts. Thus each copy must send its broadcasts to the other copies.

For a host and two clients, enter these commands in three terminals:

```sh
HALO_NET_ADDRESS=127.0.0.200 HALO_NET_BROADCAST=127.0.0.201,127.0.0.202 build/linux/chupathingy
HALO_NET_ADDRESS=127.0.0.201 HALO_NET_BROADCAST=127.0.0.200 build/linux/chupathingy
HALO_NET_ADDRESS=127.0.0.202 HALO_NET_BROADCAST=127.0.0.200 build/linux/chupathingy
```

Do not give 127.0.0.1 to a copy. Each copy gets to its own address through
127.0.0.1. Linux and Windows send all of 127.0.0.0/8 to the loopback
interface.

### Test with many machines

`tools/system_link_bots.py` adds simple machines to a game. Each machine has
one player. The machines obey the system link protocol, but they do not
calculate the game or move their players.

1. Start a game on the host.
2. Enter `python tools/system_link_bots.py --host 127.0.0.200 --machines 127 --start`.

Each machine uses its own loopback address, from 127.0.0.2. The option
`--start` starts the game when all the machines are in the lobby. If the
host has no `network.address`, do not give `--host`.

## Internet play

Machines with an invite link can play system link on the internet. This
project has no server.

When a copy of the game starts to host a system link game, it makes an
invite link: `halo://join/<64 hexadecimal digits>`. What the game copies
(INVITE LINK, `network.copy_to_clipboard`) is the site's join page for it,
`https://chupathingy.org/join/<digits>`, since Discord and chat programs
make no link of `halo://`; the page's button opens the `halo://` link. The
game reads both forms wherever it reads an invite. In the same way, the Delta Guide's
COPY PARTY LINK copies `https://stats.chupathingy.org/party/<CODE>`, whose
page opens `halo://party/<CODE>`. The game writes the link
to the standard error. With `network.copy_to_clipboard` set to `true`, it
also puts the link on the clipboard. The game reads the clipboard only when you paste (PASTE
LINK, Ctrl+V), or when `network.join_from_clipboard` is `"ask"` or
`"always"`. The links of older
versions of the game (44 digits) do not operate. The game writes a message
when it gets one.

To join a game, do one of these steps:

- Open the link. The game is the handler of `halo://` links: at start it
  registers itself (on Windows, `HKEY_CURRENT_USER\Software\Classes\halo`;
  on Linux and FreeBSD, `chupathingy-links.desktop` in the user's
  applications folder, made the default with `xdg-mime`; on macOS, the
  bundle's `Info.plist`). It never replaces another program's handler; the
  log says when it leaves one (`src/link_register.h`). If the game already
  operates, the new copy gives the link (an invite, or a party's
  `halo://party/` link) to it and stops. A key in a
  file that only the user can read (`halo-ce-universal.key` in
  `$XDG_RUNTIME_DIR`, else `~/.halo-ce-universal.key`; on Windows in
  `%LOCALAPPDATA%`) encrypts the link, so the programs of other users cannot
  read it.
- Copy the link and select PASTE LINK in Join Game's Direct Link. With
  `network.join_from_clipboard` set to `"ask"` or `"always"`, going to the
  game after copying the link is enough.
- Enter `chupathingy <link>`.
- Accept a Discord invite. Refer to "Discord".

A link that you open goes straight in. This is true of the first step and
of a Discord invite. When the main menu is up, Online Games opens. It
connects to the host and joins its game, as a game picked there does. If
the link started the game, this happens after the start.

A link that you open while you play a game works as before, and so does a
pasted link. When the machines connect, the game of the host shows in
Multiplayer, System Link. Join the game as on a local network. System link
on a local network does not need an invite.

### Server browser

Server Setup in Create Game > Internet has a LISTING row:

- PUBLIC (the default): the game also shows in Join Game > Server Browser
  on every machine. Anyone can see and join the game.
- PRIVATE: only players with the invite link can join.

Each new game starts as PUBLIC (`network.host_public = false` makes new
games start as PRIVATE). An online co-op game starts as PRIVATE, and keeps
the last choice of its LISTING (`network.coop_public`). A LAN game is never listed. `network.public_lobby = false` turns the server browser off.

A PUBLIC game can also have a PASSWORD (a row of Server Setup, below
LISTING). The Server Browser shows a lock at the left of a game with a
password. A player who selects that game must type the password, and JOIN
GAME joins only with the correct password. The invite link of a game with a
password also asks for the password before it joins, wherever the link
comes from (a copied link, a link opened in the browser, Discord). A wrong
password is refused, and the game asks again. The host keeps the password
only while the game runs.

In the Server Browser, select a game to join it. The game joins the invite
of the game, as for a link. When it reaches the host, it opens the lobby.
If it cannot reach the host in 30 seconds, it marks the game FAILED. A game
that is full or starting shows CLOSED. REFRESH asks the hosts for their
listings again.

How it operates (`src/p2p_lobby.c`):

- The host of a public game publishes a listing: the invite, and the name,
  map, gametype and player counts of the game. The listing goes to the
  same MQTT brokers as the invites (`network.brokers_file`), retained,
  to a topic of the host (`hceu/3/lobby/s/<hash of its key>`).
- The key of the host signs the listing (Ed25519). The key is the key of the
  invite, so no other machine can list the invite of the host, change its
  listing, or list a game with false details.
- The host publishes the listing again every 30 seconds, when the game
  changes, and when a browser asks. If the topic of the host is empty or
  holds another listing, the host publishes again in 5 seconds or less. Thus
  a broker that deletes the listing does not remove the game.
- When the host stops (it stops hosting, the game becomes private, or the
  game quits), it publishes a closed listing, and then empties its topic.
  If the host loses its connection, the broker empties its topic (the will
  of the connection). A browser removes a game that it does not hear for 90
  seconds.
- When a public game becomes private, the host makes a new invite. Thus a
  player who saw the listing cannot join with the old invite.
- The listing of a game with a password does not hold the invite in clear
  text. The secret part of the invite (its token) is encrypted with a key
  from the password (Argon2id, salted with the key of the host, then
  XChaCha20-Poly1305). The browser makes the key from the password that the
  player types, and opens the invite only if the password is correct. When
  the host sets or changes the password, it makes a new invite. A player who
  has the listing can try passwords on their own machine without the host,
  so use a long password.
- The invite link of a game with a password (`halo://join/p...`) holds a
  random door, not the token. The token is a key from the password and the
  door (Argon2id, salted with the key of the host, then HMAC-SHA256), and
  the host listens only with the token. The link also holds a short check
  of the password, so a wrong password is refused at once. Older versions
  read the link as no invite. As with the listing, a player who has the
  link can try passwords on their own machine, so use a long password.

A public game does not publish the address of the host. But any machine
with the invite can ask the host to connect, and the host then sends its
addresses. Thus anyone can learn the address of the host of a public game,
as for any public server.

The brokers are in `brokers.txt` next to the executable (from
`port/assets/network/brokers.txt`; on Android, the app writes it next to
`config.toml` at each start), one `host:port` on each line. The game uses
all of them at once (up to 5), so one that works is enough. Without the
file (the dedicated server's container, the macOS application, whose
`config.toml` is in Application Support), the game uses its own copy of the
list. An update replaces `brokers.txt`: to use brokers of your own, put them in another
file and name it in `network.brokers_file`. All the players must use the
same broker to see each other's games. The game uses
MQTT 5 if the broker has it, else MQTT 3.1.1. A broker that does not keep
retained messages, or does not let clients subscribe with wildcards, carries
only invites, not listings.

Chupathingy's own parts of the server browser:

- A game hosted from the Xbox menus (System Link, or Online Games) is an
  internet game too, and public as `network.host_public` says, so it shows
  in the Server Browser of OpenCE and Chupathingy. The dedicated server
  (`server/`) is public unless `HALO_DEDICATED_PUBLIC=false`.
- Builds with the game list (`configure.py --game-browser`) also show the
  games of `network.browser_url` (stats.chupathingy.org). While the Server
  Browser is open, the game reads the list with an HTTPS GET of
  `/v1/games.txt` (at most every 5 seconds), and shows the games of its
  network version, not its own. A game that is also listed on the brokers
  shows once, with its listing (the same invite token). Joining a game of
  the list joins its invite, as for a link.
- A game on a Halo PC map, listed as `<map>@ce` (`@md`, `@pc`), shows PC
  (MD) after the map's name. It can be joined only with the map in its
  folder (`maps_ce/`, `maps_md/`, `maps_pc/`),
  on a build that plays Halo PC maps (`HALO_CUSTOM_EDITION`); otherwise
  the Server Browser says what is missing (`game/server_browser.c`).
- Column titles sort the games (players, name, map, gametype, ping). Select
  a title again to sort the other way. The chosen game stays chosen while
  the list changes. The lines below the rows show the players (by name,
  when the host sends a roster) and the rules of the chosen game.

### Security

Only machines with the invite can find the game:

- Each copy of the game makes an Ed25519 key pair when it starts, and from
  it an X25519 key pair (Monocypher, `port/third_party/monocypher`). Its
  identifier is from the hash of its X25519 public key. The Ed25519 key
  signs the listing of a public game.
- The link contains a 16-byte hash of the public key of the host and a
  random 16-byte token. The identifier of the host is from the first 6
  bytes of the hash.
- The machines exchange their public keys and addresses through public MQTT
  brokers (`network.brokers_file`). The topics are HMACs of the token.
  A key from the token encrypts and authenticates the messages
  (`src/p2p_signal.c`, `src/p2p_crypto.c`). The host authenticates its answer
  with a key that only it and the player can calculate. Its public key must
  agree with the hash in the link. The hash is long, so no other machine can
  find a key with the same hash.
- Then the player shows in the same way that it has the private key of its
  public key. Only then does the host make a session for the player. Thus
  other machines with the invite cannot make sessions in the name of a
  player (such a session would keep the player out).
- Each two machines get the keys of their packets from their key pairs and
  a random number from each. The keys do not go through the brokers. Thus
  other machines with the invite cannot read or change the packets.
- Each packet is encrypted and authenticated, with a different key in each
  direction. A machine ignores a packet that it already received.
- A machine can send only to the ports of the game on the other machine.
- The host makes one session from each request of a player. If a person
  sends a copy of an old request again, the host ignores it. A player that
  must ask again sends a new request.
- The host tries to reach at most 8 new players at the same time. The
  other players ask again.
- The host answers a request that is not proven at most one time each
  second through each broker. It answers at most 20 of these requests each
  second, after a first 32. Each answer goes only through the broker that
  brought the request. Thus a flood of requests does not use much of the
  bandwidth of the host.
- The host does the key work of at most 20 requests each second from keys
  that it does not know, after a first 32. It keeps the key work of the
  last 256 keys. Thus the proof of a player does not need more key work. A
  flood of requests can make players join more slowly. A player asks again
  for 90 seconds.
- The host refuses the predicted movement of a player whose game runs
  faster than time (a speed hack). If the messages on the player's
  connection were also ahead for ten seconds, the host drops and bans the
  player: each player sees who in red on the console, and the host adds a
  line to `cheaters.txt` and `bans.txt` (beside `debug.txt`) with the
  address (as a keyed hash, its key in `ban_addresses.key` beside them) and
  hardware id of the player, and the Discord name and id that
  the game of the player told it, marked `(self-reported)` (a player can
  change these). The host refuses a machine whose address or hardware id is
  in `bans.txt`. If only the player's datagrams were ahead, the host does
  not drop the player, because another machine can send datagrams with the
  player's address: it adds an `unverified` line to `cheaters.txt`.
- The host can ban a player with `ban <player name>` in the developer
  console (Tab completes the name). Remove a line from `bans.txt` to unban.
  Refer to `NETCODE.md`. `kick <player name>` drops the player the same
  way, but keeps nothing: no line in `bans.txt`, and the player can join
  again at once. The host can also do both from the pause menu: MODERATION
  (or Y, or M) lists the other players. Pick a player and Kick or a Ban
  (1 hour to forever), then confirm with A. Left and right pick a reason,
  which is optional. A timed ban ends by itself. Only the host has this,
  and the host's own machine is never on the list. In co-op, `bringto`
  brings every player to the host.
  So that every player can be named, the host trims the spaces around a
  name and removes characters that draw as nothing. A
  letter with a mark is typed as the plain letter (`ban jose` for "José").
  A name with nothing left to type becomes "Player", and a name that another
  player already has gets a number ("Player 2"). The game refuses a profile
  name that is blank, and a multiplayer game refuses a profile whose name was
  made blank before this check.
- The host keeps each machine's lobby requests (its settings, its players,
  joining and leaving) to a burst of 32, then 16 a second. Requests past
  that are dropped. The host's own machine has no limit.
- The host logs a client's hit on a target behind a wall, and refuses it
  with `network.hit_line_of_sight` on (off by default for now); it refuses
  a hit report stamped before the game began. On a Custom Edition map, it refuses a client's update with a
  facing that is not a number or is far too large.
- In a public internet game, the host's own console and cheats cannot
  change the game once another machine is in it, unless
  `network.host_cheats` is on. In every network game, they may make only
  `network.host_console_objects` objects.
- An invite operates while the copy of the game that made it operates.

### Connection

Each machine gets its public address from public STUN servers. Then the two
machines send packets to each other until the packets get through (UDP hole
punching). There is no relay.

Some networks give a different port for each destination (for example some
mobile and company networks). Two machines behind such networks cannot
connect. To connect, forward the host's port (UDP 2302 by default,
`network.tunnel_port`) on its router to the host. Server Setup's status line
names the port, and says "Forward UDP <port> on your router to this
computer" when UPnP did not forward it.

The game can ask the router to forward the port (UPnP,
`src/posix_upnp.c`, with `port/third_party/miniupnpc`):

- The host asks its router when it hosts an internet game, for the port
  it hosts on. Another copy of the game asks when a player uses its invite.
- A player that joins asks its router when it does not reach the host in
  5 seconds.
- The forwarded port is one more address that the machine gives to the
  other machine.
- The forward has a duration of one hour. The game makes it longer while
  it operates. When the game stops normally, it removes the forward. It
  does not remove the forward after a crash, or if a request to the router
  is still under way 3 seconds after the game starts to stop. Some routers only make forwards without a duration.
- When the game finds the router, it removes the forwards to this machine
  that have the description "Halo internet play" and that no copy of the
  game uses now (forwards that a copy of the game did not remove).
- UPnP does not help behind a second NAT, for example the NAT of a mobile
  network provider. Then the router has a private address, and the game
  does not ask.

To stop all UPnP requests, set `network.allow_upnp` to `false`.

In the game, each machine has an address in 100.64.0.0/10:

- `src/xnet.c` gives the datagrams that the bound UDP sockets of the game
  send to such an address to `src/p2p.c`. Other datagrams (of sockets that
  are not bound yet, or that are connected to the address) and the TCP
  connections of the game go through local sockets on 127.0.0.1 (or
  `network.address`). The traffic from the other machines comes to the
  game from local sockets too.
- `src/p2p.c` sends that traffic through one UDP socket. UDP datagrams go
  as they are. TCP connections go as KCP streams (`port/third_party/kcp`).
- The broadcasts of the game go to all the machines. Thus the game of the
  host shows on the other machines.

### Discord

If the Discord desktop client runs, Discord shows what the player does
(through the application of `discord.application_id`, whose name is what
Discord says is being played): the game type and the map ("Team Slayer on
Blood Gulch"), a team game's score, the network game's name and players,
the time since the game started, or the campaign's level and difficulty, or
the menus. The pictures are the game list site's, by URL.

A host of a public game (in the server browser, with no password) can be
joined from Discord. The activity carries the game's invite (`halo://join/`)
as its join secret, with the party's size ("3 of 16"). Your friends see Join
and Ask to Join on your profile, and an invite you send from Discord's chat
shows up as a card with a Join button. When someone picks Join, their game
joins yours as if they had opened the invite link. This works between
Chupathingy players only: Discord hands the secret only to players of the
same Discord application, so OpenCE players still use the invite link or
the server browser. If a friend's game is closed, Discord starts it
(`discord.register_launch`), and the join waits until the game is up.
Players in a public game they joined from the server browser, Online Games
or a Join share its invite too, while they play in it. A password game
never sends its invite, and the
invite is a code, never an address. Discord allows no buttons with an
invite, so the big picture's hover text says "Free at chupathingy.org"
instead. Otherwise the activity has buttons to the project's site and
Discord server. `discord.presence`,
`discord.show_server_name`, `discord.show_join` and
`discord.accept_join_requests` choose what shows and who gets in (only
`"full"` presence shares the invite); `debug.discord_log` logs each
activity sent (without the invite).

### Online Games and the profile

Builds with the game list (`configure.py --game-browser`) have Online Games
in the Multiplayer menu: the games on `network.browser_url`
(stats.chupathingy.org). The screen looks like the Xbox's menus, drawn by the
game itself in the menus' fonts (`port/assets/fonts`). Each game's map has a
tag for its family: XBX (the Xbox's maps), HCE (Custom Edition), HMD
(HaloMD) and GBX (Halo PC retail). It lists every game the Server Browser
lists, co-op games too. A lock marks a game with a password, and A asks for
the password before it joins. The ping column shows the round trip to a host
that this machine is connected to (a game that you join), else nothing:
nothing measures a host before you join it. Sorted by ping, such games come
last. The details show the map's picture from the menus, or from Halo PC's
`ui.map`. Without either, a stock map's picture comes from the site
(stats.chupathingy.org/art/maps), downloaded in the background only while
`network.online` is on and kept in the save root's `map_art` folder. So
does a HaloMD or Custom Edition map's picture, when the site has one
(art/maps/md, art/maps/ce). Any other map gets a card with its name in its
family's color. LB and RB (Q and C on the keyboard) switch between four
views of the list, each sorted with the most players first (the chosen
order breaks ties): ALL; CHUPATHINGY + PUBLIC, the default, which leaves
out OpenCE's dedicated servers; CHUPATHINGY (our servers and Delta hosts);
and OPENCE (OpenCE's dedicated servers). The view shown stays for the
session, and `display.online_games_view` picks the first. In ALL and
OPENCE, the empty OpenCE dedicated servers fold into one EMPTY SERVERS row
at the end, which A opens and closes (`display.opence_empty_servers`). The
filter (Back) works in every view. Once this copy is linked to a profile
(on this copy, kept in the save root's `game_list_profile.txt`, or a
profile the site has for this copy's player ID), Start's prompt names the
profile. Each copy of the game has a player key in the save root
(`game_list_player.key`). The key confirms the player's lines in finished
games. The game sends the key only to an HTTPS server, or to a server on
this computer (`http://127.0.0.1`, `http://localhost`) for tests.

Builds from 0.9.1 on also make a device key (`delta_device.key`, beside the
player key, made the same way and readable by you alone). Its private half
never leaves the computer. The first time the game reaches the site with a
player key, it sends the player key once more to enroll the device, and the
site answers a device certificate (`delta_device.cert`, public), which the
game refreshes every few days with the device key alone. From then on the
game sends the site an hour's token instead of the player key, and sends
the key only to a site that doesn't know device identity. Restoring another
player key makes a new device key, which enrolls with it. The device key can
always be made again; the player key file stays: older sites and servers
know only it. Neither file nor any token is ever written to
`debug.txt` (docs/delta/link.md, "Device identity").

To link the game to a profile on the site, do one of these steps in Online
Games:

- Press Start. The game opens the profile page in the web browser, signed
  in as this player.
- Press Start, or F2 on the keyboard, and pick LINK PROFILE (with
  `display.delta_profile` off, Start opens it directly). Use this step where no web
  browser opens: Steam's Game Mode, a Steam Deck, a console. The game shows
  a short code and a QR code. On a phone or a computer, go to
  `<server>/connect` (the address that the game shows), sign in, and enter
  the code, or scan the QR code. Then the game asks "Connect this game to
  <name>?" (or "Move this game from <old name> to <name>?"). Press A to
  connect, or B to cancel. A code operates for two minutes, and the question
  for two minutes. Press RB (or C) for a new code.

You link once. The link stays until you change the save root or the player
key: the profile keeps the link, and the games the key played before it
count too. Linking by code needs no key import.

To use a key from another computer (or a backup of the profile's key) on
Linux, either copy `game_list_player.key` into the save root, or start the
game with the key's link as its argument: `chupathingy 'halo://key/<64 hexadecimal
digits>'` (the profile page's "Copy key link"). The game asks before it
replaces its key. The file is the 32 bytes of the key. The game ignores a
key file that another user owns or that others can read, and then has no
key at all: `chmod 600 game_list_player.key`. The profile page's Install in
Game button needs a desktop that opens `halo://` links for the game
(it registers itself at start); on a Steam Deck's Game Mode, or in a
sandbox, use the argument.

Link Profile uses these requests to the server (`src/browser.c`, on the
thread of the game list): `POST /v1/connect/start` with the key (and the
name of the profile) gives `ok <code> <seconds> <token>`.
`POST /v1/connect/status` with the token, each 3 seconds, gives `pending`,
`confirm <name> [<old name>]`, `connected <name>`, `declined` or `expired`.
`POST /v1/connect/confirm` with the token and the answer gives
`connected <name>`, `declined` or `expired`. The QR code is from
`port/third_party/qrcodegen`.

## Bots

The host of a multiplayer game can add bots. A bot is a player that the
host moves. The bots play all the game types on all the multiplayer maps:
they get weapons and powerups, drive and ride the vehicles, carry the flag
and the ball, and hold the hill.

### Bots in the menus

With the Chupathingy menus, the host sets the bots with a controller, the
keyboard or the mouse. Up and down choose a row, and left and right change
it:

- **GAME SETUP**, which comes after the game type and before the lobby, for
  split screen and for System Link (and Online Games): **BOTS** and **BOT
  SKILL** are rows of GAME SETUP. **BOT OPTIONS** opens the other rows (FILL
  GAME TO, SKILL SPREAD, KEEP GAMES CLOSE), and B goes back to GAME SETUP.
  START GAME keeps the values in `config.toml` for the next games and opens
  the lobby. Split screen's GAME SETUP has only the game type, MAX
  PLAYERS (room for the bots: more than 15 bots need more than 16
  players), the bots and START GAME: the other rows are for games on a
  network.
- **The lobby**: the host presses Y (the hint "Y BOTS" is under the button
  key) to open the bots' rows. The lobby gets the new bots at once.
- **The pause menu** of a game that this machine hosts: **BOTS** opens the
  bots' rows. Bots join or leave the game one each second. A new skill
  applies to all the bots at once. A or B closes the rows and keeps the
  values in `config.toml`.

The rows:

| Row | Values | Setting |
| --- | --- | --- |
| BOTS | `NONE`, `1` to one less than MAX PLAYERS (127 at most, in a game of 128); `AUTO` when FILL GAME TO is on | `bots.count` |
| FILL GAME TO | `OFF`, `2` to MAX PLAYERS: bots fill the places that people do not have | `bots.fill` |
| BOT SKILL | `1 EASY` to `10 NEAR PERFECT` | `bots.skill` |
| SKILL SPREAD | `NONE`, or a range below BOT SKILL | `bots.skill_spread` |
| KEEP GAMES CLOSE | `ON`, `OFF` (only with a skill spread) | `bots.balance` |

With the Xbox's menus (`display.menus = "xbox"`) or Gearbox's, which have no
GAME SETUP, the same rows are on a BOTS screen of their own: the host
presses Y in the lobby (split screen's and System Link's: the hint "Y BOTS"
is under the button key), or chooses BOTS in the pause menu. A or B closes
it and keeps the values in `config.toml`. These menus have no MAX PLAYERS: the
game has room for 128 players, and BOTS goes up to 127.

X sets all the rows to the default values. A game ends when only one team
is left, as when players quit: if you remove the last bot from a game that
only you play, the game ends.

### Bot settings

- `bots.count` in `config.toml` gives the number of bots (`0` by default:
  no bots). `bots.skill` gives how good they are, from `1` to `10`
  (`5` by default). The ten levels are even steps from the easiest bot to
  the best one. The levels went from `1` to `5` before, with the same
  easiest and best bots: the old `5` is `10`, the old `4` is near `8`, the
  old `3` is between `5` and `6`, and the old `2` is near `3`. Change a
  value that you set for the old levels.
- In the console, `bots <number>` and `bot_skill <1-10>` change these values
  until the game stops. A new number of bots applies in the lobby at once,
  and in a game in progress one bot each second.
- `bots.skill_spread` gives the bots different skills. With a spread of
  `4` and a skill of `10`, each bot has a skill between 6 and 10 (not only
  whole levels: 7.3 is possible). A bot keeps its skill for the game and
  gets a different one in the next game. In the console, `bot_skill_spread
  <0-9>` changes the value.
- `bots.balance = true` keeps the games close. The skill of each bot then
  moves in the range of `bots.skill_spread` as the score changes: the bots
  of a team that is ahead play near the bottom of the range, and the bots
  of a team that is behind play near the top. The move is full when a team
  is ahead by a third of the score to win (2 at least). In a game with no
  teams, each bot compares its score with the best score of the other
  players. With a spread of `0`, nothing changes. In the console,
  `bots_balance <0|1>` changes the value.
- The name of a bot ends with `[Bot]`: `Anvil [Bot]`. The lobby, the
  scores, the kill messages and the names above the players show this
  name. A name has 11 letters at most, thus the names of the bots have 5
  letters or fewer.
- `bots.fill` gives a number of players, not a number of bots: the bots
  fill the places that people do not have. A bot goes when a person joins,
  and a bot comes back when a person goes, in the lobby and during the
  game. In the console, `bots_fill <number>` changes the value. `0` stops
  this, and the game has `bots.count` bots.
- The bots are in split screen games, system link games, internet games
  and the games of a dedicated server. Only the settings of the host apply.

The bots are players of the lobby. They are on machines with the name
"Bots", four bots to a machine, and the lobby and the scores show them as
other players. They come when the first person is in the lobby. When the
lobby is full, a bot goes for each person who joins. In team games, each
bot goes to the smaller team, and a bot changes teams when a team is larger
by two players or more.

To the netcode, a bot is one of the host's own players: the host calculates
the input of each bot in each tick and sends the other machines the bots as
it sends its own player. The other machines need no settings, and no build
with bots: a machine with OpenCE, or with a ChupathingyCE without bots,
plays with the bots of a host. Refer to [NETCODE.md](NETCODE.md#bots).

A game that had bots in it sends no carnage report to the game list
(halo.milenko.org): the scores there are the scores of people. This applies
to the report of the host and to the report of a player who joined the
game. A player with a build that has no bots (OpenCE, or a ChupathingyCE
without them) does not know which players are bots, and that build sends
its report.

The first time that a map has bots, the host makes the navigation data of
the map (the places where a player can walk, jump, drop and climb). This
takes 1 to 10 seconds. The host keeps the data in `navcache` in the save
root, and reads it from there in about a second or less. The host does this
while the machines load the map. Thus the game does not stop at its start.

### Baked navigation

The navigation data of all the maps can be made before a game (baked). The
game then reads it from a `navcache` folder next to `maps`, on each machine
that has a copy of that folder, and the first game with bots on a map does
not wait.

- **Windows:** start `bake-navigation.cmd`, which is next to `halo.exe`.
  `bake-navigation.cmd new` bakes only the maps that have no baked data.
- **Linux and macOS:** start the game with `HALO_BAKE_NAVIGATION=all` (or
  `new`) in the environment.

The game then has no window and no sound, and it is not on the network. It
loads each multiplayer map that it finds in the `maps` folder (a campaign
map has none of this data) and, on the builds that play them, each Custom
Edition map (`<name>@ce`) and each HaloMD map (`<name>@md`). For each map it writes two files,
`navcache/<map>_0.height` and `navcache/<map>_0.aas`, and a line that starts
with `bake:`. The 13 maps of the game take 1 to 2 minutes and 200 MB. The
exit code is `0` when each map has its data.

The files of a Custom Edition map or a HaloMD map have the name that the
map is played under: `navcache/timberland_ce_0.aas` for `timberland@ce`.

A map with more than one structure BSP (Hugeass and Coldsnap each have two)
has two files for each: `<map>_1.height` and `<map>_1.aas` for the second.
Without baked files the game makes the data for a structure BSP when the
map's script changes to it, and the game stops for that time (10 to 30
seconds) a moment after it starts. Bake such a map.

The bake makes the data for each structure BSP of a map, and a map is baked
only when all of them are. A structure BSP that the game cannot change to is
a failure for that map. When the last one is done, the bake writes
`navcache/<map>.bsps`, which has the number of structure BSPs of the map.
`new` uses this number: a map is baked when the files of each of its
structure BSPs are complete and of this build. A `navcache` folder from an
earlier build has no `.bsps` files. For such a map, `new` examines the files
of the first structure BSP and of each subsequent one that has files, so it
cannot find a second structure BSP whose files were not written at all. Bake
with `all` one time to write the `.bsps` files.

A very large map (more than about 1,300 world units across: Coldsnap is
1,800, Hugeass is 2,200) has navigation data only for the parts where the
game is played. These parts are the ground near the player starting points,
the weapons and equipment, the flags and the vehicles. The game finds how
far from these points it can make the data within a limit on the size
(21 world units on Coldsnap, 34 on Hugeass) and writes one line that starts
with `navm: a very large map`. A bot moves with full navigation in the part
that it is in. It does not choose a place in a different part as a place to
walk to, because there is no route on foot between the parts. The files of
such a map are 100 to 150 MB for each structure BSP.

The game reads a file only when the file is complete and correct. It makes
the data again when a file is damaged. When the game does not have
sufficient memory to make the data for a map, it gives a line that says so,
and the bots play that map without navigation. It does not use or keep data
that is not complete.

A baked file is for the map that it was made from, and for the build that
made it: the game makes the data again, into the save root, when the map
file is a different one or when a later build has another format. Bake the
maps again after such a change. The code is in `game/bot_bake.c`.

### How the bots move and fight

The bots move and look as a person with a controller or a mouse does:

- The look starts to turn, gets faster, and slows before it stops. It does
  not go at full speed from one tick to the next and then stop dead.
- The look never turns faster than a person turns: 8 radians (about 460
  degrees) a second at the most, at every skill level. Before, the top
  levels turned up to 22 radians a second, and a bot of skill 6 or more
  turned more than 20 degrees in one tick about once a second in a fight,
  a snap onto its target that no stick or hand makes. Their aim and their
  reactions make the top levels good, not the speed of the turn.
  `HALO_BOT_OFF=neck` turns this limit off.
- From skill 8 up the look eases less, and at 10 not at all: up to its
  speed in a tick or two, and onto where it means to look without slowing
  short of it (still no faster than 8 radians a second).
  In 40 games of team slayer at skill 10 (Hang 'Em High, Battle Creek,
  Damnation, Chill Out, Prisoner), a team whose look eased as before
  scored 9.4 points a game fewer than one whose look did not (the parts of
  the movement that are a person's otherwise cost nothing: the thumb, the
  strafe's timing, the stick flat out); with this, 0.6 points (chance).
  `HALO_BOT_HUMANOFF_T0` and `_T1` (a mask: 1 the look's easing, 2 the
  thumb, 4 the strafe's timing, 8 the stick flat out) take a part away
  from one team, for tests.
  `HALO_BOT_OFF=master` gives the top levels the easing of the rest.
  In 40 games of team slayer at skill 10 (Hang 'Em High, Battle Creek,
  Damnation, Chill Out, Prisoner) with the limit on for one team, the
  score of that team did not change by more than chance.
- The movement changes direction in 2 to 4 ticks, as a thumb moves a
  stick. Where the route has a jump, a gap, a ladder or a ledge, the feet
  go exactly where the route says.
- In a fight a bot strafes at full speed. It keeps one direction for about
  half a second, sometimes for more than a second, and sometimes it makes a
  quick step to one side and back.
- A bot goes around a corner of its route in a curve, and it looks around
  the corner before it gets there. It keeps a little distance from the
  corners of walls, so that it does not catch on their edges.
- When a bot walks and hardly moves for 0.2 seconds (a lip, a seam between
  two surfaces), it jumps at once and steps to the side with more room.
- When a bot starts a jump, a drop or a ladder and does not move for 0.5
  seconds, it takes a different route at once.
- A bot goes to the place where an item is now, also when the item moved.
  If the game does not give it the item there, the bot steps onto the item,
  jumps for it, and goes on to a different goal after 1.2 seconds. Before a
  bot gets to a weapon that it will swap for, it takes the weapon that it
  will drop in its hands, and it makes the swap when it gets there.
- A bot that taunts goes to a body that is less than 6 world units away
  and crouches down and up 2 or 3 times, for about 1 second.
- A bot that walks with no enemy in view looks along its route. From time
  to time it looks to one side, and less frequently behind it, for about
  half a second.
- A bot goes only to a weapon that lies in the world. A weapon that a
  player has put away has no place in the world, and no bot goes to it.
- A bot is at an item only when it is on the same floor as the item. A bot
  that is on the roof over an item, or under it, goes on along its route to
  the item.
- While the route to an item continues (for example, a jump up to the
  platform that the item is on), the bot follows the route. The 1.2 seconds
  start when the route ends. Where the route ends before the item, the bot
  goes straight to the item when nothing is between them.

For the route, a jump up costs only the time of the jump, and a jump across
a gap costs the same as the floor next to it. Thus the bots jump when that
is the quickest way, also up to a place and then across from it. A jump
that fails costs more each time it fails, and the bots keep what they
learned in the save root.

**Jumps across gaps.** The navigation calls each place a gap where a jump
at a full run gets to the other side or farther: a break in a walkway, and
also a ledge that is 3 world units away and 2 below. The bots took all of
them at a full run with a jump. These are the changes:

- A bot keeps its full speed where the jump comes down on floor at the
  height of the other side. Where it does not (a ledge with nothing behind
  it), the bot runs at the speed that puts it 0.05 to 0.5 world units onto
  the ledge. When the ledge is more than 0.5 world units below and near,
  the bot runs off the edge and does not jump.
- In the air, a bot steers to the place where it must come down. The game
  lets a body in the air change its speed by about 1 world unit a second
  each second. The bot computes where it comes down with the speed that it
  has, and pushes against the difference.
- A bot jumps only when it moves toward the other side (the speed along
  the line of the jump, not the speed in a different direction). Without
  that speed at the edge, it goes back for its run. Before, a bot that
  came to the edge sideways or backward jumped and fell into the gap.
- Some gaps that the navigation says a bot walks across (a slot less than
  0.2 world units wide) are as wide as a body where a bot crosses them
  (between two decks of Boarding Action, across a corner). A bot looks at
  three points of the gap. If one has no floor 0.6 world units below, the
  bot jumps the gap.
- A bot that pushes at something on its way to a jump or a gap, with the
  next point of the way more than 0.12 world units above its feet (the
  bank of the stream of Beaver Creek), hops after 0.17 seconds.
- A bot that stands 0.6 world units or more below the two ends of a jump
  or a gap stops that jump at once and plans its route again. Before, it
  made the run and the jump on the floor below, against the wall, for 3
  seconds. The time for a way that goes down includes the time of the
  fall.

These are games of 5 minutes of slayer on eight maps (Beaver Creek,
Boarding Action, Chill Out, Damnation, Longest, Prisoner, Chiron TL-34,
Hang 'Em High), 6 to 10 bots:

| | Before | After |
| --- | --- | --- |
| Jumps, gaps, drops and ladders that failed, for each 10 minutes of a bot (seed 5) | 5.0 | 3.0 |
| The same (seed 7) | 5.9 | 3.2 |
| Gaps that failed (seed 5) | 72 of 592 | 38 of 522 |
| Gaps that failed (seed 7) | 84 | 35 of 542 |
| Kills in the eight games (seed 7) | 602 | 588 |

With `HALO_BOT_LOG` set, the log has a line for each jump, gap, drop and
ladder that a bot makes or does not make. `HALO_BOT_REACHTRACE=1` adds a
line for each second tick of one, and `HALO_BOT_WALKTRACE=1` a line for
each third tick of a walk that does not get on.

**Jumps up onto ledges and rocks.** These are the changes:

- A bot jumps onto a ledge that is 0.76 world units above it or less. The
  limit was 0.6, and then 0.72 (see "Jumps at a run" below for the test
  of 0.76). The jump of a player gets 0.69 world units high. When a
  body folds its legs in the air, the game lifts it 0.16 world units more,
  and the bots fold their legs. In a test, a bot got onto a ledge 0.69
  world units above it each time that it left the ground in front of the
  ledge. The navigation data has the new jumps (the host makes the data of
  each map again one time, in 1 to 10 seconds).
- The navigation also finds a ledge that is to one side of the place where
  a bot stands (a diagonal jump), not only one that is straight in front.
- A bot starts the jump only when the game will make it: the body is on
  the ground, it stands on a surface that it can stand on, and its legs
  are straight. The legs lift a body only when they fold in the air. A
  bot that jumped again one tick after it came down, with its legs folded,
  made a low jump or no jump.
- A bot holds the jump button for up to 8 ticks, until its body goes up.
  Before, the button was down for one tick. The game does not jump in a
  tick in which the body is in the air, and a body that runs across a
  rough rock is in the air on each second step.
- A bot goes to the front of a ledge before it jumps. A bot that came
  along the side of a ledge jumped from there, went up along the side and
  came down past the end of the ledge.
- A bot does not jump while it moves across the line of the jump at more
  than 0.6 world units a second (0.3 for a ledge 0.55 or more above it).
  It slows down for up to 0.8 seconds first.
- When the ledge is small (no floor 0.7 world units behind its edge, as on
  the top of a rock), the bot comes to it at half speed and steers in the
  air to come down 0.15 world units behind the edge.
- A bot that comes to the start of a jump or a gap with no floor behind
  the start goes the last 0.8 world units at 65 % and then 45 % of its
  speed.

**The cost of a gap.** The navigation gave a gap the time of the run
across it and no more. In games on eight maps, a gap took 1.5 seconds
more than that (the middle value): the bot comes to the edge, goes back
for its run, and jumps. Thus the bots made a jump of 3 seconds to walk
1 world unit less. These are the changes:

- A gap costs 1 second more than its run. After each gap that a bot makes,
  the route planner corrects the cost of that gap by half of the
  difference from the time that it took, in steps of 0.5 seconds, up to 6
  seconds. The host keeps these costs with the data of the map, as it
  keeps the jumps that fail.
- The run before a gap starts 1 world unit behind the edge. It was 1.6. A
  body gets its full speed in 0.65 world units. For a gap that the bot
  takes at less than its full speed, the run is shorter (0.5 world units
  or more).
- The run does not go up across a bump of 0.2 world units or more. A body
  that runs across the top of a rock is in the air there, and the game
  does not jump.
- A bot jumps up to 0.8 world units before the edge when the jump from
  there gets to the other side. The last part of a rock is round, and the
  game does not jump from a slope.
- A jump or a gap that comes down on a slope of more than 47 degrees, with
  no flat ground 0.15 world units to each side, is not a way. A body
  slides off such a slope.
- When a bot is 1.2 world units or more below the end of a jump or a gap
  less than 1.5 seconds after it made it, the jump counts as failed.

**Hops.** A bot hops when a step 0.2 to 0.75 world units high is in front
of it. It now computes where the hop comes down, with the speed that it
has and the speed that it gets in the air. It does not hop when the hop
comes down more than 0.9 world units below the place where it started, or
when no floor is there to stop on. Before, a bot on a narrow rock hopped
across the rock and came down on its other side.

**Sharp turns.** A bot slows down for a turn of more than 50 degrees when
no floor is 0.5 world units behind the corner in the direction that it
moves (the end of a ledge, the shoulder of a rock). It goes at 65 % of
its speed from 0.8 world units and at 45 % from 0.4. On other floors a
bot takes its corners at full speed.

**The big items.** A rocket launcher, a sniper rifle, an overshield and an
active camouflage are worth half of their value at 30 world units of
walking (20 for the other weapons that the bots value). These are the
changes:

- A bot stops for 45 seconds from an item that it does not get nearer to.
  It measured this in a straight line. A way to an item can go away from
  the item first, thus the bot now measures the walking distance.
- A bot keeps an item as its goal for the time of the walk to it and half
  as long again (20 seconds or more). It was 20 seconds.
- An item that the bot already goes to is worth 1.5 times its value.
  Before, a bot on its way to a rocket launcher changed its goal when a
  different goal was worth a little more for one second.
- A bot that goes to an item does not turn to a weapon that is worth less
  on its way.

These are tests on Battle Creek with bots of skill 10. In the first test
one bot goes to the rocket launcher on the arch (the way goes up a rock, a
ledge and a ridge). In the next tests one bot goes to the roofs of the
bases. The way to the east roof is a rock, a strip 0.7 world units above
the rock, the roof of the porch 0.66 above the strip, and a gap to the
main roof. The way to the roof of the west porch is a rock, a gap of 2
world units to the top of a wall, and the roof 0.69 above the wall.

| | Before | After |
| --- | --- | --- |
| Bots that got to the rocket launcher in 90 seconds | 10 of 12 | 16 of 16 |
| Time to the rocket launcher (the bots that got there) | 10 to 71 s, mean 39 s | 10 to 28 s, mean 18 s |
| Bots that got to the main roof of the east base | no way | 8 of 8, in 13 to 24 s |
| Bots that got to the roof of the east porch | no way | 8 of 8, in 10 to 17 s |
| Bots that got to the roof of the west porch | no way | 6 of 8, in 12 to 19 s (one in 63 s) |
| Two games of slayer, 7 minutes, 8 bots: samples of a bot with the rocket launcher in its hands | 0 of 456 | 12 of 476 |

In the next test, four bots go around the items of a map, one item after
the other, for 5 minutes (`HALO_BOT_GOTO=tour` with `HALO_BOT_TOUR`). A
bot stops a leg after 60 seconds. The maps are Battle Creek, Chill Out,
Damnation, Hang 'Em High, Prisoner, Longest, Boarding Action, Wizard, Rat
Race and Derelict:

| | Before | After |
| --- | --- | --- |
| Legs that the bots completed | 849 | 929 |
| The mean time of a leg | 12.5 s | 11.9 s |
| Legs that a bot stopped after 60 seconds | 20 | 15 |

In games of 5 minutes of slayer on eight maps (8 bots, skill 10), the
jumps, gaps, drops and ladders that failed went from 2.8 to 2.4 for each
10 minutes of a bot. The bots took 222 gaps (467 before) and 167 jumps up
(99 before).

**The barricades of Longest.** On Longest, a barricade stands 1.3 world
units in front of each flag. Its middle is 0.4 world units high, and the
navigation has a hop across the middle. A bot that went to a flag, or
came home with one, ran straight at the barricade. The hop took 2.2
seconds, and the walk around the barricade takes 1.2 seconds. With the
cost of a gap (see above), the route of a bot goes around the barricade.
In a game of capture the flag of 7 minutes with 8 bots, no bot hopped
across a barricade.

**Hops at nothing.** In games on six maps, a bot of skill 10 jumped 6 times
a minute with no enemy in view. Most of these jumps had no cause that a
person can see. These are the changes:

- A bot that walks and hardly moves is "held up": it hops and steps to one
  side. A body in the air moves slowly (more so with its legs folded), and
  the bot counted that as held up. It hopped again in the tick in which it
  came down, and went along a ledge in hops. A bot in the air is now not
  held up. A bot that slips on a slope is.
- A bot hops at a step in front of it only when it is on the ground.
- A bot that moved less than 0.35 world units in a second is stuck: it
  jumps, and steps to one side the second time. A bot that turned around
  and came back to the same place was stuck by this rule. It is now not
  stuck when it was 0.9 world units or more away in that second.
- Near a corner of its route, a bot steers to a point on the next part of
  the route when the floor to that point is clear. When it was not clear,
  the bot steered at the corner, and it changed between the two from one
  tick to the next. It now tries a point half as far along, and then a
  quarter.
- Across a step that the navigation calls a walk (floor on both sides, 0.12
  world units or more up), a bot hops when it is at the step and on the
  ground. Before, it hopped each 20 ticks.

These are six games of 5 minutes with 8 bots of skill 10 (Battle Creek,
Chill Out, Damnation, Prisoner, Hang 'Em High: slayer; Longest: capture the
flag), with `HALO_BOT_REFINE=0` (before) and without it. The numbers are
for each 10 minutes of a bot on foot:

| | Before | After |
| --- | --- | --- |
| Jumps with no enemy in view | 61 | 27 |
| Jumps with an enemy in view | 66 | 39 |
| Hops because the bot was "held up" (all six games) | 691 | 132 |
| Hops at a step (all six games) | 240 | 58 |
| Times that a bot was "stuck" (all six games) | 104 | 76 |
| Times that a bot came back to a place 3 to 8 seconds later, no enemy in view | 21 | 14 |
| Seconds without movement, with an enemy in view | 19 | 15 |
| Kills in the six games | 512 | 502 |

In the test with four bots that go around the items of a map (nine maps:
the ten maps above without Derelict), the bots completed 877 legs in a
mean time of 11.9 seconds. With `HALO_BOT_REFINE=0` they completed 844 in
12.3 seconds.

`HALO_BOT_MOTION=<ticks>` writes the position, the speed and the controls
of each bot on foot to the log each so many ticks. `HALO_BOT_REFINE=0`
turns these five changes off (a sum of 1, 2, 4, 8 and 16 turns on the
change for held up, corners, walked steps, stuck and hops at a step).

**Aircraft.** These are the changes:

- On its way to a place, a craft keeps the height that it has. Before, it
  came down to its least height above the ground (10 world units for a
  Pelican) and followed each rise of the ground. It now comes down only
  along a slope of 1 in 4 to the place where it lands or fights. Each
  pilot also likes some more height than the least (4 to 70 world units,
  drawn again each half minute).
- The room that a craft keeps is by its size. The obstacle rays came from
  a wing 2 world units out, and a Pelican is 11 world units across (a
  Longsword is 24). The rays now come from the ends of the craft, and the
  least height above the ground is more for a large craft.
- A run down at someone ends when the ground is nearer than the craft
  sinks in 1.3 seconds.
- A Longsword with a bomb bombs. It was a craft that carries people,
  because it has seats, and thus it did not attack. Its bomb kills 71
  world units away and hurts 80 world units away. The pilot now goes for
  the place where the bomb kills the most enemies, with no player of its
  own team within 95 world units. It does not choose enemies under a roof
  that is more than 35 world units above them. It flies level over the
  place, higher than the blast reaches (125 world units above where the
  bomb lands). It lets the bomb go when the game's own arithmetic for the
  fall puts it within 21 world units of the place. Then it flies on at
  that height for 11 seconds, the way that has no cliff in it. The bots do
  not get into a Longsword that a bot flies.

These are two games of capture the flag on Hugeass with 11 bots, with
`HALO_BOT_CRAFT=pelican` (the bots prefer Pelicans), with
`HALO_BOT_REFINE=31` (before) and without it:

| | Before | After |
| --- | --- | --- |
| Height of a Pelican above the ground on its way (median) | 15 | 70 |
| Part of that time under 6 world units | 16% | 2% |
| Bombs from Longswords, and kills from Longswords | 0 and 10 | 15 and 22 |

The count of bombs before is from two games of the same kind before
this change.

**Drivers.** These are the changes:

- The driving data now has the trees and the rocks of a map. A floor
  with one of them within 1.8 world units costs four times as much, and a
  straight line of the route does not go through it.
- A driver looks down three lines (the middle and the two sides of the
  vehicle) as far as the vehicle goes before it stops, and half as much
  again. Before, it looked down one line in the middle for 0.9 seconds of
  its speed. When there is something on a line (scenery, a vehicle, a wall
  or a steep bank), the driver steers to the nearest side that is clear,
  and uses the brake when the thing is nearer than the vehicle stops in.
- A driver goes around a player of its own team who is on foot in its
  way, or stops.
- A driver did not go back when there was a wall behind it, because it
  found no ground there and thought that it was an edge. With a wall
  before it as well, it stood there for the rest of the game. On Ice
  Fields, the drivers stood like this for 40% of their time. A wall is
  now not an edge.
- A vehicle with an edge before it and an edge behind it is now stuck,
  and its driver gets out.

These are eight games of capture the flag with 12 bots (Blood Gulch,
Sidewinder, Timberland, Danger Canyon, Ice Fields, Death Island, Hugeass,
Coldsnap), with `HALO_BOT_REFINE=31` (before) and without it. A "knock" is
a change of more than 2 world units a second in the speed of a vehicle in
one tick:

| | Before | After |
| --- | --- | --- |
| Knocks with a tree, a rock or a barricade in front | 20 | 9 |
| Knocks with a wall or a bank in front | 85 | 56 |
| All knocks in a minute of driving | 0.97 | 0.72 |
| Time on foot | 77% | 72% |
| Time at a wheel | 16% | 19% |

**The nearest vehicle.** On a large map, a bot with more than 40 world
units to walk takes a vehicle when one is nearer than half of that
distance. It takes the nearest one that it can get into: one with nobody
at the wheel, or one that a player of its team drives and that stands
still within 25 world units (the gun first, then a passenger seat). A bot
on its way to a vehicle changes to a different empty vehicle when that
one is a quarter nearer. The stock capture the flag game of Blood Gulch
has two Warthogs for 12 players, so most bots walk there.

**Grenades.** These are the changes:

- A bot keeps away from a live grenade. It sees one that is in its view
  within 14 world units, and hears one within 6. When the grenade is
  within reach of its blast, the bot moves away from it, and jumps when
  it is very near. When the grenade is ahead on the bot's way, the bot
  does not go nearer until it has gone off. A bot of skill 10 starts 2
  ticks after it sees the grenade, and a bot of skill 1 after 12 ticks. A
  bot of skill 1 notices one grenade in three.
- A bot that sees its target hold a grenade and look at it moves back or
  to the side until the grenade has landed.
- The look of a bot stays on the throw until the grenade leaves the
  hand. Before, the look went back to the target one tick after the
  button, and the grenade went where the look was.
- The pitch of a throw is from the speed of the throw and the fall of
  the grenade. The bot uses the flat way when it is clear, and the high
  way when it is not (through a door to a floor above, over a wall).
- A bot throws into a fight from as far as the hand throws (28 world
  units on level ground). The limit was 17.
- A bot that has an enemy on the motion tracker, 5 to 17 world units
  away, out of sight and coming nearer, can throw a grenade to the place
  where that enemy comes into view. The chance is much higher where that
  place has walls close on the two sides.

In two team games with 8 bots of skill 10, a grenade went off a median of
1.6 world units from the place that it was thrown at (4.6 before), and
57% of them within 2 world units (18% before).

In six team games with 8 bots of skill 10, the bots of one team did not
keep away from grenades (`HALO_BOT_OFF_T0=wary`). Bots of that team were
in a blast 165 times, 120 of them within 2 world units. Bots of the
other team were in a blast 87 times, 57 of them within 2 world units.

**Jumps at a run.** These are the changes:

- A bot of skill 6 or more that runs at a ledge jumps from the distance at
  which its feet are above the top when it gets there. Before, each bot
  went to the foot of the ledge, turned to it and jumped. The bot must
  come within 45 degrees of square to the ledge, and the ledge must be
  0.65 world units high or less. A bot of skill 10 does this most.
- A bot of skill 6 or more also jumps a gap from its run when it is 0.45
  world units or less from the line of the jump (0.25 before).
- A bot folds its legs in a jump only for a ledge higher than 0.55 world
  units. Before, it folded them in each jump up, and in some jumps in a
  fight.
- A bot jumps onto a ledge 0.76 world units high (0.72 before). In
  tests with a higher limit, bots made 72 of 81 jumps onto ledges 0.72
  to 0.76 high, and 19 of 26 onto ledges 0.76 to 0.80 high. Bake the maps
  again after this change.

These are six games with 8 bots of skill 10 (the six maps of the table
above), with `HALO_BOT_REFINE=31` (before) and without it:

| | Before | After |
| --- | --- | --- |
| Jumps up that left the ground at more than 1.9 world units a second | 27% | 38% |
| Time that a jump up took more than its walk (median) | 0.53 s | 0.35 s |
| Jumped gaps that were jumped from the run | 27% | 37% |
| Jumps up that failed | 5.1% | 3.8% |

**Skill 10 sees sooner.** The time before a bot notices an enemy in view
is half as long at skill 10 as it was (0.3 seconds for an enemy at the
edge of the view 40 world units away). The change is from skill 8 to
skill 10.

**How a good player moves in a fight.** These are the changes for bots of
skill 6 or more (all of the change at skill 10, about half of it at
skill 8, a tenth of it at skill 6):

- The bot always moves to a side in a fight. Before, a bot of skill 10
  with little agility did not move to a side for a third of the time.
- Each time the bot changes its side, it most often goes the other way
  (85% at skill 10). It does not choose the side that has a wall or a drop
  one step away when the other side is free.
- The bot holds a side for about 0.4 to 1.4 seconds. A body needs a third of a
  second to stop and a third more to be at speed the other way, so a
  shorter hold moves the bot nowhere.
- When the bot is hit after 0.45 seconds or more on one side, it can turn
  to the other side at once.
- The bot jumps a fifth as often in a fight. A bot in the air cannot turn.
- When the bot goes nearer to the enemy or back from it, it goes more
  across than along.
- The bot goes back from an enemy with a shotgun, a flamethrower or no
  weapon who is less than 8.5 world units away, when its own weapon is
  not one of these.
- The bot goes into cover sooner when its shields are gone and it is
  losing.
- On a walkway or a beam with no room for a full step, the bot takes
  short steps to the sides. Before, it stood still.
- The bot moves out of the way of a rocket or a fuel rod bolt that it
  sees coming, across its path, and jumps when it is close.

One fault is fixed for all bots: a bot that stepped quickly from side to
side was taken for a bot that was stuck, and was turned away and made to
jump.

In eight games without teams on eight maps (8 bots of skill 10, each
second bot without these changes, `HALO_BOT_OFF_EVEN=agile`), a bot with
the changes moved across its enemy for 46% of the time that it fought on
its own feet (29% without), was in the air for 19% of that time (32%
without), and lost 0.116 of its shields and health a second (0.131
without). The kills were the same (1501 and 1469).

**All the enemies in a room.** A bot started to notice an enemy only when
that enemy was the best one to shoot at. The second enemy in a room was
not noticed while the bot fought the first. A bot of skill 6 or more now
notices each enemy in its view within 40 world units. It also notices an
enemy outside its view who is on its motion tracker, 1.5 times slower at
skill 10 and up to 2.4 times slower at skill 6. An enemy who aims at the bot counts for more when the bot chooses
its target. In eight games without teams (each second bot without the
change, `HALO_BOT_OFF_EVEN=aware`), a bot with the change died 65 times of
1318 to an enemy that it had not noticed (5%), and a bot without it 390
times of 1377 (28%).

**Lying in wait.** A bot can wait out of sight for an enemy who comes its
way and has not seen it:

- The enemy is on the motion tracker, 5 to 22 world units away and not
  in sight, or the enemy is in sight 8 to 30 world units away, does not
  look at the bot, and the bot has a shotgun or a flamethrower (in its
  hands or on its back).
- A bot with a shotgun or a flamethrower does this 85% of the times at
  skill 10. Other bots do it by their character (10% to 55%, more for a
  bot that holds a place, less for a bot that rushes), and less at a
  lower skill.
- The bot goes to a place near it that the enemy cannot see, or stays
  where it is when the enemy cannot see it there. It crouches (a player
  who crouches is not on a motion tracker), takes the shotgun from its
  back, looks to where the enemy comes from, and does not shoot or throw
  a grenade.
- The bot comes out when the enemy is in sight and in reach (4.5 world
  units for a shotgun or a flamethrower, in sight at all for another
  weapon), when the enemy is 3 world units away round the corner, or when
  the enemy has seen it. It sees that enemy at once, and shoots at once.
  With a shotgun, it goes in to 1.2 world units.
- The bot gives up when the enemy goes away, when another enemy comes in
  sight, or after 5 to 13 seconds (by its patience).

In 16 games without teams (each second bot without this,
`HALO_BOT_OFF_EVEN=camp`), bots lay in wait 877 times and came out on the
enemy 291 times. Of the fights between the two that ended in the next 8
seconds, the bot that had waited won 99 and lost 56. When the enemy came
into reach before it saw the bot, the bot won 55 and lost 15. With a
shotgun or a flamethrower the bot won 17 and lost 16: it is seen too often
before the enemy is in reach. The bots that lay in wait had as many kills
(2814 and 2841) and died a little less (2792 and 2863 times).

**When things come back.** The game puts a new item at each item place of
the map every so many seconds of the game clock. A bot of skill 6 or more
knows these times for the power weapons and the powerups (a bot of skill 6,
7 or 8 only for the rocket launcher, the sniper rifle, the fuel rod gun,
the overshield and the camouflage). When nothing lies at such a place and the
next item is due in the time of the walk plus 3 seconds (plus 5 at skill
8 and plus 6.5 at skill 6), the bot goes there and waits, up to a walk of 22 seconds. It does not
go for a weapon that it has, for a weapon that is not better than its
worse one, or for a powerup when it has one. In a team game it leaves the
place to a bot of its team that is nearer. On the way it shoots but stops
only for an enemy who is near.

In 16 team games (8 bots of skill 10, one team without the four changes of
this section), the team with them took 26% of its power items in the 3
seconds after they came (15% for the other team), and an item lay 8.9
seconds before that team took it (12.9 seconds, the median).

The four changes together did not change who wins between bots: in 32
team games the teams with them had 5298 kills and the teams without them
5211.

**Jumps across gaps, and the way up to high places.** These rules are for
a bot on foot near a jump:

- A bot does not come to the start of a gap faster than it can stop. It
  slows down when there is no floor behind the start, unless it runs on
  the line of the jump already.
- Where the floor goes down or is steep before the edge (the top of a
  rock, a rounded edge), the bot jumps before it comes to the edge. A body
  that runs across such an edge is in the air, and the game does not let
  it jump from there.
- A gap of 1.9 world units or less, to a floor that is not higher, needs
  0.35 world units of floor for the run (0.7 before). Longest has such
  gaps from each powerup to the shotgun on the other side.
- A bot that falls off the start of the same jump two times in 20 seconds
  uses another way for some time. Before, it fell there again and again.
- A bot that comes down past the place where a jump ends is at the end of
  the jump. Before, it went back to do the jump again.
- Near a jump (3 world units), a bot does not sidestep and does not hop,
  also in a fight.
- A bot that is held up two times in 3 seconds at one place makes a larger
  step to the side with more room.
- A bot does not give up a place because it did not come nearer during a
  fight. A bot waits 7 seconds longer before it gives up a rocket
  launcher, a sniper rifle or a powerup.
- In a race, a bot fights only an enemy that is 2.5 world units away or
  less (4.5 when that enemy shoots at it), does not lie in wait, and does
  not stop at a checkpoint to fight there.

The tests are with bots of skill 10:

| Test | Before | After |
|---|---|---|
| Battle Creek, one bot to the roof of the west base (16 games) | 12 of 16 got there | 16 of 16, 26 seconds |
| Battle Creek, one bot to two places on the roof of the east base | 16 of 16 | 16 of 16, 14 and 16 seconds |
| Battle Creek, one bot to the rocket launcher | | 16 of 16, 18 seconds |
| Battle Creek, 16 games of 4 bots: the rocket launcher was taken | 55 of 68 times, 50 seconds after it came (the median) | 83 of 90 times, 41 seconds |
| The same games: bots gave the rocket launcher up | 121 times | 17 times |
| Longest, two bots go round the overshield, a shotgun, the camouflage and the other shotgun | 167 places in 4 games, 11.6 seconds for each, 12 jumps failed | 556 places in 12 games, 10.5 seconds for each, 17 jumps or ladders failed |
| Longest, from a powerup to the shotgun | a drop and a ladder, 7.2 to 7.6 seconds | a jump, 5.3 to 5.6 seconds |
| Longest, from a shotgun up the ramp and across to the powerup | 14.2 and 18.0 seconds | 15.3 seconds |
| Race on Wizard, score for each bot in a minute | 2.0 (5.0 without the changes of the section before this) | 11.6 |
| Race on Chiron TL-34 | 12 to 13 | 12 to 13 |
| 11 maps, four bots go round the items of each | 831 places, 11.8 seconds for each, 10 given up | 862 places, 11.7 seconds, 10 given up |

In the Battle Creek games with 8 bots, the rocket launcher was taken 42 of
50 times and 46 seconds after it came (27 of 34 times and 41 seconds
before). A bot of skill 10 lives about 20 seconds in such a game, and most bots
that go to the rocket launcher die on the way. In ordinary games the bots
are almost never on the roofs of the bases: nothing lies there. On
Longest, most bots stop for a run before the jump to a powerup, and do not
jump from the run up the ramp.

The navigation data has a new version for the shorter run. Bake the maps
again (`bake-navigation.cmd`), or the game makes the data in the first
game on each map.

**What a reading of the code found.** These faults were in the code before,
and are corrected:

- A bot did not hear shots. It took the time that a player got a weapon in
  the hands for the time of a shot. Thus it "heard" a player who changed
  weapons or got a new body, saw a player with active camouflage who
  changed weapons, and saw such a player sooner. Now it uses the time of
  the last shot of the weapon (or of the weapon of the vehicle, for its
  gunner). In 32 team games, the team with the correction had 3855 kills
  and the team without it 4143: the fault let a bot shoot sooner at an
  enemy with a new body.
- More than one bot went to the same empty vehicle with one seat.
- A bot at the wheel with a person of its team next to the vehicle, who
  did not get in, waited as long as the person stood there. Now it
  drives away after some seconds.
- A bot that drove by the navigation areas took the end of each straight
  part for a corner, and slowed down there unless it drove to the east.
- A bot that could not get out of a vehicle on the one tick that it tried
  stayed in the vehicle.
- A flag carrier or a ball carrier in a vehicle seat was not known as an
  enemy or as a teammate.
- A flag carrier on a very large map went again and again to a vehicle
  that it could not get to.
- A squad on a small map could have the centre of the world as its place
  to go.
- A bot that stood off the navigation areas, and went in circles or was
  held up there, marked a way as bad that it was not on. All bots then
  did not use that way.
- A sidestep that a bot started before a fight or before a jump continued
  after it, in the old direction.
- The time that the bots add to a jump that was slow one time did not go
  back to zero.
- A vehicle that the bots gave up stayed given up in the next game on the
  same map.
- A weapon that a player took and put on the back counted as a weapon
  that lies at its place, thus the bots did not go there for the next
  one.
- A bot that goes makes its place free for a person: the person then
  counted as a bot for the jobs of the team (driver, sniper).
- A pilot that found no route looked for one again on each tick for 4
  seconds, and the other pilots got no route in that time.
- The order of ways with the same cost was the order of the C library,
  which is not the same on Windows and on Linux. Now the order is the
  same on all systems. The data on Linux did not change (all 97 files of
  22 maps are the same, byte for byte).
- A damaged file of navigation data could make the game write outside its
  memory. The game now examines the numbers in the file first.

The code of the bots was also compiled with the undefined behaviour
sanitizer of the compiler. In 22 games on 21 maps (all game types, with
vehicles and aircraft) it found nothing. The address sanitizer cannot run
with the 64-bit build, which needs a fixed address that the sanitizer also
uses.

These faults are known and not corrected: the test for a bot that goes in
circles uses a route without the ways that the bot avoids; a bot that
stands still against an edge for half a second gives the jump up before
its other rules for that jump can act; on a gap with no room for a run,
the bot goes to a point behind the edge that can be in a wall; the search
of a driver across open country stops after a time on the clock, thus two
games with the same seed are not always the same; a floor square next to
the end of a wall counts as next to a drop.

**How quickly a good bot kills.** Measured at skill 10, the time from an
enemy in view to the bot seeing it, the time to the first shot and the kill
rate between bots had not changed since the bots of the section before
this one. Two things made the bots slow with a gun that fires a shot a
click:

- A bot clicked its pistol, sniper rifle or shotgun on a clock of its own,
  and a click while the gun was still working the last shot does nothing.
  One click in three fired: the pistol fired at half its rate and the
  sniper rifle at half its rate. Now a bot of a level over 5 clicks when
  the gun is ready (the top level at once, with the pistol a little later
  at a distance, for its spread).
- A bot aimed for the head only when the shield was gone. A head hit kills
  when the shot also takes the rest of the shield: with the sniper rifle
  always, and with the pistol on the third shot. Now a bot aims for the
  head for that shot as well.

At skill 10, in 8 games without teams: a bot with the sniper rifle killed
someone with full shields in 1.0 seconds (1.5 before, the median), and a
bot with the pistol took 4% more off whoever it shot at in a second. With
half the bots without the change, the bots with it made 53% of the kills
in 8 games without teams, and 57% in 32 team games. A bot of skill 5 or
lower clicks as before. `HALO_BOT_OFF=head` turns both off, and so does
`HALO_BOT_REFINE=65535`. `HALO_BOT_ENGAGELOG=1` writes to the log each
time that a bot went after someone, and how that ended.

A player who stands still and does not shoot is killed less often than
with the bots of two sections before this one (1.3 times a minute in place
of 1.9, with 8 bots of skill 10). The bots kill each other as often as
before. The cause was not found.

**Pressure.** A bot of a level over 5 (all of it at 10) also does this:

- It finishes whoever it has hurt. When the target that it shot in the
  last 1.5 seconds has less than three quarters of its shield and health,
  the bot changes to another enemy only when that enemy is a good deal
  better, or is less than 12 world units away and aims at it. In a game
  without teams, when the hurt target goes behind something, the bot goes
  after it.
- It knows of an enemy who came back to life less than 2 seconds ago and
  less than 30 to 45 world units away (a sporting bot does not), and goes
  after an enemy that it knows of also when it is on its way to an
  ordinary weapon.
- It lies in wait less with a gun that is not for close in.

Not in a race. In 8 games without teams, the bots with this saw the
target dead at the end of 44% of their fights (35% without), and changed
to someone else in 46% (56%). The kills between bots with and without it
were even: 50% without teams, 49% in 32 team games, and 49% in duels of
two bots (47% for two bots that are the same). `HALO_BOT_OFF=press` turns
it off, and so does `HALO_BOT_REFINE=131071`.

**A second reading of the code.** These faults were corrected:

- A bot that lay in wait was taken for a bot that was stuck, and it
  jumped about once a second where it lay (139 jumps in 118 waits in two
  test games, 0 now).
- A bot that came back to life a moment ago was taken for a person in
  the choice of a squad's leader, and so it was made the leader.
- On a new life, some values that mean "nothing" were 0 in place of
  NONE. With some test switches, a good player's dodge of a rocket was off
  until the first grenade.
- A bot's grenade hit rate and its last bad route went on into the next
  game. A bot that had changed its seat in a vehicle twice did not try
  again in the next vehicle.
- A gunner's shots were heard as far as the weapon in the gunner's hands
  carries, not as far as the vehicle's gun carries.
- The places that bots run to at random could include places that were
  removed from the map's list.
- On the tick that a jump or a ladder ended, the fight took the bot to be
  still on it, and the bot did not strafe.
- A Longsword whose bomb went while its gun was not ready again flew on
  over the place that it had bombed.
- A route search that ran out of memory could be taken for a finished
  search. A damaged navigation file could make the game read past the
  name of the map.

Some code that nothing used was taken out, and the test switches of
finished work were set to their values. The kills between bots, the time
to each item on 11 maps, the race on Wizard and the vehicle maps are as
before. The undefined behaviour sanitizer found nothing in 22 games.

`HALO_BOT_REFINE` has more parts: 32 (the height and the size of craft),
64 (the drivers), 128 (the nearest vehicle), 256 (the grenades), 512
(the jumps at a run and the legs), 1024 (how a good player moves in a
fight), 2048 (lying in wait), 4096 (all the enemies in a room), 8192
(when things come back), 16384 (the rules near a jump, above) and 32768
(the corrections from the reading of the code that change what a bot
does), 65536 (the click and the head, above) and 131072 (the pressure,
above). `HALO_BOT_REFINE=131071` turns the last one off,
`HALO_BOT_REFINE=65535` the last two, `HALO_BOT_REFINE=32767` the last
three, `HALO_BOT_REFINE=16383` the last four, `HALO_BOT_REFINE=1023` the
last eight, and `HALO_BOT_REFINE=31` turns these thirteen off. The names
`agile`, `camp`, `aware`, `timing`, `hear` (shots heard by the shot),
`head`, `press`, `drive` and `pickup` (below, "The bots in a Warthog") in
`HALO_BOT_OFF`,
`HALO_BOT_OFF_T0` and `HALO_BOT_OFF_T1` turn these off for all bots or for
one team, and
`HALO_BOT_OFF_EVEN` does this for each second bot (for a game without
teams). `HALO_NETWORK_TEST_SCORE=<n>` sets the score that ends a test
game. `HALO_BOT_TUCKRISE=<world units>` sets the ledge above which a bot
folds its legs, and `HALO_BOT_FLUENT=<1, 2 or 3>` turns on the jumps from
the run for gaps (1) and for ledges (2).

These settings are for tests: `HALO_BOT_GAPCOST=0` (a gap costs its run
only), `HALO_BOT_STEEP=0` (jumps onto steep slopes stay ways),
`HALO_BOT_RUNUP=<world units>` (the run before a gap) and
`HALO_BOT_JUMPRISE=<world units>` (the highest ledge; the host makes the
navigation data again). `HALO_BOT_BOXTRACE=x0,y0,x1,y1` writes each second
tick of the bots in a box to the log. `HALO_BOT_JUMPTEST=x,y,z,yaw,pace,
ticks` puts the first bot at a place, lets it run in a direction and jump.

With a rocket launcher, a bot shoots at the floor at the feet of an enemy
who is on the ground and less than 22 world units away, and it shoots from
2.8 world units or more (the blast is 2 world units). In a game without
teams, a bot prefers an enemy who is busy with another player, goes to a
fight that it hears, and throws a grenade into a fight or into a group of
enemies.

The bots rate the weapons in this order: the power weapons, the pistol, the
assault rifle, the plasma rifle, the needler, the plasma pistol. The needler,
the plasma pistol and a weapon that is almost empty are weak weapons. A bot
with a weak weapon goes to a pistol, an assault rifle or a power weapon that
lies near and takes it in place of the weak weapon:

- When the bot has only weak weapons, it goes up to 12 world units for the
  better weapon, also during a fight, unless the enemy is less than 2.5
  world units away.
- When the bot also has a good weapon, it goes up to 7 world units, and
  only when it has no enemy in view.
- When the bot goes to the hill, a checkpoint or a flag carrier, it goes up
  to 7 world units. When it goes to a flag or a ball, or carries one, it
  does not go.

In a fight, a bot with a weak weapon in its hands and a better weapon on
its back changes to the better weapon. No bot has the needler as its
favourite weapon.

A bot does not walk past a rocket launcher, a sniper rifle or a fuel rod
gun. When one lies less than 8 world units away, the bot takes it if it is
better than the worse of its two weapons. It does not do this when an enemy
is less than 12 world units away, when it was hit a moment ago, or when the
swap takes its favourite weapon. On a far map (the next section), a bot on
its trip goes to a power weapon or a powerup when the way by the item is
not more than 9 to 27 world units longer than the way straight to the
enemies (4 to 12 seconds on foot, by the character of the bot). In four
test games of 5 minutes on Gephyrophobia, no bot had a sniper rifle in its
hands before this, and bots had one 3 to 11 times in each game after it.
`HALO_BOT_OLDITEMS=1` turns these two rules off, for a comparison.

**Weapons that a map adds.** The bots know the weapons, the powerups and
the vehicles of the game by the names of their tags. For a tag with a
different name, and for all the tags of a map whose names are removed (a
protected map: each name is `<protected>`), the bots use what the tag
says, and treat the thing as the thing of the game that it is most like:

| The tag says | The bots use it as |
|---|---|
| a weapon with no trigger | the flag or the ball |
| more than 3 projectiles in each shot | a shotgun |
| a projectile that turns to its target and is slow | a needler |
| a range of 20 world units or less, slow, 6 shots or more a second | a flamethrower |
| a trigger that charges for 1.5 seconds or more, and a fast projectile | a sniper rifle. The bot holds the trigger until the weapon fires. |
| a trigger that charges for 0.25 seconds or more | a plasma pistol |
| 2 zoom levels, or 1 zoom level with 2.5 shots a second or fewer and a fast projectile | a sniper rifle |
| a slow projectile that explodes, 4 shots a second or fewer | a rocket launcher. If the projectile falls: a fuel rod gun. |
| 6 shots or more a second | an assault rifle if it has rounds, a plasma rifle if not |
| all others | a pistol |
| 30 shots or more a second with no damage (a charge that a player puts down) | nothing: the bots do not go to it |

A powerup gets its kind from the type in its tag (overshield, active
camouflage, health, grenades), and a vehicle with no name gets its kind
from its physics and its seats. A tag with a name that the bots know stays
what its name says, thus the maps of the game are not changed. In a test
with the names of Yoyorast Island hidden (`HALO_BOT_NONAMES=1`), each
weapon of the game got its own kind. On Snow Grove, a protected map, all
weapons were unknown before this. In two test games there, the bots had a
sniper rifle or the laser in their hands 69 and 77 times and fired the
laser 53 and 64 times. `HALO_BOT_WEAPONS=1` writes each weapon of a map to
the log, with its kind.

**How quickly a bot sees an enemy.** A bot sees only an enemy in its view,
and not at once: the time is longer for an enemy that is far, at the side
of the view, or not moving, and shorter for one that shoots. An enemy that
got a new body less than 3 seconds ago takes 0.01 to 0.2 seconds more, and
so does each enemy for a bot that got a new body less than 3 seconds ago.
This time is half as long when the enemy moves or shoots. In a test game
on Chill Out (8 bots of the old skill 3, between 5 and 6 now), the middle
time from in view to seen, for
these enemies, went from 0.23 to 0.33 seconds; the shortest stayed at 0.1
seconds. The number of kills did not change (91 and 91).
`HALO_BOT_OFF=fresh` turns the added time off, and `HALO_BOT_NOTICELOG=1`
writes each time to the log.

**How far a bot sees.** A bot on foot sees an enemy that is 90 world units
away or less, and 150 with a weapon that has a scope. On the large maps,
vehicles fight from farther than this:

- A bot in a vehicle (the driver, the gunner, a passenger, a pilot) sees
  1.5 times as far: 135 world units, and 225 with a scoped weapon.
- An enemy in a vehicle is seen from two times as far, up to 300 world
  units. A Warthog on a hill is easier to see than a person.

The view must be clear in all cases: a bot does not see through the
ground or a wall. A bot keeps a target to the same distances.

`HALO_BOT_OFF=human` gives the bots their movement without the first list
above, for a comparison.

### Far maps

The bots measure each map when its navigation is ready. The measure is the
time on foot between the places where players start: 85 of each 100 pairs of
these places are not farther apart than this time. A map with a time of 20
seconds or less is a near map. A map with a time of 40 seconds or more is a
far map, and a map between the two is partly a far map. Blood Gulch has 39
seconds, Sidewinder has 52, Boarding Action has 31, and Hang 'Em High has
18. With `HALO_BOT_LOG` set, the game writes the measure in a line that
starts with `bots: this map's reach`.

A map that has no navigation (not sufficient memory, or a map too large for
it) has a measure also. The game then uses the player starting points of the
map and straight lines, each multiplied by 1.5. This measure is less
accurate (the line that follows `this map's reach` in the log gives it for
each map: 67 seconds for Blood Gulch, 47 for Sidewinder, 20 for Hang 'Em
High), but a far map is not played as a near one.

On a far map, a bot that has no enemy within 30 world units goes to the
place where the enemies are. This is its trip:

- The bot starts the trip with the weapon that it has. It takes a better
  weapon that lies near its way, as the list of weapons above tells.
- The bot does not stop the trip for an ordinary item, for one of its own
  places, or to hold a place. It stops for a power weapon or a powerup that
  is near, for a vehicle, for the objective of the game, and for its squad.
- A vehicle that is less than 30 world units away is worth more to the bot
  when the enemies are more than 60 world units away.
- The trip goes to the place where the enemies are now. It ends when an
  enemy is less than 30 world units away.

On all maps:

- A driver who has no weapon on the vehicle and no gunner gets out and
  fights on foot when the vehicle has been near an enemy for 4 seconds
  without a view of the enemy, or for 8 seconds with one. Only the time in
  which the vehicle does not get nearer to the enemy than it was is in this
  count. The time in which the driver waits for bots of its team to get in
  is not. The count starts again for a different vehicle or a different
  enemy.
- A person who has not gone 6 world units from one place in 6 seconds does
  not lead the squad of the team. The bots of the team then follow one of
  the bots. This is a measure of travel: a person who fights in one place
  does not lead the squad to a different place. The count starts when the
  person gets a new body.

### Very large maps

Some Halo PC maps are about 2000 world units across (Coldsnap, Hugeass).
The navigation of such a map is made only for the parts where the game is
played: the bases, the weapons, the vehicles. It has no way between the
parts. `port/linux/game/bot_country.c` takes the bots between them, in
ground vehicles and on foot. The game makes this map of the ground on each
map, and the drivers of ground vehicles use it on each map (see [Ground
vehicles on all maps](#ground-vehicles-on-all-maps)). On foot, and to go
between the parts, the bots use it only on a map whose navigation is made
in parts.

- **The ground.** The game makes a map of squares of 2 world units. A
  square has the floors that are below its middle: a floor is a surface of
  45 degrees or less that has 1.6 world units of room above it.
- **The steps.** A vehicle can go from a floor to a floor of the next
  square when the step is not steeper than 40 degrees. If the height of
  the step agrees with the slopes of the two floors, the game accepts it.
  If not, or if the floor has a side (a ramp, a bridge, a road along a
  cliff), the game looks at the ground with rays: the ground must not jump
  more than 0.6 world units, and it must be 2 world units wide. Thus a
  Warthog does not go onto the top of a low wall, and not into a rut. (The
  limit was 1 world unit. In 16 tests, a Warthog that went straight at two
  steps of 0.84 and 0.96 world units at 5 to 6 world units a second did
  not get up one time.)
- **Lifts.** A ramp that is 0.5 to 2 world units wide, that goes up 0.9
  world units or more, and whose top the ground at its foot does not join
  in a different way, is a lift. A Warthog is 1.7 world units wide. A bot
  drives to the foot of a lift. When the vehicle is less than 3.5 world
  units from the foot, slower than 5 world units a second, and nothing of
  the map is between, the game moves the vehicle up the ramp at 4.5 world
  units a second and puts it down at the top. The ten Warthogs of the
  south-east base of Coldsnap stand 1.8 world units below the platform
  that their gate is behind, and the two ramps up are 0.8 world units
  wide. In test drives, a Warthog got up such a ramp one time in three
  (the wheels of one side on the ramp). Before, no route went up: the
  Warthogs went off the edge of the base, and the script of the map put
  them back on the platform. The game makes lifts only on a map whose
  navigation is made in parts.
- **Walls.** A ray at 0.75 world units above the ground goes from the
  middle of each square to the middle of the next. If it hits the map, a
  machine or a piece of scenery, there is no step. This finds a wall, a
  railing or a rock that is thinner than a square.
- **Bridges, scenery and gates.** One second into the game, the game adds
  the tops of the machines and of the scenery that join the ground (the
  two bridges that go up from each hangar of Hugeass), and looks again at
  the steps near them. A script of a map that moves a vehicle from a
  trigger volume to a flag (the gates of Coldsnap) is a way for the
  vehicles that the script names. A bot drives to the volume, and the game
  puts its vehicle into the volume when the vehicle is less than 3.5 world
  units from it and nothing of the map is between.
- **Down a cliff.** A vehicle can go off an edge to a lower floor. This is
  a way in one direction. The bases of Hugeass have no other way down.
- **The file.** The first time that a map is played with bots, the game
  looks at all the steps of the map: 3.5 seconds on Coldsnap and 5.9
  seconds on Hugeass, after 2.6 and 2.2 seconds for the squares (measured
  with two games on a computer of 2 processor cores). It writes the result
  to `navcache/<map>_0.country` (36 MB for each of these maps). After
  that, the game reads the file in 0.03 seconds. `HALO_BAKE_NAVIGATION`
  writes this file with the other files of the map.
- **The route.** For each destination, the game searches from the
  destination across all the map and keeps, in each floor, the next step.
  All the bots that go to the same end of the map use the same search. The
  search gets 6 milliseconds of each tick and is complete in 2 to 4
  seconds. A driver stops and waits for it.
- **Room.** A square at the edge of the ground (at a wall, at a cliff, at
  the side of a bridge) costs 4 times a square in the open. A square next
  to such a square costs 1.5 times, and 4 times if one of 8 rays of 1.8
  world units from its middle hits something. Thus the route goes along
  the middle of a bridge and round the end of a wall.
- **The driving.** The driver steers to the farthest point of the route
  that it can go to in a straight line that does not touch the edge of the
  ground. Before a bend of the route it slows down to 7.5, 5.5 or 4 world
  units each second, by the angle of the bend. Near an edge or a wall it
  does not go faster than 9.5 or 6.5. It goes onto a narrow ramp, and up a
  step, along the line of the ramp or the step and at full speed. If it
  stops at a step, it reverses 10 world units along that line and comes
  again. It brakes when there is no ground at the place where the vehicle
  will be in the next second, and it reverses from an edge at which it has
  stopped. A ray finds a tree, a rock or a different vehicle in front, and
  the driver goes round it. The driver of a Ghost points the nose against
  the direction in which the Ghost slides.
- **Edges.** A driver that reverses stops when there is no ground 2.5 or
  3.5 world units behind the vehicle, and reverses slowly when there is
  none 5 or 7.5 world units behind it. A driver that goes forward to get
  clear of something does not go faster than 5 world units a second,
  prefers a direction that has ground for 12.5 world units, and stops for
  an edge. A vehicle that starts to move after it stood (it waited for its
  route or for its team) is not stuck while it moves faster than 0.5 world
  units a second in the first 4 seconds. Before these changes, the
  Warthogs of the south-east base of Coldsnap went off the edge of the
  base in two ways: forward when the game took a slow start for a stuck
  vehicle, and backward when they reversed for a run at a step. In a test
  game of 7 minutes (11 bots that prefer Warthogs), drivers were below the
  base for 37 seconds before the changes and for 0 seconds after them, and
  9 vehicles went up the lifts and 8 went into the gate of that base.
- **The fight.** When an enemy is less than 28 world units away and the
  vehicle is not on the navigation, the driver goes round the enemy across
  the ground in the same way.
- **On foot.** A bot on foot that is not on the navigation, or whose
  destination the navigation does not join, walks across the same squares
  to a destination that is less than 220 world units away. It does not go
  off edges and does not use the gates. The search for it stops at the
  place where the bot is. Where it must walk in a straight line, it does
  not take a step if there is no ground in the next 2.4 world units.
- **The flag.** A driver stops 16 world units from the flag of the enemy
  and walks to it. A bot that has the flag does not take the wheel or the
  gun of a vehicle, because the game then drops the flag. It gets into a
  passenger seat next to a driver of its team. A bot of its team that is
  less than 120 world units away takes the wheel of a vehicle that has a
  free passenger seat, drives to the bot that has the flag, waits, and
  drives to the base. The bot with the flag gets out 16 world units from
  the base.
- **When it stops.** A driver whose vehicle did not move 4 times, or that
  has no way from the place where it is, gets out. No bot gets into that
  vehicle while it is in that place: for 90 seconds if it did not move,
  for 5 minutes if it has no way.

These are games of 10 minutes of capture the flag with 11 bots, with
`HALO_RANDOM_SEED=5`. Before this, a driver had no route between the parts
of these maps.

| | Hugeass | Coldsnap |
| --- | --- | --- |
| Kills | 15 | 3 |
| Deaths with no killer (a fall, or under a vehicle) | 1 | 6 |
| Drivers that got to less than 100 world units from their destination | 5 | 7 |
| Longest time that one bot drove | 261 seconds | 267 seconds |
| Gates used | 1 | 23 |
| Times a driver got out because the vehicle did not move | 10 | 6 |
| Times a driver got out because there was no way | 1 | 5 |
| Flags captured | 0 | 0 |

On Hugeass, the Ghosts and the Warthogs leave the hangars, go down from the
bases, cross the basin and fight. On Coldsnap, the two teams leave their
bases through the gates, meet in the middle of the map and at the flags,
and fight there. These things do not operate well:

- **The flags of Coldsnap.** No flag was captured. In a test with two
  Warthogs put near the flag of the south-east base, a bot took the flag,
  got into a passenger seat, and a bot of its team drove it 2000 world
  units to 21 world units from its own flag. There the Warthog went into
  the canyon (the driver now stops at the flag and does not go round it;
  this was not tested again). The flag of the north-west base is on a
  platform above a canyon that the map of the ground does not have: 3 of
  the 6 deaths with no killer were bots on foot there.
- **The aircraft.** See [The bots in a Pelican, a Longsword and a
  jet](#the-bots-in-a-pelican-a-longsword-and-a-jet). The flag of the
  south-east base of Coldsnap is under a roof, and no aircraft goes to it.
- **On foot, far from all.** A bot on foot whose destination is more than
  220 world units away does not walk to it.
- **Hugeass.** Some drivers of Warthogs stop at the top of the hangar
  bridges and get out.

With `HALO_BOT_LOG` set, the lines that start with `bots: country:` give
the size of the map of the ground, each gate, each lift, each search, and
where each driver is every 3 seconds. A line that starts with `bots: drv`
gives each driver of a ground vehicle each second: its place, its speed,
its throttle and how it drives (`mode 1`: far across the map, `mode 2`: by
the map of the ground, `mode 3`: by the navigation). `HALO_BOT_COUNTRYTRACE=1`
adds a line for each driver every third of a second.

### Ground vehicles on all maps

On each map, the driver of a Warthog, a Ghost or a Scorpion drives by the
map of the ground of the section above: the same route, the same steering
and the same speeds as on the very large maps. Before, a driver on an
ordinary map followed the areas of the navigation. A driver uses the areas
where the map of the ground has no way or the vehicle is not on it, and for
12 seconds after the vehicle did not move 4 times. A turret is not driven.
On a map whose navigation is whole, the map of the ground is made only for
the part that the navigation has, and 30 world units round it (the shell of
Death Island goes out to the horizon). The game makes it in 0.1 seconds or
less on these maps and keeps it in `navcache/<map>_0.country`.

These are games of 7 minutes of capture the flag with 11 bots that prefer
vehicles (`HALO_BOT_CRAFT=vehicles`), with `HALO_RANDOM_SEED=5`, each one
time by the areas (`HALO_BOT_COUNTRY=0`) and one time by the map of the
ground. The speed is the mean speed of a driver that is on its way (not
when it waits for its team and not when it goes round an enemy), in world
units a second. Slow is the part of that time below 1.5 world units a
second.

| Map | Speed, areas | Speed, ground | Slow, areas | Slow, ground | Kills from vehicles, areas | Kills from vehicles, ground |
| --- | --- | --- | --- | --- | --- | --- |
| Blood Gulch | 3.3 | 3.6 | 24% | 25% | 13 | 13 |
| Sidewinder | 2.7 | 3.9 | 37% | 20% | 12 | 14 |
| Danger Canyon | 3.8 | 3.7 | 21% | 23% | 10 | 13 |
| Death Island | 3.5 | 4.3 | 24% | 12% | 4 | 11 |
| Ice Fields | 1.0 | 2.1 | 81% | 53% | 9 | 25 |
| Timberland | 2.7 | 3.2 | 29% | 21% | 1 | 8 |

A driver that has a gunner and goes round an enemy that nobody in the
vehicle sees can go round for a long time. This is not changed.

### The bots in a Warthog

In a team game, a bot that drives a vehicle with more than one seat does
not go immediately:

- It waits 1.5 seconds at the wheel when a seat is empty.
- It waits up to 3.5 seconds when nobody is on the gun and one of its team
  is on foot less than 14 world units away.
- It waits up to 7 seconds while a bot of its team comes to the vehicle
  from less than 12 world units away, or a person of its team stands less
  than 9 world units away.
- It goes immediately when somebody is on the gun and nobody of its team is
  near, and when all the seats are full.
- It does not wait when an enemy that it sees is less than 25 world units
  away, or when it was hit a moment ago.

A vehicle that stands with a driver of the team and nobody on the gun is
worth more to a bot on foot that is less than 16 world units away. The
nearest bot gets on the gun, whatever its job is.

In five test games of capture the flag with 11 bots (Blood Gulch twice,
Sidewinder, Death Island, Danger Canyon), 33 Warthogs went away: 11 with a
gunner, 22 with only the driver. For 18 of those 22, nobody of the team was
on foot less than 14 world units away.

A bot that drives alone (nobody on the gun, and a vehicle whose driver has
no gun of its own), with no enemy near, drives to the nearest person of
its team on foot less than 80 world units away and stops beside them for
5 seconds, for them to get on. When the person does not get on, the bot
asks nobody for 20 seconds. (It does not do this for bots: in test games
it did not change the score.)

A bot at the controls of a fixed gun (the Covenant turret of Gephyrophobia)
stays there and shoots. When it has no target for 25 seconds it gets off
and leaves that gun alone for 30 seconds. Before, it tried to drive the
gun, was stuck, and got off.

A bot at the wheel of a vehicle on the ground that stands for 10 seconds,
not waiting for anyone and with no enemy to shoot (the place that it goes
to is somewhere a vehicle cannot go, or it has no way there), gets out and
leaves that vehicle alone for 30 seconds. On Hugeass, bots stood in a
Tachikoma by the place where it comes for 8 minutes.

A bot that drives a vehicle on its side or on its roof gets out after 1.5
seconds. It does not leave the vehicle alone: the action button beside a
vehicle on its side puts the vehicle back on its wheels, and the bot then
gets in again.

`HALO_BOT_OFF=drive` turns off the fixed gun and the vehicle on its side,
and `HALO_BOT_OFF=pickup` the ride for a person. In 30 test games
(Blood Gulch, Sidewinder, Danger Canyon, Death Island, Gephyrophobia,
Icefields, Timberland, Hugeass; capture the flag and team slayer; the same
seeds as before the changes), the bots got out of a stuck vehicle 7.3 times
each 10 minutes instead of 10.7 (on Gephyrophobia 1.7 instead of 21), and
killed 14.3 players from a vehicle instead of 11.6. On Hugeass they drove
a vehicle on its side for 4.7% of the time instead of 7.5%. In 40 games of
team slayer with the fixed gun and the vehicle on its side on for one team,
the score of that team did not change by more than chance.

### The bots in a Banshee

`port/linux/game/bot_flight.c` flies each vehicle that has the physics of
the Banshee (the type `alien fighter`; the jets of some Halo PC maps have
this type also).

- **The map from above.** When the map loads, the game makes a map of
  squares of 2 world units: the top of the ground in each square, the
  lowest thing above it, and the top of each tree or large rock that stands
  there (scenery that has a collision model and a radius of 1.5 world units
  or more). The game finds these tops with rays. This took 0.03 seconds on
  Death Island (29 trees and rocks) and 0.06 seconds on Timberland (43).
- **The height.** A pilot flies 4.5 world units above the highest ground of
  the next 2 seconds of its way, and 1.5 world units above the trees there.
  It goes round a thing that is more than 30 world units higher than the
  two ends of its way (a tower). Three rays along its way, one from the
  middle and one from each wing, find the things that the map does not
  show. The pilot climbs over such a thing or turns away from it.
- **The look.** A Banshee does not go exactly where its pilot looks: its
  nose is 15 degrees above the look, and it sinks. A pilot that looks 25
  degrees down flies 6 degrees down. The pilot corrects its look each tick
  by the direction in which the Banshee moves.
- **Where it goes.** At full speed to the nearest enemy that is under the
  sky. If no enemy is under the sky: in capture the flag, to the base of
  the enemy; in the other games, to the nearest enemy. It flies circles
  there. A pilot that has guns does not land to take the flag. In capture
  the flag, the enemy that carries the flag of the team comes first.
- **The attack.** The pilot starts a run when it sees the enemy at less
  than 45 world units. It first comes down to a little above the enemy,
  then it looks at the place where the enemy will be and shoots. The shots
  go where the pilot looks only when the nose of the Banshee is less than
  50 degrees from the look (the game turns a shot of a player that far and
  no more). At less than 15 world units, the pilot stays in the air near
  the enemy for up to 5.5 seconds and continues to shoot. Then it flies
  away past the enemy and comes back.
- **The fuel rod.** The second trigger of the Banshee fires it. It is slow
  and it falls. The pilot calculates where to look from the speed of the
  Banshee, the speed and the fall of the fuel rod, and the movement of the
  enemy. It fires when the fuel rod will land less than 1 world unit from
  the enemy and the enemy is less than 17 world units away. The gun fires
  one fuel rod in about 4 seconds.
- **When it is hurt.** A pilot whose shields are below 30% flies away from
  the enemy, to a place that the enemy does not see if there is one in the
  next 30 world units. It comes back when the shields are above 30% again,
  or after 9 seconds.
- **To get in.** A bot presses the button when the game offers the seat
  that the bot wants. Before, a bot pressed it only when it stood less than
  0.55 world units from the door of the seat. The door of a Banshee is
  under its wing, and the bot stood 0.6 world units away and did not get
  in. A bot also does not stop its way to a vehicle because the straight
  line to it does not get shorter (a Banshee on a roof, or behind a
  teleporter), if the route gets shorter.

Four sets of six test games of 5 minutes with 11 bots (capture the flag
and slayer on Death Island and Gephyrophobia; the last two sets with the
code as it is now):

| | Each set |
|---|---|
| Bots that got into a Banshee | 21 to 25 (1 to 7 in a game) |
| Time in the air for each flight | 42 to 54 seconds |
| Hits against something | 0 or 1 in 16 minutes in the air |
| Kills from a Banshee, for each minute in the air | 0.6 to 0.7 |
| Pilots shot down, for each minute in the air | 0.8 to 1.3 |

With the code of the build before this one for getting in, 2, 3 and 2 bots
got into a Banshee in three games of 5 minutes on the same maps, and 27, 11
and 29 times a bot stopped at the door or on the way. The other numbers
were not measured for that build.

A bot on foot aims well at a Banshee, and most pilots are shot down when
they fly away from an enemy that is near. The hits that remain are against
the wall of a building next to which the Banshee starts, and against a
second Banshee.

### The bots in a Pelican, a Longsword and a jet

These are the aircraft of some Halo PC maps (Hugeass, Coldsnap). The numbers
in this section are from test games of capture the flag with 11 bots on
these two maps.

**The Pelican and the Longsword** have the physics of the Pelican (the type
`human plane`). Such an aircraft flies in two ways. With the throttle
closed, its jets hold it up: the jump button gives a little more than its
weight, the crouch button much less, and it moves the way it leans. With
the throttle open, it goes along its nose at its top speed and its wings
hold it up. The air stops it quickly: about 2 percent of its speed in each
tick.

- **Up.** A pilot goes up 3 world units on the jets, turns to its route,
  and opens the throttle. Under a roof, it stays on the jets, 1.6 world
  units above the floor below it and the floor 7 world units ahead, at 6
  to 9 world units a second, until it is out. Under a roof it does not go
  forward until its nose is less than 0.5 radians from the way out (the
  Longsword of Hugeass stands with its tail to the door of the hangar; it
  went forward during the turn, into the wall, and stayed at the ceiling:
  4 of 5 Longswords in one test game, none of 3 and none of 2 in two games
  after this). A pilot that has something above it (the bottom of a
  bridge) does not go up on the jets: it flies out on its wings from the
  height where it is.
- **Down.** A pilot closes the throttle at a distance of 2.5 seconds of
  flight plus 20 world units from the place, comes over it on the jets, and
  goes down at 4 world units a second or less. In one test game, 14
  landings out of 14 were 3.5 world units or less from the place.
- **Under a roof.** The game keeps the way that each aircraft takes out of
  a place under a roof (a point each 6 world units, for aircraft that bots
  fly and aircraft that people fly). An aircraft that must land under a
  roof goes to the open end of the nearest such way and follows it back.
  Thus a Pelican of Hugeass goes back into its hangar and lands on its
  pad. A place under a roof that no aircraft came out of has no way in.
- **To get in.** The doors of the seats of these aircraft are in the hold
  and at the cockpit, more than 1 world unit from where a body can stand,
  and the game lets a player in only from 1 world unit. A bot that stands
  less than 3.5 world units from the door of its seat, next to an aircraft
  that does not move, is put into the seat (with the function that the
  action button calls). A bot takes the seat whose door is nearest.

**To carry people.** In a team game, the pilot of an aircraft with more
seats than its own does these things:

- It stays on the ground where it took the aircraft: 4 seconds always, up
  to 30 seconds while a bot of its team comes to the aircraft from less
  than 80 world units, up to 20 seconds while a person of its team stands
  less than 14 world units away, and up to 14 seconds while fewer than 2
  are in it and one of its team is on foot less than 70 world units away.
  Bots on foot that are not defenders come to such an aircraft from up to
  80 world units.
- With people in it, it flies to the flag of the other team (in King of
  the Hill, to the hill; in other team games, to 45 world units from the
  nearest enemy). It lands short of the flag by its own size plus 5 world
  units, with its tail to the flag, and the bots in seats that are not
  guns get out.
- It stays there on the ground, up to 50 seconds, while one of its team is
  on foot less than 90 world units from the flag. It leaves when its pilot
  has no shields after 8 seconds.
- When one of its team takes the flag, that bot gets into a seat in which
  the map lets a player hold the flag, and the pilot flies to the flag of
  its own team, lands, and the bot gets out and walks to it. If the bot
  with the flag is on foot more than 150 world units from its base, a
  pilot with an empty seat flies to it and lands next to it.
- With nobody in it and 2 or more of its team on foot at the place where
  it took the aircraft, it flies back there for them. It starts back only
  when it is more than 200 world units from that place.

A bot that just got out of such an aircraft and is still next to it walks
first the way that is open the farthest (rays at the height of the chest),
because the hull is between it and its route.

**Which seats keep the flag** is different on each map. The game asks the
same question that it asks when a player sits down (the animations of the
player for that seat and the flag). On Hugeass, all the seats of the
Pelican and the seat of the jet keep the flag. On Coldsnap, no seat of the
Pelican keeps it, four seats of the Longsword do, and the seat of the jet
does. A bot with the flag takes only a seat that keeps it. When the seat of
a pilot keeps the flag, a pilot that is alone lands at a flag that is under
the open sky, gets out, takes it, gets in again, and flies it to its base.
The pilot nearest the flag does this, and only when nobody of its team is
on foot less than 40 world units from the flag.

**The jets** have the physics of the Banshee, and the code of the Banshee
flies them. A jet goes 30 world units a second (the game does not let a
vehicle go faster than 1 world unit a tick, whatever its tag says). A pilot
of a jet keeps the throttle open in a turn, and leaves a hangar at full
throttle when the way out is clear for more than 70 world units and the
nose is on it.

**The gates of Coldsnap.** A jet of Coldsnap stands in front of a tube in
the wall of its hangar, and the script of the map moves a jet that is in
the tube to the sky. The tube is 6 world units wide and 3.3 high at one
base, and 4.2 wide and 1.6 high at the other. A pilot goes to the tube
level along the floor, and the game puts the jet into the trigger volume
when the jet is less than 24 world units from the middle of the volume,
points at it, and nothing of the map is between. In one test game all 8
jets left their hangars this way in the first 35 seconds. Before this, no
jet left.

The Longswords of Coldsnap leave through two larger volumes (62 and 60
world units across) that put them on top of the mountain. A pilot of a
Longsword flies into its volume on its wings. Volumes that are larger than
90 world units are parts of a base, not gates, and no pilot flies to them.
In a test game of 5 minutes with bots that prefer the Longsword, two
Longswords left their hangars and killed 16. Before this, a Longsword
stayed in its hangar with its pilot and the bots in its seats.

**The guns of the jets.** A gun whose projectile goes 5 world units a tick
or faster has a range of 15 ticks of its projectile (150 world units at
most), whatever range its tag gives. A pilot shoots missiles that do not
fall at aircraft also. In a test game of 10 minutes on Hugeass, the jets
killed 8.

A pilot that leaves an aircraft because the aircraft is stuck does not
take it again, and no other bot takes it, for 180 seconds.

In a test game of 9.5 minutes on Hugeass, two Pelicans took 3 and 5 bots
to the flags, a bot of each team took the flag and got in again, and one
Pelican landed 12.5 world units from its own flag and the team scored.
These things are not complete:

- A pilot lets a bomb of the Longsword go when the game computes that it
  falls less than 5 world units from the enemy. The pilots of the jets of
  Coldsnap get few kills.
- A jet does not land at a flag that is under a roof.
- A pilot that carries people does not shoot.

With `HALO_BOT_LOG` set, a line with `the <vehicle>: <job>` tells each
change of what a pilot that carries people does (`load`, `drop`, `pick
up`, `deliver`, `home`). `HALO_BOT_AIRTRACE=1` adds two lines a second for
an aircraft on its jets or under a roof.

### Vehicles that come back

When the game type has a time for vehicles to come back, the game puts
back a vehicle that is destroyed, or that is empty and away from its
place, after that time. A vehicle that the map names comes back as the
vehicle of that name, made as the script of the map makes it. Before, it
came back as a copy with no name: the scripts of a map did not know the
copy (a gate of Coldsnap did not move it), and a script that makes a
vehicle again when it is gone made a second one. The game now does this
for 256 vehicles of a map, not 64 (Coldsnap has 65).

In a test, all the empty vehicles of Coldsnap and Hugeass were killed at
10 seconds. With a time of 30 seconds, all of them were back with their
names at the end of the test, 80 seconds later. With no time (the setting `never`), only the
vehicles that the scripts of the maps make again came back (the Longsword,
and two kinds of walker); the wrecks of the others stayed.

### Coldsnap's CTF

- **Scenery as floor on Custom Edition maps:** the bots' navigation was
  worked out from the map's own collision only, and a Halo PC map builds
  with scenery what the Xbox's build into the map. Coldsnap's blue flag
  stands on a bridge that is scenery, so there was no floor there and no
  way to it. Every piece of scenery 6 units or more across now goes into
  the navigation as the map does: its tops are floors, its sides walls. On
  Coldsnap that is 9 pieces; the flag now has a way to it, 19 seconds from
  the land beside the bridge. Navigation already worked out without them is
  worked out again (`HALO_BOT_OFF=scenefloor`).
- **Born off the floor:** two bots born on a ledge of Coldsnap's, the floor
  under them 3 units down, stood there the whole game: there was no area
  within 2 units and no way from where they stood. Off the areas, a bot now
  looks for one within 4 units, and after a second within 8
  (`HALO_BOT_OFF=farspot`).
- **Far flags:** on a map navigated in parts (Coldsnap, Hugeass), the flags
  are weighed by distances ten times a small map's. A flag more than 250
  units off is gone for in a vehicle first: on foot it counts a third, a
  vehicle three times as much, from three times as far. Weighed by a small
  map's distances, the enemy flag a mile off was worth less than any vehicle
  near by (`HALO_BOT_OFF=ctffar`).
- **Out at the end of the road:** a driver stopped by the flag gets out
  once it is nearly still after a second, not only when quite still. A
  Warthog held at the edge by the bridge crept over it with its driver in
  it (`HALO_BOT_OFF=outsoon`).

- **The objective known wherever it is:** where the flags are, who carries
  one, the hill and the ball are known to every bot wherever they are, seen
  or not, as a player knows them from the waypoints; only the people a bot
  shoots need seeing. On a map navigated in parts, all of these are now
  weighed by the big map's distances, not only the flags themselves
  (`HALO_BOT_OFF=ctffar`).

- **Out of the vehicle at home:** a bot carrying the flag at the wheel of
  a vehicle drove home and held at its stand as it would for someone aboard
  with the flag, and stayed in (a Ghost by its own flag stand on Hugeass,
  minutes at a time). Now it gets out there to score
  (`HALO_BOT_OFF=carrierout`). The button to get out is pressed and let
  go, not held. Stopped by the flag to go the rest on foot, a vehicle that
  never quite stops (a Ghost hovers) counts as stopped after a moment
  (`outsoon`).
- **Lanes to the flag:** in a game of flags, each side now works out its
  lanes to the other flag at the start of a game: the quickest way, and up
  to three more that share little of it in their middles (their two ends,
  out of the base and up to the flag, are every lane's), or that go on foot
  where it goes by a teleporter, up to four times as long. Each bot draws
  one at the start of the game, the quicker likelier, and keeps it through
  its lives. It draws another when it dies on it, and when one of its side
  dies on it, each of the others on it does too, one time in three; the
  side remembers its deaths on each lane, fading by half in a minute and a
  half, and the deadlier a lane, the less often it is drawn. Before, on
  Chill Out, every one of 81 trips from a base to the other flag was by a
  teleporter; in two games now, 15 of 51 went on foot, by the bridge, the
  ramp or the rooms (`HALO_BOT_OFF=lanes`).
- **Lanes on every map, every game:** lanes are no longer only for the
  flag. Any long trip (the hill, the ball, a walk across the map in slayer,
  team slayer or a free-for-all) uses a set of lanes from about where the bot
  is to about where it is going. Sixteen sets are kept, and the least
  recently used one is replaced. Whether two ways count as different scales
  with the map: they must be a twelfth of the distance apart (4 to 20
  units). On Blood Gulch or Sidewinder, two ways a few units apart across
  open ground are one lane. A lane that got a bot the flag or the ball is
  drawn more often after that, by that bot and its side; a lane it died on
  is drawn less often (`lanesall`: lanes for the flag only).
- **Wander (a trait):** each bot has its own taste for going its own way.
  It is fixed for the game and varies a little each life. A bot that wanders
  more takes another way more often, up to two trips in five more, and
  picks the longer lanes nearly as often as the quickest. A bot that
  wanders little keeps to the quickest way (`wander`: everyone in the
  middle).
- **Sticks (a trait), team slayer:** whether a bot follows its team's squad
  depends on how much it sticks with the team (its own, for the whole
  game) and on its side's mood. The mood changes every minute and a half:
  for part of a game the side moves as one, for part it spreads out. The
  leader leads either way (`sticks`: everyone follows, as before).
- **Map awareness by level:** from level 3 up, a side has a sense of where
  enemies it hasn't seen are. Once a second, each of them may be added to
  what the side knows, more likely at higher levels and when they are
  shooting or in a vehicle. The position is rougher at lower levels. Bots
  of level 3.5 and up in team games route around what their side knows,
  on foot and driving, when they are hurt (shields or health under half).
  Bots that aren't hurt take the fights on their way (`awarefight`: hurt
  or not, as before). The flag carrier goes round them either way.
  Neither applies on the way to a place to hold (a guard's post, a place
  to meet them). Over two seeds per map, against the build before this:
  Chill Out CTF went from 14.4 to 15.8 kills a minute (captures 4 to 7),
  Blood Gulch CTF 10.4 to 10.7, team King of the Hill 20.6 to 21.7. Lanes are drawn away from known enemies, and a bot
  setting out on a lane with enemies along it may switch to another
  (`mapaware`).
- **Driving around them:** the vehicle mesh now has its side's danger
  costs, so drivers route around known enemies within 40 units, unless
  they are driving at them. On a long drive across country (Hugeass), a
  driver picks a point 70 units to the side of a known enemy near its way
  and drives by it. It drops the detour if the way is blocked
  (`drivearound`).
- **Meeting them:** each side keeps track of the ways the other side takes:
  where its own bots saw them and where they killed its people from, fading
  over a minute or so. Bots go to the busiest of these and hold a spot a
  few units short of it, on their own side, to meet the enemy there. The
  patient and the higher levels do this more. A bot that dies doing it
  comes at that spot from another side next time (`meet`). In a game of
  flags the flags come first. Defenders go to meet them on their own half
  of the map. Attackers meet them only where it is on their way to the
  other flag (a quarter longer at most), going there and on rather than
  holding (`meetway`: defenders only). Both only while both flags are at
  home: once a flag is taken, everyone goes for it (`meetflags`: as in any
  other game). With
  the hill or the ball, meeting counts for half as much. In test games of
  slayer there were more fights in the middle of the map (Wizard: 75 deaths
  against 45). In CTF, flag pickups stayed level with meeting off (Chill
  Out 23 against 24, Blood Gulch 66 against 71).
- **Team King of the Hill: one holds, the rest guard:** while nobody on a
  side is on the hill, everyone goes for it, and the first one there holds
  it. The rest stand guard around it: a first row just off its edge, a
  second row a few steps further out, fanned toward the nearest enemy (or
  where the enemy has been coming from). If someone of the other side is
  on the hill, everyone goes in to clear it. When the holder dies, the next
  nearest bot takes over (`hillguard`: everyone on the hill, as before;
  `HALO_BOT_HILLGUARD_TEAM=<0|1>` makes only one side guard, for
  comparing). In games pitting a guarding side against an all-on-the-hill
  side, the guarding side came out ahead in two and behind in two.
- **Team Oddball: round the carrier:** teammates of the ball carrier spread
  out around them, about four to six units off, between them and the
  nearest enemy, and keep with them (`ballguard`).
- **Oddball: the carrier runs, the rest hunt it:** the bot with the ball
  heads for places away from all of the enemy, not just the nearest. Each
  place is scored by how far it is from the nearest enemy and from the
  rest. Places whose way runs toward the nearest enemy are marked well
  down, and among the best few, one out of the nearest enemy's sight wins.
  The carrier keeps moving rather than standing. When it is pressed (shot
  at, a target in view, or an enemy within 15 units), it jinks either side
  of its way every half second or so and jumps now and then, never off an
  edge (`ballrun`, `balljink`: off). Everyone else still goes after the
  carrier and fights whoever they meet on the way. On Chill Out, over two
  games, the average hold went from 3.8 to 5.4 and 3.9 to 8.4 seconds, and
  the longest from 16 to 25 and 18 to 97. `HALO_BOT_BALLTRACE` logs who
  holds the ball each second, and how near anyone is to it when loose.
  On Hang 'em High the ball starts on a strip of ledge that can only be
  reached by a three-unit jump across a gap. Bots near a goal on foot now
  go for whichever area within reach of it is quickest to get to
  (`besidearea`). An item a little below them, past a kerb or rail, gets a
  hop toward it every so often (`pickuphop`). Over four test games the
  ball was taken in two (47 and 188 seconds of 580 held), against small
  amounts in two games before. The jump across stays hard, and bots that
  fall short drop to the floor below.
- **Any seat:** a bot getting into a vehicle that someone drives, or that
  another bot of its side is on its way to, takes whichever free seat's
  door is nearest. A bot that would be the vehicle's only rider still goes
  for the wheel. A seat the game offers that will do is taken at once,
  even when it isn't the one the bot was walking to (`anyseat`).
- **Jumps up across a gap, and pads jumped from (Chill Out's blue base):**
  next to the blue flag there is a pad 0.5 high, and from it a person
  jumps up and across to the ramp that curves round. That is 0.71 up over
  about a unit and a half, and it saves about 1.4 seconds from the flag up
  the ramp (5.0 s against 6.4 s on the nav mesh). The bots never took it,
  for four reasons:
  - The nav mesh had no way there. A gap jump was only allowed where it
    lands at most 0.5 higher, the height a running jump reaches without
    tucking the legs. Gaps now go up to the height a ledge is jumped onto
    (0.76), with the legs tucked over the far lip. That counts only over
    as far as the jump carries by the time it is that high, at 85% of a
    run (`gaptall`; the nav cache version is bumped, so caches are rebuilt
    once).
  - Jumping up onto the pad at a run, the bots came down past its far
    side and never took the second jump. They now go up onto a small pad
    that a jump is taken from at four fifths of a run (`padjump`).
  - Coming down onto the pad at a run, going the jump's way, the jump
    button is held so the second jump goes the moment the feet are down,
    keeping the speed (`jumpon`). A bot that is already running the
    jump's way near the edge goes straight into the jump instead of
    turning back for a run-up it has no room for (`runon`).
  - Speed decides whether the jump is made. Off the pad at two thirds of a
    run they fell short; at a run they made it. A jump up across now gets
    the longest run-up the floor allows, up to two units (`longrun`).

  Bots sent back and forth between the blue flag and the ramp made the
  jump 26 times in 35 tries, against about one in two before the run-up
  change, and none of them took it at all before this. A failed try costs
  that jump some time in route planning, as any failed jump does, so bots
  that keep missing go the long way round. `HALO_BOT_AREABOX=x0,y0,x1,y1`
  logs every nav area in a box and the ways out of them that are more
  than a walk, for looking at a spot like this one.
- **The time to a place, not to its area's middle:** the navigation's time
  from one place to another was to the middle of the area the other is in,
  as its route search works it out; now the way is followed to its last
  link and the time taken from the end of that to the place itself. For two
  hundred of a person's jumps between areas (a movement log), the
  navigation's time against theirs went from 1.30 times on the median (1.76
  on the whole, 74 of them more than half as long again) to 1.16 (1.38; 36)
  (`pointtime`).
- **Jumps up taken the way a person takes them:** from a movement log of
  a hundred and twenty of one person's jumps up, what they do rather than
  where: at a full run square to the ledge, off the ground about a unit and
  a half to two from where they come down, so that they reach the face at
  the top of the jump; the tuck eight to ten ticks in, its lift done just
  before the face, and none for ledges under about half a unit. A bot that
  comes at a ledge so, at a run, onto a floor that goes on past it (not a
  crate's top, gone over and off the far side), now jumps it that way, from
  where it is, rather than taking the jump up only at the foot of the face,
  a step off, where there is no run left (`jumptech`). On a course of
  eighteen ledges on six maps, one bot up and down each for a minute, the
  same times and as few missed (the bots' own jump up was as quick on all
  but a couple); in tours of seven maps it is seldom come at so. Going back for a run-up first, as for a gap, cost a second
  a ledge (`HALO_BOT_JT_BACK`); letting the legs down at the top, over the
  ledge, as the person does, missed more of them (`HALO_BOT_JT_RELEASE=1`).
  For tests like these, `HALO_MOVE_LOG_PLAYER=n` logs a bot's own
  jumps in the same log, and `HALO_BOT_TOUR_NEAR=across,up` for how near a
  tour's places must be got to (1.5, 1.2).
- **Not "there" under a ledge:** a bot sent somewhere on top of a ledge
  stopped under it, for good, once it was within the goal's reach across
  (a unit or so): the goal was taken as reached at up to a unit and a half
  above or below. Now a goal whose floor is more than 0.4 off the floor the
  bot stands on is not reached until the bot is up (or down) there
  (`arrivelevel`).
- **A hop over what holds a bot up on a walk-over:** a "gap" the areas
  say has floor all the way across (a squeeze past a rock, a crack) is
  walked; where something thinner than a body stands a hand off the line,
  as the lights in Carousel's lower floor, the bot walked into the same spot
  till the way was given up, and most of Carousel's were. Held up on its
  feet, all but still, a third of a second, it now hops over: Carousel's
  gaps went from about a quarter made to two thirds, in tours, and the other
  maps were as before. Let hop sooner (`HALO_BOT_WALKHOP_SLOW=0.5`,
  `HALO_BOT_WALKHOP_TICKS=6`), more were made, but Chill Out's walk-overs
  were then taken more and its tours went a tenth slower (`walkhop`).
- **A fall at a jump counts against the same jump beside it:** a gap or
  ledge is often a row of ways side by side, one from each span of the rock
  it is jumped from; fallen at from one, the next was offered, and fallen at
  the same way (three side by side over the gap by Beaver Creek's blue-base
  rocks, in one game). A way begun and lost by a fall now counts as failed
  for the ways of its kind that start, leave and land within a unit of it
  too. In tours of six maps, 1.5 in 100 more legs in the time, and an eighth
  fewer gaps failed (`failalike`).
- **Through slots too narrow for an area:** floor at a step's height all
  the way, a hand or more from the walls, but under the two fifths of a unit
  an area keeps from them, was no way at all: Beaver Creek's creek goes
  under the bridge through one, by a post, which a person walked in two
  thirds of a second and the navigation went round in nine. The floor of
  an area facing such a sliver is looked along up to a unit, and where it
  comes out on another area's floor the slot is a way, walked as any
  walk-over (its clearance tested at a walking body's knee and chest, not a
  jump's arc, which under the bridge was in the bridge), at a second more
  than its walk. Beaver Creek's walk-overs went from 433 to 1127; in tours,
  its legs a tenth quicker, Hang 'em High's too, Wizard's and Damnation's as
  before, and the slots made 97 in 100 times (`sliverway`; the navigation
  cache's version is 48).
- **A person's jump played back by a bot:** `tools/move_replay.py
  logs/move_log.csv logs/move_jumps.txt <line> replay.txt` takes a jump of
  the movement log (from a second before it to half a second after), and
  `HALO_BOT_REPLAY=replay.txt` has the first bot of a game put where the
  person was, going as they went, and given their stick, facing and buttons
  tick by tick; `tools/move_replay.py compare replay.txt <game's log>` sets
  its path against theirs. Played back, a person's crouch jump 0.71 up onto
  Chill Out's ledge by the red base came down within a tenth of a unit of
  where theirs did, every time: the log has all that a jump is. With
  `HALO_BOT_REPLAY_JUMP=n`, `HALO_BOT_REPLAY_CROUCH=n` (the press n ticks
  later) and `HALO_BOT_REPLAY_TUCK=a,b` (crouched from a ticks to b, instead),
  how much of it may be off: the jump a sixth of a second either way; the
  crouch from any time after the feet are off the ground (not with the
  press: then there is no jump), the later the further it carries, and a tap
  of three ticks enough; let go anywhere but while the feet go over the lip.
- **The tuck as late as the jump allows:** from the playback above, a bot's
  tuck on a jump up (and a gap up) waits, in the air, until untucked its
  feet would be short of the lip when it gets to the face, going as it is,
  and the face is the tuck's six ticks of lift and three more away; jumps it
  clears untucked (most to 0.65 up, come at at a run) get none, and keep
  their speed. Jumped from at the face, as the bots mostly do, the tuck is
  begun as soon as the feet are off the ground, as before (`tucklate`). In
  tours of six maps and on the ledge course, as many made and as quick.
  `HALO_BOT_RUNONWIDE`: a jump up begun as a person's from up to two and a
  half units off and steered onto, not only when already square and at a
  run; not by default, as many ledges slower as quicker.
- **How fast a bot runs, in its jumps:** a game type's ball carrier, and
  slayer's much killed and much killing, run faster or slower than the
  usual (the player's speed, which the game moves them by). A gap's run and
  jump are now worked out at the speed the bot runs at: faster, it no longer
  eases off to the usual speed (and lands as far on as the floor allows);
  slower, a gap too far for its run even with the steering in the air is
  not run at but gone round, for that bot alone, for twenty seconds, and is
  no failure of the gap's for the others. In tours with every bot a quarter
  slower, Wizard's gaps went from 78 and 86 in 100 made to 85 and 87, the
  tours as quick; a quarter faster, a fiftieth more legs (`speedaware`).
  `HALO_BOT_SPEEDSCALE=1.25`: every bot that much faster, for testing.
- **Tried, and not by default:** `HALO_BOT_LINEUP` has a walking bot turn
  onto the line through a jump up a few links ahead, square to it, a unit
  and a half or more out, to take it at a run as a person does; in tours it
  cost a twentieth on Beaver Creek, Damnation and Hang 'em High, where most
  jumps up are onto crates, not taken at a run whatever. `HALO_BOT_SLIDES`
  (with `HALO_BOT_NOCACHE=1`) traces slides down banks too steep to stand
  on, as ways down; Beaver Creek's banks a person was quicker over were in
  fact a jump and a drop the navigation has, and the slides shortened none
  of a person's 292 moves.
- **What a jump up takes, found by trying it:** `tools/jump_lab.py` makes
  up jumps onto ledges of a map (from a navigation dump), each tried every
  way: off the ground half a unit to two from the face after a full run,
  the legs not tucked, tucked early, tucked so the lift is done just before
  the face (held, or a tap), and a bot plays them all in one game
  (`HALO_BOT_REPLAY` takes a file of many stretches now, each after its own
  `#` line; `HALO_BOT_REPLAY_WAIT` the ticks between them). On 33 ledges of
  five maps: to about 0.6 up, no tuck, from anywhere to 1.7 off, the
  quickest; from 0.6 to 0.92, a tuck whose lift is done three ticks before
  the face, off the ground 0.9 to 1.3 from it at a full run, made every one,
  and was the quickest of the tucks; a unit up onto a level top, none. The
  bots' own jump, from standing at the face, goes to 0.84. With
  `HALO_BOT_HIGHRISE=0.92` the navigation finds jumps up to 0.92 where there
  is a straight level run of two and a half units at the face, reckoned 2.5
  s dearer for the run, and a bot takes them so: square to the face, off a
  unit from it, at a full run or back for another run, and not from a walk
  (another way, if there is no run to be had). Not by default: on six such
  ledges the ways round them were as quick or quicker.
- **Onto ladders at a jump:** at higher difficulties, bots jump onto a
  ladder at a run from about two thirds of a unit out, as the movement logs
  show people doing on Longest. They grab it about six tenths up and skip
  the bottom of the climb (`ladderjump`).
- **The high ground in slayer** (off for now, `HALO_BOT_PERCH=1` to try
  it; bots stood about more with it): now and then a bot with a gun that reaches
  goes up to a high place that sees a lot, holds it a while, and shoots
  down from there. These include the roofs of Battle Creek's bases and,
  for a bot holding the sniper rifle, the rifle's own spawn when it is up
  off the floor. The spot must be higher than the bot, within 45 units and
  in sight of the nearest enemy. Campers and better bots do it more often
  (`perch`). With a gun that reaches (a pistol, a sniper rifle, a rocket
  launcher, a rifle under 18 units), a bot up there fights from there while
  its target is 6 or more units off or well below, and keeps climbing to it
  while they are far (`perchfight`). Only spots within 10 seconds' walk
  are chosen. A close fight still comes first, so in a crowded game they
  seldom get up there.
- **Rockets in a big game:** in two 30-bot rocket games on Derelict, bots
  fired 210 rockets from 1.5 to 2.8 units (none before), 28% more rockets
  in all, and kills rose by about a quarter.
- **Better melee:** good bots now go in for a beatdown whatever their
  habits: when the target's shields are nearly gone a few steps away, at
  arm's length when no shotgun blast is ready, and from anywhere near with
  nothing to shoot (`meleeplus`). They run straight in rather than on the
  slant of a strafe (`meleerun`), and swing a moment sooner when closing
  fast (`meleelead`). In four free-for-alls, melee hits went from 57 to 75.
- **Rockets up close:** bots fire the rocket launcher down to 1.5 units
  when their shields can take the blast or the target's shields are almost
  gone (2.2 when theirs are low; it was 2.8 always), at the body rather
  than the floor inside 4 units, and no longer swap away from it or back
  off at 3 units (`rocketclose`).
- **Bodies and dropped weapons cleared by the game's size**
  (`game.cleanup_scale`, on by default): in a game this machine hosts, the
  Xbox's 30 seconds before a body or a dropped weapon is cleared is cut by
  how many players there are and how much is lying about, against 16
  players, 12 bodies and 40 dropped weapons. With twice as much, half the
  time, down to 5 seconds for a weapon and 3 for a body. Weapons the map
  put out, waiting to be picked up, keep their time.
- **Melee timed to land:** the blow lands 4 to 5 ticks after the button
  and reaches a little over a unit. In logged games, a swing at someone who
  would be within 0.9 units by then hit nine times in ten, and one beyond
  1.2 units hit one time in five. Bots now swing when the target will be
  within 1.15 units, at about the same height (`meleelead`). Hits went from
  64% of swings to 80%. They swing less often, but kills rose a little.
- **Third-partying:** a new trait, `opportunist`, makes a bot prefer
  enemies who are busy fighting someone else and enemies with nearly no
  shields, from far off as well as near. Better bots do it more
  (`thirdparty`).
- **Two more new traits:** `flanker` makes a bot come round the side more
  often and by a longer way, from where the enemy isn't looking
  (`flanker`). `lurk` makes a camping bot wait somewhere few of the map's
  busy places can see but that still sees where people come from, and
  makes it likelier to wait round a corner for someone coming
  (`lurkspot`). Hit-and-run bots lean flanker and opportunist; lurkers
  lean lurk. A bot on its way to a perch or a lurking spot no longer
  drops it to chase someone out of sight; a gun lying near still takes it
  off.
- **Fighting up to the high ground:** a bot heading to a perch with a
  rifle or a pistol and its shields above 40% keeps going up through a
  close fight, shooting on the way, within 15 units of the spot.
- **What the enemy holds:** bots now note the enemy's gun at all but the
  lowest levels, and the better the bot, the more often it acts on it.
  Against a rocket launcher at arm's length they go in for the melee (the
  rocket would kill its own user), and from a few units off they back out
  of the blast. Against a sniper far away they close in when their own gun
  doesn't reach (`foegun`).
- **The game's rules:** in a rocket launchers game, bots keep 7 units
  apart and melee at arm's length. In a sniper game they keep their range
  and melee anyone who comes within 3 units. With no shields, a melee is a
  kill, so they go in from 3.5 units. When a suicide costs 10 seconds or
  more (Slayer Pro's is 15), they fire no rocket closer than 2.6 units.
- **Grenades off the walls:** when there's no clear lob to the target,
  better bots try throws at nine angles and six heights. Each throw is
  followed the way the game moves a frag (gravity, and the bounce off
  whatever it hits, by the grenade's own friction values), and the bot
  takes the one that ends within 1.5 units of the target after a bounce.
  Plasma grenades stick, so they aren't banked (`nadebank`). Of 11
  banked throws in test games, 5 went off within 1.5 units of where the bot
  meant and 6 within 2.2; the rest were 3 to 10 units out.
- **CTF:** while our flag is away and more than 15 units from our base,
  the team's keenest defender (on a side of four or more) stays at the
  base and the rest chase (`stayhome`). A bot that can see our flag's
  carrier calls out where the flag is going: left, right, mid, by our base
  or to their base (`flagcall`).
- **Game sense by level:** power weapon timing now starts at level 4,
  rough and late, and gets sharper up to level 8. Good bots take cover
  sooner, once their shields are gone and they're well behind on shields.
  Poor bots seldom think of cover (`senseramp`).
- **Health and grenades picked up:** a bot now tops up its health
  from a pack within 20 units when its body is below 85%, not only below
  50%, and better bots more readily. Every bot wants grenades when it has
  none or one, the better the bot the more (`pickups`).
- **Who to shoot first, by what they hold:** someone with a rocket
  launcher, a sniper rifle or a fuel rod gun comes before the others, and
  someone with nothing to shoot comes after; the one carrying the flag or
  the ball is never put off for it. In a game where everyone has the same
  gun, it makes no difference. Better bots mind it more (`foepriority`).
- **Out of a far sniper's sight** (off for now, `HALO_BOT_SNIPERCOVER=1`
  to try it): against a sniper more than 22 units
  off, a bot whose own gun doesn't reach that far goes behind cover if
  there is some near, and otherwise closes in (`snipercover`).
- **Jumps over railings:** the jump scan now looks past the foot of a
  railing on the far side of a drop for room to land (`pastrail`). Where
  the only thing in the way is up at head height, such as a bar across a
  gap in a railing, the jump is checked along its own arc (`arcclear`).
  On Longest the bots now take the jumps through the railing from the
  middle platform to the walkways, as the movement logs show people
  doing: 54 made, none failed, and those trips went from 12.6 s and
  11.8 s to 3.0 s and 2.7 s.
- **Checked across every game type:** slayer, team slayer, CTF, king,
  team king, oddball, team oddball, race and team race, against
  the build from two days before. Kills, scores and stuck counts per 1000
  ticks came out the same or better, except oddball's total time held,
  about a tenth less. That is expected: a bot carrying the ball must now
  keep it in hand (the flag rule above), so carriers fight with the ball
  and die more often. `HALO_BOT_LOWTURN=<throttle>` is a test hook for the
  throttle in a sharp turn from a crawl (0.5 and 0.6 as before); 0.85
  helped on one seed and hurt on another, so it isn't the default.
- **Bots swear when they're losing:** killed again while their side is
  well behind (or after three deaths in a row without a kill), a bot may
  say something like "damn it" or "this is bullshit" to everyone. The
  hotter its temper, the likelier. Like the other chat lines, it is held
  to the side's chat limits. `HALO_BOT_OFF=swear` turns it off, and
  `HALO_BOT_CHAT=0` turns off all bot chat.
- **The flag stays in hand:** a person can't put the flag (or the ball)
  away, but a bot's choice of weapon went past that rule, so a carrier that
  switched to its shotgun put the flag away. The flag then stayed hidden
  where that happened (the game counts it as dropped there), and the bot
  stood on its own base for the rest of the game, because a capture counts
  only for a flag in hand. Seen on Death Island: one bot spent 140 s like
  this. Now the bots keep it in hand too (`keepflag`).
- **A walk that goes over an edge:** a bot running along the top of the
  rock by Battle Creek's rocket launcher left the ground on its crest and
  came down the far side, five units lower, every time. When a bot leaves
  the ground on a walk (not a jump) and lands 1.5 or more lower, it avoids
  that walk for 30 s. If the same walk drops it again, the walk counts as
  failed for every bot. The creek-to-rocket tour leg went from 17.5 s to
  12.9 s on average (`walkfall`).
- **A better gun a few steps off is gone for:** the hunt for someone on
  the motion tracker overrode a bot's break for a better gun nearby, and the
  next tick the gun took over again. About a third of all grabs were made
  again within a second, and the bot stood between the two
  (`grabhold`).
- **The movement log on Linux** goes to the logs folder (it went into the
  data folder, one set for every copy of the game running).
- **Jumps like people's, found everywhere:** what the movement logs showed
  about how people jump, made rules the navigation finds jumps by on every
  map, not only where someone was seen to jump:
  - Ledges are looked out from at sixteen ways, not the grid's eight, for
    the long jumps across (a unit and more): a jump at a slant to the grid's
    ways was looked for only along the nearest of them, and found too long
    or not at all. Prisoner's jump across the upper floor, a person's in 1.3
    seconds, came out the navigation's own; a bot's tour across it went from
    16.7 seconds a leg to 1.7 (`slantscan`). Not from floor by a wall, nor for
    anything nearer than a unit.
  - Jumps up from 0.5 are found from as far as a unit off the ledge, not 0.6
    (a person's came down a unit and a half to nearly two across from where
    they left), and those, with any higher than the bots' own crouch jump if
    asked for (`HALO_BOT_HIGHRISE=0.97`: people reached 0.95, the bots 0.84),
    are taken the way people take them: at a run, facing the ledge, off the
    ground a unit and two fifths short of where the feet come down, tucked from
    the sixth tick and let down over the top (`highjump`). Beaver Creek's jump
    up onto the walkway by the blue base: 0.8 seconds a leg against 13.
  - On Beaver Creek the jumps up and across the navigation has went from 340
    and 1934 to 741 and 3491; in 15 games on five maps against the rules as
    they were, the captures and kills were no fewer (3.1 and 170 in ten
    minutes, against 2.4 and 165) and the ways given up no more.

- **The ways people take:** the bots now take the shortcuts people were
  seen to take that their navigation had no way for, and take them as the
  person did. `tools/bot_people_ways.py logs/move_routes.txt
  logs/move_jumps.txt` reads movement logs (`debug.move_log`) and writes
  `port/linux/game/bot_people_ways.c`: each jump or drop between two areas
  the navigation had no way between, that the person made in under three
  fifths of the navigation's time and half a second less, where the feet came
  down at the end of it (not a slide down a bank, nor one jump into another).
  For each it keeps where the feet left the ground and came down, the way
  and speed it was going, when the crouch went down and came up, and the
  person's time. These are for what the rules above do not find (a jump up
  onto a bank whose slope carries the feet higher). The navigation adds each as a way between the two areas at
  the person's time and a little (`bot_aas.c`; a map's navigation cache is
  made afresh when its ways change), and a bot takes it as the person did
  (`bot_move.c`): a run along the person's way, facing it, off the ground at
  the place where theirs left it, at their speed or back for a longer run if
  it is not, the crouch at their ticks, and on to where they came down. The
  first log, of one person on seven maps, gave 37. In tours between the two
  ends, one bot at a time: Prisoner's jump across the upper floor 2.9 s a
  leg against 16.7 by the navigation's own ways, Beaver Creek's jump up onto
  the walkway by the blue base 1.1 s against 18, and up onto the rocks 2.1 s
  against 7. More logs, more ways: run the tool with all of them. The
  second log (eight maps, 309 such moves) gave 72; for 36 of them the
  navigation's general rules for jumps (below) now find a way within two
  fifths of the person's time on their own (the navigation's times measured
  with `HALO_BOT_PAIRS`, the table's ways off), so the table keeps only the
  other 36. With it, of the 292 moves people made between areas with no
  way of the navigation's then, 49 are still more than half as long again
  by the navigation, against 58 with the first log's table and 70 with none
  (`peopleways`).
- **Crouch jumps let go over the top:** a bot's tucked jump up lets its legs
  down once its whole body is over the floor it jumps onto, not held to the
  landing; a crouched body in the air slows by about a unit a second every
  second (`tuckrelease`). Ledges from 0.45 up get a short tuck too, as a
  person does (`tucktap`). And a crouch jump costs a third of a second in the
  navigation's reckoning, not a second: a person's came down a fifth to a
  third slower than a run and were back at a run half a second on
  (`crouchcost`). A person tucks five to eight ticks after the jump; the bots
  jump from nearer the ledge, and tucked that late made fewer of the highest
  ledges, so theirs stays at the third (`HALO_BOT_TUCKLATE`: the fifth).
- **The route hunters hunt:** a strong flanker or interceptor counts going
  after someone at up to two and a half times as much, so it hunts rather
  than going for items or holding a place; the flanker by its planned way
  round from 8 units off (was 15), and on any trip, by the ways out of the
  sight of where its side knows they are; the interceptor to where they
  will be (`HALO_BOT_OFF=routehunt`: as before). Twelve games of each, on
  Damnation with six bots and Chill Out with ten: flankers hunt half their
  time (27% to 49% on Damnation) and die less there (2.6 a minute to 2.2),
  with as many kills; interceptors get more kills on Damnation (2.3 a minute
  to 2.7). Fights begun from the side or behind still could not be told
  from chance, and on Chill Out, a small map always in a fight, none of it.
- **Traits by their routes:** a flanker more than 15 units from whoever it
  hunts plans a way round, by up to twelve tries, each route's areas looked
  at for how much of them that one sees (in front of them, within 25 units,
  in their line of sight), the least seen taken, up to twice the length of
  the quickest (`HALO_BOT_OFF=flankroute`). adapts: a quickest way past
  where it died in the last two minutes is a reason for a way round, and
  the ways round are weighed by how near they pass those places
  (`HALO_BOT_OFF=adaptroute`). intercept, a new trait: to where they will
  be, by how they are going, up to three seconds ahead, not where they are
  (`HALO_BOT_OFF=intercept`). Tested, eight and twelve games, on Damnation
  with four and six bots and on Chill Out with ten: the flankers do plan
  their ways round more (two to three times as many), but they are a few
  fights in a game, and the fights begun from the side or behind, the
  kills and the fights begun could not be told from chance.
- **Three traits cut, four worked over, three tested again:** accuracy_luck,
  agility_luck and composure are the level's now, the same for every bot
  (`HALO_BOT_OFF=cutluck`: its own). flanker looks for its spot on a ring
  behind and beside them by which way they face, and goes there by the ways
  they can't see; vigilance breaks off a fight when a second one comes
  onto its tracker; adapts keeps further off where it keeps dying, and for
  up to a minute and a half; spawn_read takes whoever is only just back
  first. Eight games of each, level 8, with bait in team slayer on
  Damnation and Hang 'em High, focus in CTF on Blood Gulch and streaky in
  games twice as long: none of these could be told from chance in what was
  measured.
- **Traits made to tell:** after the test of every trait (twelve games of
  each), the ones that showed nothing were made stronger: greed (the
  greedy go for the power weapons and powerups, the rest much less),
  grenade_happy (throws three times as many as the least), vehicle_love
  (in a vehicle 13% of the time against 19%), the luck of its aim,
  reactions and feet (twice the spread), composure (a hit throws
  everyone's aim a little, the rattled most), survivor (off into cover as
  its shields go; a brawler never), opportunist, flanker (comes at them
  from where they aren't looking), vigilance, spawn_read (from further,
  for a longer wait), adapts (round the danger for a while after dying
  where it died) and streaky (bigger, shorter spells). The test's halves
  are now within each team (slots 0, 1, 4, 5 ... against 2, 3, 6, 7 ...).
  Eight games of each again, level 8: clear now, greed, reaction_luck,
  grenade_happy, vehicle_love, survivor (deaths 4.9 a minute against 4.5),
  and herd and sticks (nearer their side). Still nothing to be told from
  chance: accuracy_luck, agility_luck, composure, flanker, opportunist,
  streaky, vigilance, spawn_read, adapts, bait, focus.
- **Eight more traits, and a test of every trait:** four knacks, which the
  level sets (at level 10 every bot has all of each; below it the trait makes
  one bot of a level a little better at it than another): `timer` (there as
  the power weapons and powerups come back), `spawn_read` (after a kill, to
  where they will come back in: free-for-all too now), `vigilance` (in a
  fight, someone else closing in caught in a glance and turned on) and
  `adapts` (dying again where it died: that place kept off a while, and
  another side next time). And four ways of playing, at any level: `bait`
  (team games: shows itself and backs off onto a friend's gun), `survivor`
  (0 a brawler, to the last of its health .. 1 backs off as its shields
  go), `sneak` (how readily it creeps up at a crouch walk) and `streaky`
  (hot and cold spells, a level or so either way). Each with its
  `HALO_BOT_OFF=` name. The game recordings now have each bot's traits at
  the top, and two more columns, the buttons held and the grenades carried.
  `HALO_BOT_TRAIT="flanker=0/1"` pins a trait, low for the bots of even
  slots and high for the odd (`HALO_BOT_KNACK_RAW=1`: a knack by its trait
  alone, at any level), and `python tools/bot_traits.py --trait flanker
  logs/game_*.csv` compares the halves on 27 measures, with each difference
  against how much that measure varies from bot to bot. Every trait was
  tested so, four games of ten bots at level 8 for each (free-for-all on
  Chill Out, team traits in team slayer on Beaver Creek, vehicle_love on
  Blood Gulch, focus in CTF), against games with nothing pinned for how big
  a difference comes by chance. Clear: bait (fights more, dies more),
  timer (holds the power weapons' spots 3.6% of the time to 25%), focus,
  camping, lurk, aggression. Maybe: grenade_happy, sneak, sporting, temper,
  reaction_luck. Nothing that could be told from chance in what was
  measured: the rest, among them accuracy_luck, agility_luck, jumpiness,
  flanker, opportunist, greed, vehicle_love, wander, patience, survivor,
  streaky, vigilance, adapts and spawn_read.
- **Rockets: on the move, and out of the way:** from about level 7 to 10,
  in a fight where it or its enemy has a rocket launcher, a bot strafes
  flat out, holds each side longer, always strafes rather than walking at
  them, and jumps as its own rocket goes (so that the reply hits the ground
  under it) and now and then besides (`HALO_BOT_OFF=rocketmove`). And it
  jumps more of the rockets coming at it: from further off, and the ones
  that would only have grazed it (`HALO_BOT_OFF=rocketdodge`). Sixteen bots
  on Carousel and Wizard with rockets, level 10: in the air for 50% and 40%
  of their fights (41% and 32% before), and on Carousel 9% fewer deaths a
  minute (Wizard's the same). How fast they move in a fight did not change,
  about 1.5 units a second: a sidestep is slower than a run, and a person
  going nearly flat out (2.2) is mostly running at a slant.
- **A new random seed every game:** the host drew a game's random seed once,
  when it began hosting, and every game after played from it: the same
  spawns and the same first moves each time (on Longest two bots met and
  meleed at the start of every game). Now each game gets a new one, sent in
  the settings every machine copies when the game starts. `debug.random_seed`
  still gives the same games every time.
- **Their flag first, when they've got to it:** in capture the flag, a bot
  within 10 units of the other side's flag lying there (at their base or
  dropped) goes for it before anyone off to one side, doesn't break off for a
  better gun lying near, and doesn't stop to lie in wait for someone coming.
  On Chill Out they had gone right up to the flag in the red base and then
  taken the sniper rifle there or crouched behind the wall for the one
  coming. Four- and eight-bot games there, skill 10: the time an attacker
  spent by a flag it hadn't taken went from 19 to 14-16 seconds a minute,
  and the flag was taken 15-20% more often (`HALO_BOT_OFF=flagfirst`: as it
  was).
- **Every game recorded:** `debug.record_games = true` in config.toml (or
  `HALO_RECORD_GAMES=1`) writes each multiplayer game to a file of its own in
  the logs folder, `game_<date>_<time>_<map>_<game type>.csv`: every player in
  it, bots and people, five times a second (where they are, how fast, which
  way they face and aim, in the air or not, the vehicle and seat, health,
  shields, the gun, kills and deaths), and for a bot its goal (`enemy`,
  `item`, `vehicle`, `roam`, `hold`, with `+perch` or `+lurk`), the way it is
  on that is no walk (`jump`, `drop`, `gap`, `ladder`, `teleport`) and who
  it is fighting (an item gone for is named, `item:rocket launcher`). The top lines name the build (its commit), the map, the
  game type and the bot settings. About 3 MB for ten minutes with eight
  players. `python tools/game_recording.py logs/game_*.csv` sums each one
  up: how far the bots and the people went each 5 seconds alive, how much
  of the time they stood still, jumps a minute, the time spent fighting,
  kills and deaths a minute, and the bots' goals. Two games begun in the same second on the same map get `_2`, `_3` after
  the name. A game that felt good and
  one that felt bad can then be told apart in numbers, and a build tested
  against them.
- **What the bots learn kept or not:** `bots.learn` (`HALO_BOT_LEARN`),
  false by default. The bots find out within a game which jumps, gaps and
  drops they keep failing at and how long each really takes; with it true,
  that is kept from game to game in `navcache\<map>_<bsp>.aasfail` in the
  save folder, as before. False, every game begins from what the code
  knows, the same on every machine and every build, so that two builds are
  compared fairly; the files are left as they are. (What was kept was
  little: a few dozen ways a map, and lost each time the navigation's
  version changed.)
- **A log of how a person moves:** `debug.move_log = true` in config.toml
  (or `HALO_MOVE_LOG=1`) writes this copy's own players' movement down, for
  teaching the bots to move as people do; the bots' navigation is built for
  the map while it is on, bots or none, so its areas can be named.
  - `logs/move_log.csv`, a line a tick: the feet (or the vehicle and seat),
    the velocity and speed across the ground, the way faced, looked and gone
    (and the strafe between them), the stick and every button, how far
    crouched, in the air and for how long, the floor's slope, how far down
    the floor is under the feet, the floor half a unit to two units ahead,
    how far off the walls ahead are at the knee and the chest, the
    navigation's area, health, shield, the gun and its zoom.
  - `logs/move_jumps.txt`, a line a jump: where and how fast it left, the
    ledge ahead (how far, how high), when crouch went down and came up and
    how long the body was crouched in the air, how high the feet went and
    what the crouch lifted, how close the feet passed over the ledge's top,
    where it came down and on what slope, the speeds (landing, slowest in the
    air, half a second and a second on), and the areas it left and came down
    in, whether the navigation has a way between them, and its time against
    the jump's.
  - The ticks also have the nearest enemy (how far, which way against the
    way faced, whether in sight, how fast it goes, its shields and health),
    the damage taken that tick, and, riding, the vehicle's heading, its
    speed along and across its nose (the slide) and how upright it is.
  - `logs/move_fights.txt`, a line a fight on foot (an enemy in sight
    within 35 units, till none has been for a second and a half): how long,
    how far off, how it moved (turns from one way across the line to the
    other a second; the share of time going at them, away, across, still;
    jumps and crouches a second), the trigger's presses a second, damage
    taken and dealt to the first enemy, the gun, and how it ended.
  - `logs/move_drives.txt`, a line each time at a vehicle's wheel: the
    vehicle, from and to, how long and far, the mean and top speed, the
    share of the time flat out, sliding and in the air, and whether it
    turned over.
  - `logs/move_routes.txt`: each move between areas the navigation has no
    way for (a jump, a fall or a walk, with the navigation's time by the ways
    it has), each teleport, and every three seconds on foot the distance
    gone against the navigation's time for it.

  Every map is logged, each line naming it, and the files are added to each
  time the game starts (delete them to begin again). Where the logs folder
  cannot be written, the files go in the folder the game was started in.
  (`HALO_MOVE_LOG_PLAYER=n`: the player of that index as well, a bot's, for
  testing.)
- **More jumps on every map:** `HALO_BOT_JUMPSCAN` lists, for a map, the
  places where a jump would save a long way round and the nav mesh has
  none. It checks pairs of areas up to three units apart and up to a unit
  higher, with nothing in the way, where a running jump with the legs
  tucked could make it. The scan, and tracing the nav builder at each
  spot (`HALO_BOT_LEDGEWHY=x,y,z,r` now also logs `gapwhy` lines: why a
  floor across from an edge is no gap to it), turned up three rules that
  left good jumps out:
  - A gap needed its run-up straight behind the edge. On a ledge narrower
    than a run is long, a person runs along it and turns into the jump.
    The run-up can now be at a slant, up to a third of a right angle
    either way, and the mover uses the same slant (`slantrun`; for
    example Chill Out's half-unit walkway by the blue ramp).
  - Across a dip whose floor is more than a step down, a level gap was
    refused when the far side was too high to climb out to from the dip;
    only gaps up were allowed (`gaplevel`; for example Beaver Creek's
    walkway over the step by the west base, 1.5 units, thirteen seconds
    the long way).
  - Ledges and gap landings 0.76 to 0.84 up, which a crouch jump makes
    about three times in four, were left out. They are in now, at a
    second's extra cost in route planning, so they are taken only where
    they save time (`crouchjump`; for example Beaver Creek, from the
    slope by the west base onto the walkway, 0.78 up, eleven seconds the
    long way).

  With all of these, Beaver Creek has 340 jumps up and 1934 gaps against
  290 and 1561, Blood Gulch 583 and 6206 against 468 and 5124, Damnation
  51 and 806 against 24 and 749, and the jumps and gaps more than 0.5 up
  on each map are two to three times as many. On tours between the flag
  bases of six maps (12 games each way), legs given up fell from 1.4 to
  0.25 a game, with fewer stalls, falls and bumps, at the same pace. The
  nav cache version is bumped; caches are rebuilt once
  (`HALO_BAKE_NAVIGATION=new` rebakes a data folder's).
- **Jumps taken quicker at the higher levels:** the pause to line up a jump
  that is come to at an angle is shorter the better the bot, down to a
  quarter of it at the top level (`quickjump`).
- **Stranded on foot:** a bot on foot that has been within two units of
  one spot for 15 seconds, its goal still a way off, gives the goal up as
  if there were no way there and goes for something else. On Coldsnap, a
  bot that drove off the ravine's edge stood at its foot for the rest of
  the game (`footstrand`).
- **Getting out when giving up a drive:** a driver with no way across
  country, or with no way to drive to its goal, held the exit button down
  every tick, and the game takes no press from a held button. It now
  presses and lets go, as the other ways out do. On Coldsnap a bot sat in
  a Warthog in the blue base for nine minutes; with this, the blue team
  took the red flag 26 times in a 47-minute game, against none before
  (`giveuppress`).
- **A way begun over and over:** a jump, drop or gap whose move had begun,
  then begun again within a second and a half of being left, keeps the
  time it had already had, and so runs out of time and is given up. On
  Sidewinder a drop off the red base's upper floor, a rail in the way, was
  begun again every second or so as the bot jostled between two little
  areas at its edge; it never ran out of time, and an attacker stood there
  for most of a game (`reachcarry`).
- **Off the nav areas on a very large map:** a bot on foot with no areas
  near it, the way to its goal over an edge, looks round for a way with
  ground under it, and after five seconds with none goes over the edge; and
  after three seconds off the areas it looks for them up to 24 units off,
  not 8. On Coldsnap a bot that got out of a stuck Warthog on a shelf with
  no areas within 16 units stood there for the rest of the game
  (`offscan`).
- **Warthogs jammed together:** across country, a vehicle that has been
  within 6 units of one spot for ten seconds, not waiting and not just
  started, counts as held up even when it keeps moving a little. Three
  Warthogs bound across Coldsnap jammed against a rock in the middle,
  each going back and forth enough never to count as stuck, and stood
  there 80 seconds and more (`jostle`).
- **Tried for captures and left off:** two CTF changes did not make more
  captures over 24 games on eight maps (three seeds each), so they are
  off but for a switch to try them.
  - A lone attacker waiting near the enemy base for company: 1.2 captures
    in ten minutes against 1.6 (`HALO_BOT_PUSH`).
  - Clearing a guard by the flag before taking it: 1.5 against 1.75
    (`HALO_BOT_CLEARFIRST`).
- **Drivers look further:** across country (Blood Gulch, the open maps)
  the point steered at is up to 21 units or 2.6 seconds ahead at speed,
  from 18 and 2.2. On the vehicle mesh the route is looked along over
  eight corners, not two. When the point ahead can't be seen straight
  through the vehicle's areas, a nearer one is tried before falling back
  to the next corner. In the driving benchmark over three seeds on Blood
  Gulch, 58 legs were driven against 40 before, at the same speed. Looking
  much further (26 to 30 units) was worse: fewer legs done and more
  reversing, so it was left out (`farsight`: as before).
- **Turning a vehicle over:** an empty vehicle on its side or roof is gone
  to beside it on the ground, not at a door up on it, so bots no longer
  jump up on it. When the game offers to turn it over, the bot presses the
  button from where it stands (`flipnear`).
- **CTF: more escorts:** up to four bots escort the flag carrier on bigger
  teams (one for three or fewer, two for four, three for up to six). Others
  nearby go with the carrier more readily than before (`escorts`: up to
  three, as before).
- **Flag juggling (level 7 and up):** a carrier on open ground, with no
  enemy known within 15 units, drops the flag ahead on the run, keeps
  running, and takes it up again when it settles. The top levels jump first
  and let go near the top of the jump. Each bot measures its own juggles
  against its running speed with the flag. After three juggles it stops
  unless they have been quicker, and tries again now and then. The stock CE
  flag does not slow its carrier: on flat ground a juggle measured about 1.6
  units a second against about 1.7 running, so on stock maps bots try it a
  few times and then mostly keep hold. It pays on a map whose flag slows
  its carrier (`juggle`, `jugglejump`, `jugglecheck`: off, no jump,
  regardless of speed).
- **A grenade to bring a power item closer (level 7 and up):** when a bot is
  going for a power weapon or a powerup 8 to 35 units off, holds a grenade,
  and the walk is three seconds or more, it works out where a blast just
  beyond the item would throw it. The prediction follows the game's own
  rules (damage.c, items.c): the push away from the blast toward the
  item's middle, tipped up, scaled by the blast's push and the item's
  acceleration scale, then the item's fall a tick at a time until it hits
  the ground. Of nine places behind the item, it picks the one where the
  throw, the flight, the fuse, the item's flight and the walk to where it
  lands beat walking there by a second or more. The landing spot must be
  walkable, and nobody on its own side (itself included) may be in the
  blast. It stands while the grenade goes off. How far each kind of
  grenade rolls past where it was thrown to is learned from the bots' own
  throws (about a unit to a unit and a half). The bot stands until the
  grenade has gone off, then goes to where the item came down. If a blast
  right by an item leaves it where it was, that item is not tried again
  on that map. In test games a rocket launcher came down 1.9 units from
  where it was predicted to land, and a shotgun went on about 7 units
  past (items slide after they land, which the prediction leaves out).
  Bots seldom have a grenade at the moment they go for a power item, so
  this is occasional (`nadeitem`; `HALO_BOT_NADEGIVE` gives grenades, for
  testing).
- **The aim swings past on a big turn:** turning a long way onto someone
  (a new target, or one who has jumped across the view), the aim goes past
  them in the way of the turn and settles back, as a hand flicking the
  stick does: a few degrees at the bottom level on a quarter turn, about
  one at the top. Before, the aim eased in and stopped dead on them every
  time (`overshoot`).
- **Lost in a hard strafe:** someone crossing the line of sight faster
  than about a third of a radian a second is harder to keep on; the aim
  falls behind the way they go, by how much faster than that they cross
  it, the more the lower the level and the less accurate the bot's nature,
  hardly at all at the top. In test games bots of every level tracked a
  strafing player close in as well as a standing one (`strafeloss`).
- **The noob combo:** when a bot's overcharged plasma pistol shot has just
  taken someone's shields and it has a pistol or another precision gun on
  its back, it switches at once at the top levels, after a moment's look
  lower down and not at all at level 3 and under, and goes for the head
  for three seconds. Before, the switch waited on its per-tick chance and
  aimed at the body (`noobcombo`).
- **A reload in the quiet:** from about level 4, with nobody in sight,
  heard or on the tracker for one and a half to two seconds and the
  magazine under 45% (level 4) to 60% (the top), the bot reloads, so as to
  meet the next fight full. Never in a fight: that stays for an empty
  magazine (`safereload`).
- **Peeking from cover:** a bot that has gone to cover from someone still
  alive and out of sight now steps out to the edge it came in from when
  its shields are some way back, shoots for a second or so, and steps back
  in when its shields drop, its time is up or they are not there, a few
  times, with timings drawn at random and its nature in them (no beat to
  time a shot by). Before, once out of sight there it walked straight back
  out into the open. Someone right on it ends it (`peek`).
- **The aim held where they went:** someone gone out of sight, a bot from
  about level 3 holds its aim where they would be by now if that can be
  seen, and otherwise on where they went out of sight, at the height of
  their eyes; walking, it keeps the aim there up to well off the way it
  walks for the first two and a half seconds. Before, it looked along
  their way through the wall at body height, and mostly down its own path
  (`preaim`).
- **Camping crouched:** a bot lying in wait for someone coming its way
  now waits crouched at its spot instead of standing. Every few seconds
  it crouch-walks a step or two to another place still out of their
  sight. The better bots also crouch-walk out for a look round the corner
  when they have lost track of who they are waiting for, then step back.
  Crouch-walking is slow, which in Halo CE keeps it off the other side's
  motion tracker. It stands up to fight when it springs the ambush, is
  shot at, or a grenade comes. Snipers, lurkers and the patient or
  camping kind holding a spot decide once per spot whether to keep low
  there, the better the bot the likelier, and stay crouched while nobody
  is near or they are sniping at someone far off who isn't shooting
  back. Standing waits had been chosen because a bot crouched stock-still
  looked like a bot gone wrong. Crouched, shifting about and peeking, it
  looks like someone camping on purpose. Once down, a bot stays down for
  at least a second or two, and once up, up for most of a second, so it
  doesn't bob up and down. In a 90-second Chill Out test the median
  crouch in wait lasted 54 ticks, and most short ones ended because the
  ambush was sprung or the bot was shot at (`crouchcamp`; `standup`
  still covers the old standing wait's own crouch).
- **Sneaking up at a crouch walk:** a bot on foot with someone 2.5 to 14
  units off on its motion tracker, or heard, who has not seen it (a wall
  between them, or their back turned once the creep has begun) creeps
  the last stretch at a crouch walk to get the first shot. It stands to
  fight the moment they are in sight. It does this only when it is not
  shot at, has its shields up and has nobody in its sights, and never
  while carrying a flag, on its way to the game's objective, going for a
  gun or a vehicle, or in the first seconds after spawning. Bots from
  about level 4 up do it, the patient and lurkers most and rushers
  least. The choice is made once per enemy, and a creep lasts a few
  seconds at most. While creeping, the bot is not taken for stuck at
  crouch-walk speed. Early tests had bots creeping to the guns at the
  start of a game, and standing for every drop down Chill Out's steps,
  and both were fixed (`sneak`).
- **Breaking off a lost fight in team games:** free-for-all already had
  a good player's retreat (`BOT_G_DISENGAGE`) and a few seconds out of
  sight after a costly kill (`BOT_G_RESET`). Team games only had the
  cover taken when a bot was nearly dead, and once round the corner it
  went straight back with its shields still down. Now, in a team game,
  a bot whose shields are gone, whose health is under 85%, which is
  behind in the trade and being hit, with nobody of its side fighting
  within 9 units and no flag in hand, breaks line of sight. It waits
  there crouched, watching where the enemy would come from, until its
  shields are mostly back (4 to 9 seconds at most), or goes to a health
  pack near by when its body is hurt, then goes back in. It doesn't do
  this when the enemy is nearly dead too. After a kill that cost it its
  shields, it also spends a few seconds out of sight before the next
  fight. Bots from about level 3 do it, and all of the time from level
  7 or 8. The bolder ones do it less (`teamreset`).
- **Watching where a killed enemy will respawn (level 5 and up, team
  games):** when someone on the other side dies, bots rate the starting
  places for them the way the game does when it respawns them
  (`game_engine_get_starting_location_rating`, without the game's dice
  roll), again each second while the player is dead. A guess counts only
  when most of the rating is about one place. In a Chill Out test, 59 of
  62 such guesses were within 9 units of where the player came back. An
  armed bot in good health 8 to 45 units off, with the respawn due
  within 6 seconds, may go to a spot 8 to 20 units from that place that
  can see it, and watch it until the player is back. The better and
  bolder the bot, the likelier. A hurt bot avoids it instead: goals
  within 10 units of a respawn due within 4 seconds are worth a quarter
  as much. The game won't respawn anyone within 5 units of an enemy, so
  the watching spot is kept further off than that. In a 2-minute Chill
  Out test, 33 bots went to watch a spawn, and 9 had the player in their
  sights as they came back (`spawnwatch`).
- **Callouts to the team:** the bots say short things to their own side
  in the text chat, as a person would: the flag taken, dropped or back
  ("they have our flag", "got it, cover me", "their flag's down mid"), one
  of the other side seen with a sniper rifle, rockets, a shotgun or a fuel
  rod, a power weapon or powerup coming back in 10 or 15 seconds (only from
  a bot good enough to keep the times), a call for help when outnumbered
  with nobody of its own near, and now and then a word after a kill or a
  death ("he's low!" when whoever did it is nearly done). The line is said
  under the bot's name, as its player's (`chat_bot_say` in chat.c, from no
  machine), to its team alone in a game of teams, so a person on the other
  side never sees it; a rare boast after a kill goes to everyone. A place
  is put to a line only when it is sure: in capture the flag, near either
  base ("at our base", "at their base") or about halfway between ("mid").
  It is kept to a few lines a minute a side, a few seconds apart, each bot
  with a while of its own between lines (shorter the more of a team player
  or a show-off it is), the same sort of thing not said again soon and the
  same line not for two minutes. In a 24-minute Blood Gulch capture the
  flag game, each side said two to four lines a minute. What is said is in
  the bot log, heard or not. Bots said nothing before, so a person playing
  with them had no idea what their side knew (`callouts`;
  `HALO_BOT_CHAT=0` turns the bots' chat off).
- **Driver and gunner together:** a Warthog driver with someone of its
  side on the gun goes round its target side-on, at the range the gun is
  good at, from a place the gun has a clear line from: a few places round
  the target either way are tried every fifth of a second and the first
  with nothing in the way is kept. Before, it went round at a fixed
  distance whether a rock or a ridge was between the gun and the target
  or not. The better the driver, the further out it keeps and the more
  places it tries; the lowest levels drive as before (`gunnerline`).
- **Running people down on purpose:** with nobody on the gun a Warthog
  already ran its target down. Now one with a gunner aboard also, now and
  then, runs over someone on foot who is close, out in the open and on
  the same level, for a second or two, aimed where they will be; the
  better and bolder the driver, the likelier (`splatter`).
- **A moment's distraction:** a bot of the lower levels with nobody to
  fight now and then glances for a moment at something that does not
  matter (a vehicle going by, a grenade or rocket in the air, one of its
  own side, or nothing at all), sometimes stopping where it stands, and
  is slower to notice someone new while it does and for a second after.
  The lower the level, the more often and the longer; from level 8 up,
  never. Never in a fight, hit, at the wheel or with the flag. People
  who are not much good at the game do this, and the bottom levels were
  too steadily watchful (`distract`).
- **Chasing a kill too far:** a bot that lost sight of someone hurt and
  running away, with a grudge against them or on a run of kills, now and
  then keeps after them for several seconds more than is sensible, off
  the objective and into their side of the map. Weighed once each time
  someone gets away; likelier at the lower levels, seldom at the top, and
  in capture the flag, king of the hill and oddball the less the more the
  bot minds the objective; never with the flag or the ball in hand. It is
  a mistake people make, and the bots never made it (`overchase`).

In 13-minute test games, bots now drive to the other base and go for its
flag; before, nobody went for either flag. No game has had a capture yet:
the one who took the flag stayed within 55 units of its base.

### Vehicles back at their bases on Custom Edition maps

When the gametype's vehicle respawn time is its first choice (none), a
Custom Edition map now acts as Halo PC's maps are made for. A destroyed
vehicle comes back where the map put it after 30 seconds, and one left
empty away from there comes back after 2 minutes. Before, with none, on
Hugeass every wreck stayed a wreck and every vehicle stayed wherever it was
left, so the bases were bare within minutes; in a 12-minute test game 20
vehicles came back now. Another respawn time on the gametype works as it
did, and Xbox maps keep the Xbox game's way: vehicles stay where they are
left. `HALO_VEHICLE_RESPAWN_XBOX=1` gives Custom Edition maps the Xbox way
too.

Halo's vehicles have no health to lose and are never destroyed, and neither
are Hugeass's planes, Pelicans and Ghosts (a crash leaves one on its back,
not a wreck). So an empty vehicle on its side or its roof, wherever it is,
counts as a wreck and comes back after the wreck's time. In a 15-minute
Hugeass game, 6 came back that way after 30 seconds and 27 left empty came
back after 2 minutes.

### More vehicles

With `game.vehicle_multiplier` set to 2, 3 or 4, the host makes that
number of each vehicle of the map. For Hugeass with three of each vehicle,
put these lines in the `[game]` section of `config.toml`:

```
vehicle_multiplier = 3
vehicle_multiplier_maps = "hugeass"
```

- Half a second into the game, the host makes the other vehicles. It puts
  each one next to a vehicle of the map: to its sides, behind it or in
  front of it, up to 3 widths or 3 lengths away. The place must have level
  ground at about the same height (1.2 world units or less higher or
  lower), nothing of the map between it and the vehicle of the map,
  nothing of the map around it or 1.2 world units above it, and no other
  vehicle. If no place is free, the host does not make that vehicle, and
  `debug.txt` has the number.
- The clients get these vehicles from the host, as they get each vehicle
  that the host makes.
- When the game type has a time for vehicles to come back, these vehicles
  come back to their places also.
- These vehicles have no names. A script of the map that moves a vehicle
  by its name (a gate of Coldsnap) does not move them.

On Hugeass the map has 36 vehicles, and with the setting 3 the host made
all 72 others. In a test game of 7 minutes of capture the flag with 11
bots, 12 jets, 6 Pelicans and 3 Longswords were flown.

### The characters of the bots

Each bot has a character for the full game. The bots do not keep it from
one game to the next.

- **A way to fight.** A duelist stays at the range of its weapon and
  strafes. A rusher goes close. A lurker stays a little farther away, holds
  a place, and does not follow an enemy that it lost. A hit-and-run bot
  goes to cover when its shields are low and comes back when they are full.
- **A habit.** One of: it crouches while it strafes, it jumps while it
  shoots, it goes in for a melee hit when the shields of the enemy are
  down, it throws a grenade first, or it moves back while it shoots when it
  is hit.
- **A grudge.** A bot remembers the players that killed it. It prefers
  such a player as a target and goes to find a player that killed it two
  times or more.
- **Its run.** After some kills without a death, a bot becomes more
  aggressive and taunts more. After some deaths without a kill, it becomes
  more reckless or more careful, as its temper is.
- **Its places.** A bot has 2 or 3 places on the map. It goes back to them
  and stays there for a time.
- **The trigger.** Some bots hold the trigger and shoot when the aim is
  near the target. Others wait for the aim and shoot in short bursts.
- **Melee.** Some bots go in for a melee hit when the back of an enemy is
  to them.
- **Vengeance** (team games). When an enemy kills a teammate near a bot,
  the bot can go after that enemy for 5 to 13 seconds.
- **Composure.** A hit moves the aim of some bots more than that of others.
- **Loyalty.** A bot keeps its favourite weapon longer, and goes farther to
  get it.
- **Sportsmanship.** A sporting bot does not prefer an enemy who is busy
  with another player, and it gives a player who came back to life 2
  seconds. Other bots take each kill that they can get.
- **Play.** Some bots turn around and jump after a kill, or crouch at a
  teammate when they have nothing to do.
- **Camping.** How long a bot stays in one place.
- **The herd** (team games). Some bots follow the nearest teammate. Others
  seldom do.

In a game with an objective (capture the flag, king of the hill, oddball,
race), the objective comes before the character. The flag, the hill, the
ball and the checkpoint are worth almost the same to each bot. The grudge,
the vengeance, the places and the herd count for about one third of their
value in a slayer game, and a bot stays at one of its places for a shorter
time. A bot that goes to the objective or carries it does not taunt, does
not turn around after a kill, and does not go to cover as a hit-and-run
bot does. The character still decides how the bot fights on the way.

With `HALO_BOT_LOG=1`, the log has one line for each bot with its
character.

### Bots that look for people, the motion tracker, the top level

- **Quiet time.** The longer a bot sees nobody (no enemy seen, heard, on
  its motion tracker, or shooting at it), the more it goes to find
  someone: from 8 seconds of quiet (4 in a game of 6 players or fewer) to
  30 seconds (15), when finding someone is its main goal. With more than
  half of that, it goes to the nearest dot on its motion tracker first,
  else the nearest enemy, and it looks again every 4 seconds; a bot that
  usually hangs back, or has a poor weapon, goes after a dot too.
  Not in capture the flag, King of the Hill, Oddball or Race, where the
  objective is what to find. `HALO_BOT_OFF=seek` turns this off. (In
  test games of bots only, the number of kills did not change: the bots
  already went to find each other.)
- **The motion tracker.** A bot keeps every dot on its motion tracker in
  mind for 4 seconds (8 at most), not only the nearest, and tells its team
  where they are. It does not turn to look at a dot that is more than 14
  world units away while it goes somewhere: it knows they are there.
  Hurt, with three or more dots near it, it breaks off the fight.
  `HALO_BOT_OFF=radar` turns this off.
- **The top level.** From skill 8 the traits that make mistakes are drawn
  toward a master's, and at 10 they are a master's: no detours on a whim,
  no jumps at nothing outside a fight, steady when hit, bursts where they
  are best, and the objective first. The traits that give a bot its
  character (how bold, how patient, its weapon, its love of vehicles)
  stay. Its movement changes direction at once instead of over a few
  ticks.
- **Grenades up and down.** To a place more than 1.5 world units above or
  below, a bot throws the high way first, which comes down on the place
  and stays there; the low way comes in flat and bounced and rolled on
  past the target, or over an edge. In test games on Chill Out, Hang 'Em
  High, Prisoner and Damnation, grenades thrown down landed within 3 world
  units of the place 80% of the time instead of 68%, and grenades thrown
  up 57% of the time instead of 27%.
- **Teleporters.** A teleporter (a one-way one too) is a way for the bots
  when its pad is near floor that they walk on, also when the pad stands
  on a housing (Death Island's, Icefields', Danger Canyon's were not used
  before). Bake the navigation again (`AAS_CACHE_VERSION` 33 does this by
  itself).
- **Out of reach in a vehicle.** A driver whose enemy is somewhere that no
  vehicle goes (up on rocks, over the water) drives as near them as it can
  and shoots from there if its vehicle has a gun; with no gun, or still
  nowhere after a few seconds, it gets out and goes after them on foot.
  It no longer stands still below them.
- **Team King of the Hill.** The hill comes before anything: a bot on the
  hill stays on it and fights from it, and a bot off the hill goes back.
  When the hill is the team's (players of the team on it, none of the
  other team) and others hold it, a bot can guard just outside it, on the
  side of the nearest enemy. A better weapon a few steps away (6 world
  units or less, near the hill) is taken first. `HALO_BOT_OFF=hill`
  turns this off.
  In 15 games of team King of the Hill (Blood Gulch, Hang 'Em High, Chill
  Out, Damnation, Battle Creek; 8 bots), a team held the hill alone (and
  scored) 67% of the time instead of 55%.

### Crouching, ramps, gaps, the way to the flag, the road ahead

- **Crouching.** A bot crouches in cover, in a jump (the legs tucked up to
  clear a ledge, and only while it is in the air), and as its character
  has it (a duck in a fight, now and then). It no longer crouches where it
  lies in wait, and the tuck of a jump no longer goes on after it lands:
  bots crouch-walked off from a short hop for half a second, and crouched
  where they waited for someone, which looked like a bot gone wrong.
  `HALO_BOT_OFF=standup` puts both back.
- **Up a ramp.** On its way somewhere, straight on up a slope (or at a run
  a step or two from the foot of one) with room over its head and the
  floor going on, and nobody about, a bot hops, as players do. `HALO_BOT_OFF=hop` turns this
  off. (In test games on Chill Out, Wizard, Hang 'Em High and Damnation
  the hops were no quicker: the bots already ran up the ramps at their
  full speed, about 2 world units a second along the slope, and a body in
  the air does not speed up.)
- **Gaps at a run.** A bot of skill 7 or more that comes to a gap already
  running at it, in line with the jump, jumps it from the run instead of
  going back for a run-up.
- **The way to the flag.** A bot on its way to the flag, the hill or the
  ball takes the quickest way most of the time, and a way round by one side
  now and then (the patient more often), instead of nearly always. On
  Wizard, the bots went round the sides to the flag; the quickest way from
  one flag platform to the other is across the middle, by the gaps onto the
  ring round the pillar and off it. In test games on Wizard the bots
  captured a flag 0.58 times a minute instead of 0.47, and in 40 games of
  capture the flag (Wizard, Battle Creek, Hang 'Em High, Blood Gulch, Chill
  Out; skill 10) with this on for one team, that team captured 0.4 more
  flags a game. `HALO_BOT_OFF=direct` puts the way it was back.
- **In for the blow.** A bot that has made up its mind to go in for a melee
  goes in; with a rocket launcher it used to go in and then back off from
  the same one, in turn, every few ticks. `HALO_BOT_OFF=steady`.
- **Water.** The vehicles' navigation (by the areas and across country)
  leaves out floor under water deeper than about 0.8 world units, where
  the game gives a vehicle no drive. (Bake the navigation again:
  `AAS_CACHE_VERSION` 34 and the country's cache version 9 do this.)
- **Driving: the road ahead.** A driver steers at a point further on along
  its way the faster it goes (up to 14 world units by the vehicle areas,
  and 18 world units or 2.2 seconds across country, from 14 or 1.6
  seconds), so that it cuts the corners and turns early and gently instead
  of at each corner as it comes to it. `HALO_BOT_OFF=lookahead` turns this
  off.
  In 21 test games on Death Island, Blood Gulch, Sidewinder, Icefields,
  Timberland and Danger Canyon, the vehicles were on their side 0.24% less
  of the driving time (0.75% before); the speed, the kills and the
  deaths in vehicles did not change by more than chance.

### Driving and flying: measured, and what changed

**The driving benchmark.** `HALO_BOT_DRIVEBENCH=<kind>` (`any`, `ground`,
`air`, or part of a vehicle's tag name: `warthog`, `ghost`, `banshee`...)
turns a game into a test of the driving. Every bot leaves everyone alone,
walks to the nearest free vehicle of that kind and gets in, and drives legs
between places at least 40 world units apart (the places of
`HALO_BOT_TOUR=x,y,z;x,y,z;...`, or the map's own places: the same ones
for the same bot in every build). The log has a `drivetest` line for each
leg: its length, its time, how often the vehicle stood (half a unit a
second or less, for a second or more), how long it stood in all, how long
it went backwards, and how it was driven (1 far across country, 2 by the
ground, 3 by the vehicle areas, 4 flown). A leg ends `in`, `given up`
(after 90 seconds, or a second for each 2 units of it), `out` (the driver
got out) or `no way` (no route from where it is). `tools/bot_drivetest.py`
adds the lines up per game and per vehicle.

**On the ground.**

- **The speed for the bends ahead.** A driver going across country works
  out from the way ahead how sharp each bend of it is (the radius of each
  six-unit stretch) and the speed it can take each one at, and brakes for
  the first one it would be too fast for. Before, it took how far the whole
  way ahead swung in all, so a long gentle curve slowed it as much as one
  sharp corner.
- **The grip.** Each vehicle learns how well it holds the ground from its
  own turns: round a turn at speed with its nose where it is going, a
  little more grip; with its tail out, a good deal less. The bend speeds go
  with it (from 0.8 of what they were, on ice, to 1.8, a Ghost or dirt).
  They were tuned for a Warthog on snow everywhere.
- **Round in three.** With its way behind it, standing, and no room before
  it to go round by a loop, a driver backs round with its wheels turned
  away from the way, then drives on.
- **Fewer stops for riders.** A driver with nobody of its own side on foot
  near it, or on the way to it, drives off at once. The longest waits for
  riders are 5 seconds and 3 seconds on the way (7 and 5 before).
- **In a fight, by vehicle.** A Warthog with nobody on its gun runs people
  down where they will be when it gets there and goes on past them for the
  next turn at them; one with a gunner keeps out at the distance the gun is
  good at, never on top of them; a tank backs off from someone close; a
  Ghost goes past and round, never standing.
- **Vehicles that do not get out of where they stand** (the Tachikomas'
  bays at the ends of Hugeass): each time one is given up where it was
  given up before, the bots leave it be twice as long, up to most of ten
  minutes.
- **The same vehicle again.** A bot that gets back into the vehicle it
  just left drives (or flies) it afresh. It used to carry on the old
  "held up" count, so a pilot got straight out of the jet it had landed.
- `HALO_BOT_OFF=grip` puts back the bend speeds, the grip and the loop
  round; `riders`, the waits; `vfight`, the fighting.
- **Measured** with the benchmark (one game of each, 200 seconds at three
  times the speed, eight bots, the same build with
  `HALO_BOT_OFF=grip,riders,vfight,airsearch,airahead,airpull,evade` and
  without; Blood Gulch, Sidewinder, Death Island, Danger Canyon, Icefields,
  Hugeass): the mean speed over the ground did not change (1.38 world units
  a second of progress, against 1.36), the time stood still came down from
  4.1 seconds a leg to 2.6, and more legs ended with the driver out of the
  vehicle (67 of 286, against 52 of 274: perhaps chance). The vehicles are
  slow: about 2 world units a second over a leg, on maps where a Warthog
  does 8 on a straight. The way across country and the corners still cost
  the most; this is not solved.

**In the air.**

- **More route searches.** The pilots' ways round the high ground are
  searched three a tick instead of one, so a pilot waits less for its turn
  while it flies straight at the hill in front of it (`HALO_BOT_OFF=airsearch`).
- **The ground further ahead.** A craft keeps the height for three seconds
  of the way ahead instead of two, and past the turn it is steering for,
  along the next leg of its way (`airahead`).
- **Out of a dive** while there is still the height to pull out in, by how
  fast it comes down and how fast it goes, for every craft
  (`airpull`).
- **Out of the way of a rocket.** A rocket or a fuel rod coming at a craft:
  across its line and down (up, when it is low), whatever it was about.
  Hit on its way somewhere, it weaves (`evade`). (A Banshee of Halo PC has
  no boost to use for it.)
- **A flag carrier does not take a craft that cannot get off** from where
  it stands: a jet facing the wall of its bay, or one under a roof that
  cannot rise on its jets out from under it. On Hugeass a carrier got into
  a jet facing its bay's wall, held the throttle open for six seconds,
  and got out again.
- Measured as the driving was, the flying is as it was (6.35 world units a
  second over a leg, against 6.31: nobody shoots in the benchmark, so it
  does not try the dodging).
- `HALO_BOT_STATS` has the flying in it: `air_seconds` (at the controls),
  `air_up` and `air_pressed` (percent of that time up, and held where it
  is against something), `air_kills`, `air_deaths`, `air_landings`,
  `air_dropoffs`, `air_bumps` (flown into something), `air_stuck` (out of a
  craft that was held up), and `air_trips` with `air_trip_seconds` (the
  mean time from taking a craft to arriving).

**On foot, the top level.** At skill 10 (the top of the scale, as
`master`) a bot runs where it is going and looks where it runs. Its look
about on the way is a short glance to a corner, about half as far round as
before, less often, and never a turn right round with somewhere to be; a
noise or someone gone out of sight pulls its look half as far off the way
it runs. Lower skills look about as before. At skill 10 it also flicks
round faster: 12.5 radians a second instead of 8. `HALO_BOT_OFF=purpose`.
In 40 team games at skill 10 (Hang 'Em High, Battle Creek, Damnation,
Chill Out, Prisoner) with this on for one team, that team scored 4.1
more a game (± 2.2). In test games on Chill Out the bots of skill 10 ran
with their look more than 0.7 radians off the way they ran 24% of the
time, from 45%.

**More for the vehicles.**

- **Each vehicle's own handling.** The speed limits for turning, the
  steering limit, and the braking that a driver plans with (for corners and
  for something in the way) were the Warthog's for every vehicle. Now they
  scale with the top speed in the vehicle's tag, against the Warthog's tag
  (about 8: the tag holds the throttle's speed, not the speed on the
  ground). A Tachikoma (16.5) takes its turns faster, and a slow vehicle
  slower. The log has each vehicle's values once.
  `HALO_BOT_OFF=handling` gives every vehicle the Warthog's.
- **The driving by the areas only under a roof.** A driver held up
  repeatedly on the ground changed to the areas for 12 seconds, everywhere.
  Now it does so only under a roof (something solid within 8 units above it:
  a building, a tunnel). In the open, the ground's own way out is used.
  `HALO_BOT_OFF=inside`.
- **Round something by a clear way, not braking for it.** A driver that
  steers round a tree or a rock by a way that is clear now brakes for that
  way, not for the thing it is going round. The way round is measured again
  each tick. `HALO_BOT_OFF=swerve`.
- **Getting clear ends when it is clear.** After it is held up, a driver
  backs or turns away for two seconds. Now it stops after about half a
  second if it is 3 units from where it was held and the way it goes is
  open. `HALO_BOT_OFF=clearsoon`.
- **Dead ends where a vehicle stands.** A ground vehicle that stands empty
  is checked once for a way out over the ground to where the map's other
  ground vehicles stand. It checks the ground's ways and then, under a
  roof, the areas. A vehicle with no way out is left alone where it stands
  (the log has `bays:`). A vehicle that strands twice at the place where it
  stood when first seen is a dead end too. Those places go in
  `<map>_<bsp>.bays` beside the map's navigation (one line each: the tag
  and the place), so later games know them. A baked `.bays` file is read
  first. On Hugeass, the check found the two Kagotank bays at the ends.
  `HALO_BOT_OFF=bays`.
- **Pilots share their ways.** A way that one pilot found is used for ten
  seconds by any pilot that sets off from near there to the same place
  with no more room needed. There are only a few searches each tick, and
  two craft that left the same pad waited a second each for the same
  search. `HALO_BOT_OFF=airshare`.
- **A hold before a Pelican or a Longsword lands.** A large craft slows all
  the way in and hangs steady over the place for most of a second before it
  goes down. Before, it came down still sliding, and landed at an angle
  across the place or past it. `HALO_BOT_OFF=airhold`.
- **Kills and deaths in vehicles.** `HALO_BOT_STATS` already had
  `vehicle_kills`, `vehicle_deaths`, `air_kills` and `air_deaths`.
- `HALO_BOT_DRIVELIMIT=1` writes to the log, every 900 driving ticks, which
  step of the driving lowered the throttle on each tick: the way (corners,
  narrow places), the place near, things in the way, a wall, the handling,
  held up, getting clear, a run-up, backing. It also gives how many of those
  ticks the speed was under 2.5.

Measured with the driving benchmark (`HALO_BOT_DRIVEBENCH`, 200 seconds a
map on Blood Gulch, Sidewinder, Death Island, Danger Canyon, Ice Fields and
Hugeass), against the same build with all of these off: the ground
vehicles made 3.22 world units a second toward their places, from
2.24, and 3.00 over a finished leg, from 2.35. The
flying is the same as before (10.9, from 11.2 over a leg). The share of
driving ticks slowed by things in the way went from 9.1% to 7.6%. A first
version ended the getting clear too early, after the short getting clear
that a wall starts. Vehicles on Ice Fields then stood for up to 90
seconds, swerving with the throttle shut. That is fixed.

### What the test levels found

The bots were run on the test levels (`tools/bot_levels/test.py`) with this
build and with a build from before the free-for-all and vehicle work, with
nobody shot at (`HALO_BOT_PEACE=1`: no targets, and no weapons, power item
timing, hunting or fights heard as goals; the level test plays its games so
unless `--fights` is given). What was wrong, and what changed:

- **Jumps onto a ledge came down on its corner.** Of the places to jump up
  or drop between two areas, the first that stood was kept, and along a
  straight ledge, where they all cost the same, the first was the end of
  the edge. A bot jumped onto a block at its corner, and the next jump began
  at the next corner, with a fall on two sides. Now the places a body's
  width or more in from the ends come first. On the climbing tower, deaths
  went from 26 to 1, and the samples with a bot at the top from 1 to 1458
  (the older build had 528). `HALO_BOT_OFF=ledgeends`.
- **No running jump up over a dip.** A gap whose landing is higher than the
  takeoff was not a way when the floor under the gap is only a hop down: the
  bot was to drop and jump up instead. When the landing is higher than a
  jump from that floor, that way does not exist, and the blocks of a chain
  of running jumps were reached from nowhere. Now the jump over the gap is
  a way then. On the jump spiral, the tour went from 21 legs (50 given up)
  to 649 (none given up). `HALO_BOT_OFF=gapup`.
- **Back and forth into a sliver of an area.** On the ramp up to the flag of
  Hang 'Em High at 32.7, -16.5, a bot strayed into a narrow area beside its
  way, whose way on is back into the area it left. From that one, the way
  went on into the sliver again. Now, for a second and a half after it
  leaves an area, a bot whose way goes back there plans from that area, as
  if still in it. The bot's stalls on the way between the flags fell from
  55 to 26 samples. With others close by, though, it is only done in a
  sliver of an area (about a body across): in a crowd, a bot pushed off its
  way was pushed back into the bots that pushed it, and the four bots on the
  ramps stood for half as long again. `HALO_BOT_OFF=sticky`.
- **Each to a side of its own, round someone in the way.** Two bots meeting
  in a doorway each drew a side to step to, and half the time stepped the
  same way and met again. Now a bot steps to the right round anyone on foot,
  as the other one does too. `HALO_BOT_OFF=keepright`.
- **Off the top of a ladder onto a landing in no area.** Some ladders (on
  Boarding Action) come up onto a little shelf that is under no area. A bot
  stood on the landing, was not counted as off the ladder, went back down,
  and climbed again until it ran out of time. Now standing on the landing
  of a ladder or a jump up counts, whatever area is under the feet. On
  Boarding Action that ladder went from 0 climbs made and 6 failed to 8
  made, and the trips between the flags from 40 (6 given up) to 54 (none).
  `HALO_BOT_OFF=ladderland`.
- **The feet on a lip, the middle over the floor below.** A body stands on
  what its edge is over, and its middle can be past the edge of a ledge. The
  area under the middle was then the floor below, so the bot "made" the drop
  to it as it stood, and was sent along the floor below from the lip, for
  seconds (the way out of the blue base of Battle Creek). For a bot on the
  ground, its area is now the floor at its feet. On Battle Creek, one bot
  between the flags went from 1.34 times the time the navigation reckons
  to 1.11. `HALO_BOT_OFF=onlip`. The floor at the feet is only taken when its
  area has a way out: the top of the sniper rifle's rack on Prisoner's
  upper floor is an area with none, and a bot that got up onto it stood
  there for the rest of the game.
- **Walking back for the run at a gap.** A bot was sent to where a gap is
  jumped from, came up beside the line of the jump, slowed to stop there,
  and walked back a unit at half pace for its run. Coming to a gap from
  the side, a bot now goes to where the run begins instead, and runs from
  there (for one gap at a time, for three seconds at most, and not with
  others close by or near where the run begins). On Wizard, whose ways
  round the middle go over the corner gaps cornerwise, one bot between the
  flags went from 1.20 times the reckoned time to 1.04. With four bots on
  six stock maps the legs made were about the same (551 to 544), and with
  eight bots on the jump spiral a few fewer (1,789 to 1,696 over three
  seeds): crowded, the bots in each other's way decide it more than the
  run-up does. `HALO_BOT_OFF=lineup`.
- **Two jumping the same gap at each other.** A bot waited at a gap for
  anyone jumping it the same way, not the other way, and two met in the
  air over the middle of the gap across Prisoner's upper floor and both
  fell to the floor below. Now it waits for those too.
  `HALO_BOT_OFF=gapcross`.
- **The way round to the flag was always the shortest.** In capture the flag,
  the ways round to the enemy's flag were scored by length alone, and the
  bots took the same one every time. Going to the hill (not scored as an
  objective) they took any of them. Now any way round within the detour
  allowed is about as likely as any other (`HALO_BOT_OFF=routemix`). A
  carrier still goes home the quickest way.
- **Going to find someone, to where they were.** A bot hunting someone went
  to where they stood when it set off, for up to half a minute on a big map.
  Now the goal follows them as they move, and the trip (its way, its lane,
  its way round) is kept. `HALO_BOT_OFF=follow`.
- **Areas with a way in and none out.** The navigation made a few areas on
  most maps that a bot could get into and not out of: a ledge one or two
  cells wide over a drop (four on Danger Canyon, one each on Blood Gulch,
  Boarding Action, Damnation and Sidewinder), too narrow to start a drop
  from, and too narrow to stand on. These are now given up when the
  navigation is built, with the ways into them (`HALO_BOT_OFF=sinks`). Items
  and places attach only to an area with a way out, and a bot standing in an
  area with none moves to the nearest that has one, as it does off the areas
  (`HALO_BOT_OFF=escape`). That was the Prisoner rack again: the sniper
  rifle was tied to the area on top of its rack. `tools/navaudit.py` reads a
  navigation dump (`HALO_BOT_NAVDUMP`) and counts these, with the floor
  nothing reaches, the strips and the odd links. It found none left on 12 of
  the 14 stock maps; the two left (Blood Gulch, Chill Out) are wider, and
  nothing is sent into them. Floor it found that nothing reaches (the ends of
  Carousel's ramps, strips by Longest's ramps, the top of Battle Creek's
  base) is behind a wall a body cannot jump, or out of a jump's reach.
- **Strips.** Areas are rectangles, and floor that ends at an angle or in a
  curve is left as a staircase of strips one cell wide: three areas in four
  on Wizard, half or more on most maps. Joining them into convex areas is
  there to test (`HALO_BOT_STRIPS=1`) and is off. Joined everywhere, they cut
  Wizard from 1,506 areas to 607, and one bot made 4% more trips, but four
  bots walked off the edge of Prisoner's upper floor by the stairs again and
  again (a straight walk across a joined area runs along the drop), and trips
  there fell from 85 to 68. Kept away from drops, few strips are joined (most
  are along drops), and on the jump test levels the bots still made a tenth
  fewer trips, with the times reckoned between places several times too
  long, which is not understood yet. Two areas' shared edge is now one
  doorway however it runs (`HALO_BOT_OFF=portals`); with rectangles it makes
  no difference.
- **What it came to** (the build as it is, strips not joined): one bot over
  eight stock maps, 204 trips between the flags against 201, with 22% less
  standing still (130 samples against 167); the jump spiral and the climb
  with eight bots, 1,199 against 1,198 over two seeds. With four bots, the
  maps this touches (Danger Canyon, Blood Gulch, Sidewinder and the rest)
  measured within the noise of one seed against another. The navigation
  cache's version is 39: each map's navigation is built again once.
- **Vehicles, tried and left out.** Feelers ahead of a vehicle (rays at a
  wheel's height across its width, steering to the clearest way near the one
  wanted, braking with no way round), and looking further along the route
  (to 22 units by the areas, from 14; at least 24 across country, from 18).
  The driving benchmark on Danger Canyon and Death Island is noisy (one build
  made 31 legs with one seed and 69 with the next), and over six runs each
  neither came out ahead: the further look cut corners through trees and
  boulders (42 bumps against 29 with both on), and the feelers alone were
  ahead with two seeds and behind with two more (601 legs and 22 bumps
  against 673 and 19). Most bumps were into boulders and trees that are
  scenery; the navigation already leaves where they stand out.
- **The levels:** the jump gaps level's ramps out of the pit ran the wrong
  way, and the zigzag's jumps up of 0.5 were at the limit of a running jump
  (they are 0.45 at most now). The levels whose legs are longer than the
  test's minute (the big mazes, the loop on foot) give up most of their legs
  in both builds.

### Measuring how the bots move

`HALO_BOT_TRAJ=1` writes a line for every bot on foot every tick (where it
is, how fast it goes, where it faces, where its route means it to go, and
what part of the route it is on). `tools/bot_motion.py` turns a game's log
into figures, over the ticks a bot means to go somewhere and is not
fighting:

- **pace**: its speed over a full run (more is better);
- **held**: the share of that time it all but stands;
- **swerve**, **swerve95**: how fast the way it goes turns (mean, and the
  worst twentieth);
- **zigzag**: times a minute the way it goes swings back on itself (more
  than 135 degrees inside half a second), not counting turning round at the
  place it was sent to;
- **dither**: how fast the way the route means it to go turns;
- **facing**: how far off the way it goes it faces;
- **falls**: falls of more than 1.5 units that no drop, jump or gap of the
  route's began (an hour);
- **bumps**: times a minute two bots stand within half a unit of each other;
- **legs**, **leg_s**: tour legs made, and their mean seconds.

`tools/bot_motion_ab.py` plays the same games (the same maps and seeds) with
two builds, or one build with something switched off by `HALO_BOT_OFF`,
and gives for each figure the mean difference per game with a 95% interval
(bootstrap over the games). One seed against another moves most of these
by more than any one change does (a bot's tour of the jump spiral made 401
legs with one seed and 480 with the next, in the same build), so a change
is judged on the same games only, and on the interval. With
`HALO_BOT_PEACE` (nobody shot at), bots now also lie in wait for nobody:
on a tour they stood behind corners for a dozen seconds at a time for
someone they were never going to shoot.

What it found, and what was done:

- **Off a ledge, walked on to where the drop was meant to land.** A drop
  is gone off wherever the bot comes to the edge, and it landed in an area
  beside the one the way was worked out for; the drop was not done until it
  stood in that one, so it walked on to it below and then back the way it
  had come (on Wizard, off the ring toward the teleporter, every time). A
  drop now counts as made once the bot stands on floor about as high as it
  was to land on, in any area but the one it left
  (`HALO_BOT_OFF=droplanded`). Four bots, eight stock maps, four seeds each
  (32 games, the same with and without; measured with gaps counted the same
  way, which is now left out): zigzags 2.23 to 1.89 a minute (-15%, 95%
  interval -0.73 to -0.02), legs' seconds 19.40 to 19.17 (-1.2%, -0.50 to
  -0.004), and bodies in each other a little more often (+10%).
- **Room given at a doorway's end that is no corner.** A way through two
  areas' shared edge was kept a body's width in from each end, as from a
  wall's corner; where the edge runs on into more floor, that bent the way
  out round nothing, and a bot walking along the join of two areas turned
  aside at every join (half a second at walking pace at the head of the
  ramp by Battle Creek's blue base). Now only an end with no floor of the
  areas past it is given room (`HALO_BOT_OFF=openends`). Four bots, five maps,
  three seeds (14 games): bodies in each other 0.95 to 0.67 a minute (-30%,
  -0.59 to -0.04); trips +1.8% (not more than the noise).
- With one bot (eight maps, two seeds, 16 games) neither change moves any
  figure by more than the noise: they are about crowds. On the jump spiral,
  with eight bots, the legs made over three seeds were 1,320 against 1,381
  without them, one seed up and two down, inside the spread one seed and the
  next give.
- Where the pace goes: of the time a bot means to go somewhere (four bots,
  the stock maps), it runs flat out 58% of it, and loses most of what it
  loses inside a gap, a drop, a jump or a ladder (0.107 of its pace there,
  against 0.044 running, 0.009 turning and 0.013 held up). Drops take most:
  0.8 to 0.9 s each more than the navigation reckons, of which the walk to
  the edge (a drop is begun a unit and a half from it) is about two thirds.

### Strafing by level, the guns on vehicles, and bots that go their own way

**Strafing.** How well a bot strafes now rises evenly from level 1 to
level 10 (before, it stopped getting better at level 8). At level 10: across
the line of fire at a full run, each side held from half a second to a
second (now and then longer, now and then a feint the other way for a fifth
of a second), mostly the other way each time, the other way at once when
hit, and a jump only at speed, never from the middle of a turn. At level 1:
long runs one way, often no strafe at all (walking at them), a jump
whenever. `HALO_BOT_OFF=strafeq` puts back the old strafing.

A body here takes about half a second to turn a run round, so holds much
shorter than that only make a bot rock on the spot: tried, the sideways
speed fell and it was no harder to hit.

To test: `HALO_BOT_SKILL_T1=N` gives side 1 its own level,
`HALO_BOT_HOLDFIRE_T1=1` stops side 1 shooting and logs side 0's firing time
and side 1's health lost (`dodgetest`), and `HALO_BOT_STRAFE_OLD_T1=1` (or
`_T0`) gives only that side the old strafing. Two things were measured over side 1's
fighting time, from `HALO_BOT_TRAJ`. The first is a person's aim: where the
bot was 0.27 s ago, carried on the way it was going. The second is how often
the bot was within 0.12 units of that aim, sideways. On Prisoner, side 1 was
in reach of that aim this share of the time:

| Side 1 | Level 1 | Level 10 |
|---|---|---|
| Before | 0.67 | 0.56 |
| Now | 0.73 | 0.56 |

So the levels are now further apart, and level 10 is as hard to hit as
before. Against bot shooters the deaths a minute hardly change either way,
because a bot's aim follows where the target is each tick.

**Aiming while strafing.** With the new strafing, bots did less damage per
second of firing. In the test, side 0 shot at level 10 and side 1 held its
fire; over 6 games, side 0 did 0.65 damage per second of firing with the new
strafing and 0.72 with the old (`HALO_BOT_STRAFE_OLD_T0=1`). The aim was
falling behind the bot's own sidestep. It aimed from where its eye was, not
where it would be when the shot left, and its hand eased onto the target
each tick without keeping up with how fast the line to the target turns.
That line turns from the bot's own movement as well as the target's. A bot
now aims from where its eye will be a tick on, and turns with the line, at
0.6 to 1 of its turn rate by skill level, with the easing on top. In the
same 6 games side 0 did 0.71 a second and killed 13.3 a minute (12.7
before). `HALO_BOT_OFF=aimff` turns it off.

**A level's aim, and each bot its own.** A bot's aim error used to be drawn
only on first sight (and on being hit), and it shrank every tick. At level
1 it went from about 6 degrees to a quarter of a degree within a second.
After that a level 1 bot aimed as a level 10 one did, leading its target
just as well. That is why easy bots still lasered. Every bot of a level
also had the same aim, reactions, sidestep and aggression, so a game of
them fought as one. Now:

- **Wander:** the aim drifts about where it means to be and never settles.
  It is about 4 degrees at level 1, 2 at level 5, half a degree at level 8
  and a tenth of one at level 10, changing over half a second or so
  (`HALO_BOT_OFF=wander`).
- **Leading:** the poorer the level, the less a bot leads a moving target:
  55% of the way at level 1, all of it at 10 (`lead`).
- **A turn about:** when the target turns about, a bot goes on leading the
  way it was going for a reaction's worth: half a second at level 1, a
  tenth at level 10 (`reread`).
- **Each its own:** a bot's aim and reactions are up to a fifth better or
  worse than its level's, its sidestep and aggression a little either way,
  from the luck it draws. That luck was drawn before and never used
  (`spread`).
- **Character is the same at every level:** the level sets how well a bot
  aims, reacts, turns and moves, not who it is. Its aggression is drawn for
  each bot (0.25 to 0.7, the range levels 1 to 10 used to give every bot
  alike), and nothing pulls its composure, discipline, focus, whims or
  jumps toward a master's at the top levels any more. Before, those were
  pulled from level 8 up and were the same for every bot at 10
  (`HALO_BOT_OFF=traitlevel` puts that back).

The test: bots at a level shooting at bots of level 5 that do not shoot
back, Prisoner and Chill Out, 2 seeds each.

| Level | Kills a minute, before | Kills a minute, now | Damage a second of firing under 8 units, before | Now |
|---|---|---|---|---|
| 1 | 11.4 | 10.4 | 1.25 | 0.83 |
| 5 | 12.8 | 11.4 | 1.13 | 1.11 |
| 10 | 13.5 | 13.2 | 0.91 | 0.79 |

The kills a minute change less than the damage does, because in this test
they are held up mostly by the targets respawning and coming back.
`HALO_BOT_HOLDFIRE_T1` now also logs the firing and the damage by range
(`dodgerange`).

**Traits that show more.** A bot's traits are drawn further from the
middle of their ranges, so fewer bots are middling at everything. The weaker
effects are about half as strong again: grudges, sporting, herding,
showing off, vengefulness, teabagging, loyalty to a gun, camping, temper and
swagger, whims, composure, melee range and trigger discipline. Each life
also swings a bot's greed, patience, daring, jumping, love of vehicles and
focus by up to 0.2 either way, not 0.15. In 6 test games (Chill Out
free-for-all, Prisoner team slayer, Blood Gulch CTF, at level 7) there were
24 teabags against 12, and a few more ambushes and runs for cover; the
kills came out the same. `HALO_BOT_OFF=traitshow` puts them back as they
were.

**Quicker on the way, more ways round, and jumps up.**

- **Fewer hops on the way:** with nobody about, a bot hops on the flat a
  tenth as often as before. A hop on the flat is short of a run, and the
  bots on their way were in the air a sixth of the time. On tours of Blood
  Gulch, Prisoner, Wizard and Chill Out (8 bots, 2 seeds each), their pace
  went up 0.9% and falls they did not mean went down 28%; the tour legs'
  times stayed the same (`HALO_BOT_OFF=quick`).
- **More ways round:** an ordinary trip now takes another way more often,
  the longer the trip and the more people in the game (up to four trips in
  five, at most a quarter longer). Of the places it could go by, it picks
  one with fewer people near it and fewer other bots going that way. In
  free-for-alls of 15 bots on Blood Gulch and Sidewinder (2 seeds each), the
  5-unit squares of the map the bots were in went from 172 to 199 a game,
  and the share of the time a bot had another within 10 units from 55% to
  49% (`HALO_BOT_OFF=fill`).
- **Ways round that are ways of their own:** a way round was a place off to
  one side and the quickest way to it and on from it. The quickest ways
  funnel through the same doors, corridors and ramps, so most places made
  the quickest route with a bend in it. Now each place tried is judged by
  its route, the areas it goes through. A route that runs with the quickest
  for more than 85% of its way is no way round. (Running with means
  through the same areas or ones within 4 units of them: the areas are
  many to a corridor.) Of the others, the less of the quickest a route
  shares, and the less busy its 6-unit squares have been with the routes
  every bot has lately taken, the likelier. 8 places are tried, and a way
  round may be up to 35% longer. In free-for-alls of 15 bots on Blood
  Gulch, Sidewinder and Danger Canyon, a way round now shares 46% of the
  quickest route on average, and 4 in 10 share under 40%. But the bots were
  not spread over more of the map for it: the squares they were in stayed
  the same (182 a game against 190 on Sidewinder and Danger Canyon). In a
  free-for-all, where a bot goes is decided by what it goes for (someone to
  fight, a gun) far more than by the way it takes. The busy squares were
  also tried as a cost on every route, and that put the bots in fewer
  squares (182 against 198), so that was not kept
  (`HALO_BOT_OFF=routes`: the ways round as they were).
- **Crouch jumps up ledges:** these were already in. The route's jumps
  tuck the legs up for any ledge over 0.55 units, and the navigation counts
  on a ledge up to 0.76. On the jump test maps every ledge up to 0.8 was
  made, and none of 0.9 or more, whenever the tuck started (from takeoff, the
  third tick, or the eighth: `HALO_BOT_TUCKFROM`, counted down from 30, to
  try).

**Guns on vehicles.** A bot on the gun of a vehicle (the warthog's chaingun)
holds the trigger down while it is on target, instead of firing in bursts.
The rocket warthog's gun (a vehicle named with `rwarthog` or `rocket`, or a
gun that fires rockets) is aimed as a rocket launcher is: it leads the
target and aims at the feet. On Ice Fields and Danger Canyon (4 games each
way) bots killed 5.0 players from vehicles each 10 minutes instead of 3.75;
that many games is too few to be sure. `HALO_BOT_OFF=turret` puts it back.

**Each bot its own way.** On open floor a bot on foot sways slowly off the
straight line to the next corner, and each bot has its own sway: up to
about 15 degrees, once every 3 to 7 seconds. Each also has its own pace, up
to 4% under a full run. Both fade out in the last 2 units before a corner,
and stop where the floor to the side is not open. With eight bots on the
same tours (Blood Gulch, Prisoner, Wizard, two seeds each), the spread of
the lines that different bots take through the same spot going the same
way (`spread`) went from 0.200 to 0.209 units. Pace went 0.4% lower and
nothing else changed beyond chance. A wider sway (20 degrees) went off
edges more and was dropped. `HALO_BOT_OFF=meander` turns it off.

### How the bots find their way, and what they cost

A bot finds its way with a search that starts at its goal. The search goes
only as far as the bot is from the goal. If a bot farther away asks for the
same goal, the search continues from that point. The result is the same as
that of a search of the full map.

The bots do their heavy work in small parts, so that one tick is not much
longer than the others:

- Each team has a map of the places where its bots saw enemies, and its
  routes go around those places. The game makes this map a part in each
  tick, and each team has a new one every 2 seconds.
- A bot that looks for a way around (a flank, another way into a base)
  tries one place in each tick.
- A bot that selects a thing to get asks for the way to a thing only when
  that thing can be the best one. It selects the same thing.
- The bots start a maximum of 3 new searches in one tick for the things
  that they only compare. After that, a thing that has no search has its
  straight-line distance in that tick, and its search in a subsequent tick.
  A bot that walks to a place always gets its route in the same tick.
- A place in a part of the map that has no connection to the part of the bot
  (a part of a very large map, a ledge that nothing goes to) has no route.
  The game knows this without a search.
- In a game with 12 players or more, a bot looks at all the players every
  second tick (every third tick with 24 players or more). In the other
  ticks it looks only at its target.
- A bot far from a target that moves keeps its route until the target has
  moved a fifth of the distance between them (4 world units at most).

`HALO_GAME_SPEED=<n>` runs a test game at n times its speed (the game
does more ticks for each frame; each tick is the same as at the usual
speed). A game with only bots runs 6 to 9 times as fast on one processor
core, and a game on a very large map about 2 times.

`HALO_BOT_PROFILE=1` writes the time that the parts of the bots use to the
log every 5 seconds, with the longest tick, and a line for each bot that
used 2 ms or more in one tick. `HALO_BOT_ROUTE_CHECK=1` compares each
result with a search of the full map. The code is in `game/bots.c` (what a
bot does), `game/bot_move.c` (how it moves), and `game/bot_nav.c` and
`game/bot_aas.c` (the navigation data).

### The flag carrier, escorts and wingmen

In a game of capture the flag:

- A bot with the flag of the other team gets into a vehicle of its team that
  is near (30 world units or less), next to the driver, when home is 40 world
  units away or more. It uses only a seat where the map lets it keep the
  flag. If the map lets it keep the flag at the wheel (a jet on some maps),
  it drives a vehicle that nobody has. It gets out near its own flag, or
  when the vehicle stops for 3 seconds before it is home.
- A bot that drives near a team member with the flag (30 world units or
  less) goes to them, waits for them to get in, and then drives home.
- The attackers that are nearest to a team member with the flag go with
  them: one bot for a team of 3 players or fewer, two bots for 6 or fewer,
  three bots for more. One goes ahead on the way home, one goes behind
  (between the carrier and the players who chase them), and one goes at the
  side. If the carrier is in a vehicle, they get in it if it has a seat. If
  the carrier dies, an escort that is near takes the flag. The defenders
  stay with their flag.
- A person of the team who goes forward (closer to the other base than
  one and a half times the distance to their own base) on foot, without
  the flag, gets a wingman: the nearest attacking bot (45 world units or
  less) goes with them, a few steps behind and to the side.

In all the team games, a bot drives a vehicle of its team that has nobody
at the wheel and a person in another seat (the gun, or next to the driver):
from 80 world units or less, before it does other things (but not before a
fight, and not a defender in capture the flag). A person who drives gets a
gunner first, as before.

`HALO_BOT_STAND_IN=<n>` is for tests: the other bots treat the bots in the
first n places of the game as persons. Thus a game with only bots shows
what the bots do for persons.

### What the bots know of someone out of sight

A bot that has lost sight of someone it was fighting, while they are still
on its motion tracker or it hears them, knows where they are as a tracker's
dot tells it: about there (within a third of the distance), a little more
than once a second, and not which way they are going. It knew where they were
to the inch every tick, and its look followed them along behind the wall.
Where it expects them to come out is where they were last seen, carried on
for at most a second of how they were going. The tracker's other dots are
looked at as seldom, as roughly, and not at their exact height.
`HALO_BOT_OFF=fair` puts back the way it was.

`HALO_BOT_SIGHTCHECK=1` measures it: each tick a bot has someone in its
sights, whether the map is between them by a stricter test than its own
(back faces as well), and the share of the time with nobody in sight that
it looks straight at someone moving behind a wall. In test games on Hang 'Em
High and Chill Out at skill 10, no bot saw through the map (0 of some 15,000
ticks); it looked straight at someone moving behind a wall 16.9% of the time
it had nobody in sight, from 18.2% (most of that is the place it lost them,
where they still are).

### Everyone for themselves: the free-for-all

In a game without teams, a bot of skill 4 and up (fully at 10) plays some
habits of a good free-for-all player. Each habit has a name, and
`HALO_BOT_OFF2=<names>` turns it off for all bots (`all` turns off all of
them). `HALO_BOT_OFF2_T0` and `_T1` turn it off for one team.
`HALO_BOT_OFF2_EVEN` and `_ODD` turn it off for the bots in the even or the
odd player slots. This compares half the bots of a game with the other half.

- `third`: a target with its shields down (from any player) or busy with
  someone else is taken first. This adds to the bot's earlier preference
  for a busy target.
- `focus`: the target nearest to death comes before the nearest target.
  While the bot sees its target, it changes to a new one only for a real
  threat (near, with its gun on the bot).
- `leader`: the player who leads alone is a more likely target. A bot that
  leads plays carefully: it hunts less, does not go to fights it hears, and
  values items and its own places more.
- `reset`: after a kill, with its shields under three quarters, the bot
  goes to cover near it for up to 5 seconds until its shields are full. The
  cover is out of sight of the nearest enemy, and no more enemies see it
  than see where the bot stands.
- `spots`: each map keeps a count for each part of it. A kill from a place
  adds one, and a death there takes one off. The count lasts until the map
  changes, so it carries over from one game on a map to the next. Every 30
  seconds, a bot replaces its worst place (bot_goal_haunts) with one where
  the count is good. A place with a good count is worth more to go to and
  to hold.
- `spawnwise`: with no shields, the bot does not start a fight with a player
  who spawned less than 4 seconds ago with full shields. If one comes at it
  first, it goes to cover.
- `crowd`: a grenade into a fight. The bot looks for players further from
  its target than before, and two players who shoot at each other count as
  a fight.
- `range`: each gun at the range where it wins. The shotgun and the
  flamethrower go in close. A gun with a scope keeps its own range, whatever
  the bot's aggression. The assault rifle stays close and melees a target
  whose shields are gone.
- `disengage`: a fight that the bot is losing (no shields, its health going,
  the enemy in much better shape) makes it go for health further off, up
  to 30 units.
- `combo`: the bot throws a grenade at a near enemy (5 to 9 units) with some
  shield left, then melees when the shields are gone.
- `sounds`: with full shields and health, a fight the bot hears is worth
  more (to take the winner). Hurt, the bot does not go to it.
- `behind`: the bot looks behind after a kill, and every few seconds while
  it stands still. It does not do this while it moves to a place.
- `routes`: hurt, the bot takes the ways that enemies watch least (the
  danger map that the flag carrier uses).
- `style`: each bot has a free-for-all style for the match. The `roamer`
  hunts and explores. The `controller` takes weapons and knows when they
  come back. The `camper` holds a good place. The `opportunist` goes to the
  fights of other players. The debug panel shows the style.
- `powertime`: the time when power weapons and powerups come back (as
  before) counts for more.

`HALO_BOT_STATS` gives these figures for each half of the bots in a game
without teams: `e0_` for the even slots and `e1_` for the odd slots. The
figures are `kills`, `deaths`, `suicides`, `score`, `trades` (deaths within
2 seconds of a kill by the bot) and `unseen` (deaths to a player the bot had
not seen in the 3 seconds before). There is also `contact`: the mean time in
seconds from a spawn to the first enemy in sight.

Measured with all the habits on for half the bots and off for the other
half, 60 games of slayer at skill 10 (5 minutes each, 8 bots: Chill Out,
Hang 'Em High, Prisoner, Damnation, Battle Creek, Wizard), both ways
round: the half with them scored 1.1 (± 1.0) more a game. That is not more
than chance. In groups of habits (24 games each, the score of the half
with them less that of the half without): the targeting habits (`third`,
`focus`, `leader`, `spawnwise`) +1.0 ± 2.4; `reset`, `spots`, `sounds`,
`style`, `powertime` +0.9 ± 2.2; `crowd`, `range`, `disengage`, `combo`
+0.3 ± 2.3 (1.0 fewer deaths ± 1.1); `behind` +2.7 ± 2.5; `routes`
+0.9 ± 2.6.
`tools/bot_ffa_ab.py` makes this comparison for any habits (turned off for
one half of the bots, then for the other half, with the same seeds). It
needs many more games than these to show a difference of a kill or two in
about 90 kills a game.

### Watch the bots: the debug window, the panel and the cameras

On the machine that runs the bots (your own game, or the one you host):

| Key | What it does |
|---|---|
| F7 | Opens (and closes) the bots' window: a second window beside the game's. It has a table of every bot (team, skill, health, shield, weapon or vehicle, goal and how far, who it shoots at, speed, and what it is doing), then all of the bot chosen: its health, place, speed and facing, weapon and rounds, the controls it pressed; its goal, who it is after and where they were last seen, the motion tracker's dots it keeps, what it looks at and why, how it moves and why it stands still, its route; its vehicle and how it drives or flies it; its character; and its last 40 log lines. Its mouse wheel, Page Up, Page Down and Home scroll it; + and - make its text larger and smaller. (Release the mouse with F12 to use it.) |
| Shift+F7 | The chosen bot's part on the game's own screen, on the left (for a game that fills the one screen) |
| Ctrl+F7 | Saves all of it, of every bot, to `bot_debug_<date>_<time>.txt` in the logs folder: a file to send with a report |
| F8 | The next bot (Shift+F8: the one before; Ctrl+F8: the bot in the middle of your view) |
| F10 | The camera: through the chosen bot's eyes, then from behind it, then free, then your own again. The free camera (noclip) flies as you move: the movement keys (or the left stick) move it, the mouse (or the right stick) looks about, fire rises, the grenade button sinks, and the d-pad's up and down change its speed. Your own player stands still while the camera is not yours. |
| Shift+F10 | Back to your own view |

While the window or the panel is open, the chosen bot has lines in the
world: its goal green, who it shoots at red (where they were last seen
orange), the motion tracker's dots it keeps yellow, where it drives cyan, and
the way it moves white. The bots keep their log lines for the window while
it is open (as `HALO_BOT_LOG=1` would, without writing them to the log).

`HALO_BOT_DEBUG` starts the game with any of them: `window`, `panel`, `eyes`,
`behind`, `fly`, `bot=<number>` (the bot chosen), and `save=<seconds>` (the
file of every bot after that many seconds of the game), for example
`HALO_BOT_DEBUG=window,behind,bot=3`.

The window draws with SDL's own software renderer and its built-in font, so
it does not touch the game's OpenGL; there is none on Android, the consoles
or the dedicated server (Shift+F7's panel works everywhere there are bots).

### Measure the bots

`HALO_BOT_STATS=<seconds>` writes a line that starts with `bot stats:` to the
log at that interval of game time (60 seconds when the value is not a
number). Each value counts from the start of the game, thus the last line of
a game is the result of that game:

- `caps0`, `caps1`: the captures of each team (capture the flag), and
  `score0`, `score1`: the score of each team (all the team games).
- `pickups`, `drops`, `returns`: a flag that a player takes, a flag that a
  carrier drops, and a flag that goes home without a capture.
- `carrier_rides`: a bot that gets into a vehicle with the flag.
- `kills`, `deaths`, `suicides`: the totals of the bots.
- `stuck`: a bot that stops trying a way where it is stuck.
  `route_failed`: a way between two areas that a bot cannot use.
- `vehicle_kills`, `vehicle_deaths`: kills by bots in a vehicle and
  bots killed in one. `bailouts`: a bot that gets out of a vehicle because
  it is stuck, or the vehicle cannot go where the bot goes. `dismounts`: a
  bot that gets out to fight on foot. Each counts once a ride.
- `drive_speed`: the mean speed of the bots that drive, in world units a
  second. `flipped`: the percentage of the driving time in a vehicle on
  its side or its roof.
- `idle`, `driving`, `gunning`, `riding`, `escort`, `with_people`: the
  percentage of the time of the bots that they stand on foot with no
  target and no place to hold, drive, use a gun of a vehicle, ride in
  another seat, escort a carrier, and help a person (their gun, their
  vehicle, or as a wingman).

`HALO_BOT_PORTCHECK=1` checks that the game does what a bot asks of it: the
first bot (the others stand) turns its look by a radian, and pushes its
stick forward, to the side, forward and to the side, and back, two seconds
each, and the log has how many ticks the game took to turn it and to start
it moving, and its top speed in that direction. In this build the game
turns a bot and starts it moving on the next tick, and the speeds are the
game's own (2.25 world units a second forward, 2 to the side and back).

`tools/bot_games.py` plays a set of games with no window and gives these
values for each map and for all the maps: per 10 minutes of game,
per hour of bot time, and as percentages. With `--compare`, it plays the
same games with a second build (the same seeds) and gives the difference
and its standard errors (2 or more: the difference is probably not
chance). For example:

```
python3 tools/bot_games.py --build build/linux64/halo --compare old/halo \
    --data ~/halo --games bloodgulch:ctf:12,sidewinder:ctf:14 --seeds 1-6
```

`--data` is a folder with the `maps` folder (and a `navcache` folder, if
you baked the navigation). The two builds must both write `bot stats:`
lines.

`tools/bot_levels` makes 23 small test maps, one for each thing the bots
do (jumps, chains of jumps upward, ramps, teleporters, mazes, open ground to drive, a loop like
Sidewinder). The maps are built with the Halo CE Editing Kit and Invader,
and `tools/bot_levels/test.py` runs the bots on them and sums up the
results. See `tools/bot_levels/README.md`.

### Map sharing

A host with `network.map_share` on (off by default) hands the Custom
Edition map its game is on to a machine that joined and asks for it, as
OpenCE's hosts do: players missing the map get it from the game. That's a
dedicated server's game or a game hosted from the menus (a listen host),
with the same limits. Over an invite, port 5153 goes through the invite's
tunnel like the game's own traffic. Our [C] servers turn it on only after
the map bot's first invite test. The
request, the offer, the list of other sources and the progress ride the
game's connection as distributed messages 83 to 86; the file goes over TCP
port 5153 on the host, in 256 KiB pieces, each checked against its hash.
Builds that don't know the messages drop them, and nothing here changes the
network version.

What the host serves, and to whom:

- the map its game is on now, as a Custom Edition map
  (`custom_maps\<name>`), and only the map file. Halo PC's own maps and the
  Xbox maps are never shared, nor a map whose file changed since the game
  started;
- only to machines in its game: port 5153 takes connections only from
  their addresses, 15 at once at most, 4 from one address;
- from the host alone: the list of other sources it sends is empty, so no
  player's address goes to anyone;
- at `network.map_share_upload` KB a second in all (a game hosted from
  the menus: 256 unless the setting is set);
- one request a machine every 5 seconds.

Only maps whose file names use letters, digits, `_`, `.` and `-` are
shared. At most 8 machines download at once, 2 from one address. A machine
that is downloading isn't refused or timed out for having no player, in the
lobby or in a game in progress, while the host keeps sending it data: its
stay grows with the bytes the host really sends, not with what the machine
says it has, and ends after the map's size at 16 KB a second plus two
minutes, and never after more than 30 minutes, however often it asks
again. A machine that leaves before the host sent its address the whole
map keeps that address from starting another download for 15 minutes, so
a few addresses can't hold every slot by joining again. Its download doesn't hold
the game up. The host's log says who asked, the progress in tenths and
each stream closed, with addresses as tags (`debug.log_addresses`).

The map bot of maps.chupathingy.org fetches with this build:
`debug.network_test = "fetch:<host>"` (`HALO_NETWORK_TEST`), headless
(`SDL_VIDEO_DRIVER=dummy`). `<host>` is a system link address
(`a.b.c.d`, or `a.b.c.d:port`) or an internet invite. It joins the game as
a machine named "Chupathingy map bot" and never adds a player or loads the
game. It reads the map's name and version from the game's settings and
leaves at once if `debug.map_fetch_held` lists that version, or if the map
isn't the one `debug.map_fetch_name` names. Otherwise it
asks for the map file alone, downloads it from the host alone, reports its
progress every 2 seconds, and writes `<name>.map.part` in
`debug.map_fetch_folder`, renamed to `<name>.map` once every piece and the
whole file check. It listens on no port. Its result is a JSON object in
`debug.map_fetch_result`: `result` (`fetched`, `held` or `failed`),
`reason` for a failure (`refused`, `full`, `sharing off`, `unavailable`,
`not shared`, `timed out`, `too large`, `bad data`, `not reachable`,
`failed`), `level`, `version`, `size`, `map_hash` and `players`. It exits
with 0 when it fetched, 10 when it held the version, 1 otherwise.

A player gets a missing map from the host with the same fetch, when
`network.map_downloads_from_host` allows it ("From the host" in
[docs/maps.md](../../docs/maps.md#halo-pc-maps)). The Online Games screen
runs it after the community repositories and Chupathingy maps failed. It
joins the host as a machine with no player, under the player's own machine
name. It asks for the map the player was offered and nothing else, checks
the offered map hash against the blacklist before anything comes, and
writes into `maps_quarantine`. `map_download.c` then runs the quick checks
(`map_quick_check.c`) and the blacklist again before it moves the map into
`maps_ce`. The fetch leaves, and the screen joins the game again. The
transfer runs on the game's thread; the checks run on a thread of their
own. Its progress is the screen's download bar, and B cancels it.

### Server monitor

The server monitor shows how a public game's host really behaves, from one
quiet guest, so a dip a player sees can be told apart: the host's, the way
between, or the player's own machine. `tools/server_monitor.py run` starts
the game headless in a folder of its own (its own HOME, saves and data
root) with `debug.network_test = "monitor:<listed name>"`
(`port/linux/game/net_monitor.c`), waits for it, and writes a report (JSON
and Markdown); `compare` puts reports side by side.

The monitor opens the Online Games screen, finds the game listed under
that name (the same name, else the same name in any case, else the one game
whose name holds it), and joins it as A on it does, once. It joins only a
game with no password, open to joins, of a version it plays, and with
`debug.monitor_free_slots` free after its own player (2 unless set, 1 at
least). Its player is named `debug.monitor_name` ("Chupa" unless set) and
plays nothing: no chat, and no input (this machine's gamepads, keyboard and
mouse never reach the game); the tool turns voice, profile sharing, map
downloads, the game list's reports and the lobby off. It leaves when
`debug.monitor_minutes` are up and the game under way has ended (20
minutes later at most), after `debug.monitor_games` games (it won't run
with neither), at once when the game has fewer free slots than it keeps,
and for good when the host drops it. The tool runs it once a server at a
time (a lock file), and not again on a server whose join failed or that
dropped it until it is told to (`--clear-failed`).

Nothing it writes names an address or a player. Games go by their listed
names (a player's own game, often named after the player, only counted),
and the server's lines by their channel, length and a hash: a line may
name players, so its text goes only to a local file beside the output, and
only with `debug.monitor_keep_text`; a report never has it. The game's log
reaches a report only as counts of what kind of line it was.

Every ten seconds a line of JSON goes to `debug.monitor_output`:

- the host's ticks as they arrived: new ticks a second, the gaps between
  them (mean, spread, largest, and counts by length), the ticks skipped,
  and the host's clock against this machine's;
- the corrections, by what they moved (this machine's own player, other
  players, vehicles it drives or not, AI), with how far and how many were
  snaps. The net health line's `corrections` counts all of these but the
  host's; its `own` count is this machine's own players alone;
- the distributed messages each way by kind, and the datagrams and bytes
  each way;
- every byte it read, from the join on: each game packet type (stream or
  datagram: the game's reliable connection is TCP), each distributed kind,
  the batches' framing, a layout's header bytes (44's checkpoint epoch),
  Delta Peer's, and each reason a message was dropped; what no layer took
  up is the report's "unaccounted" row;
- the server's lines, by how they came (Delta's chat, or the host's
  notices, OpenCE's servers' server messages, which a Delta client shows
  on its console), and the players' chat, counted;
- the players, the bots (on a dedicated server, players sharing a machine:
  its own plays no one; a player's game's split screen is not counted as
  bots), and how often the host told this machine of each;
- this machine's own frames (the longest, those over 50 and 100 ms): a gap
  in the host's ticks while every frame here was short wasn't this
  machine's;
- the warnings: kinds it doesn't know, messages too far from the host's
  clock, reordered ones, short ones.

## Map checks

The game reads a map's tags straight into memory and uses them as its own
structures: every pointer, count, index and enum in them is the map's, and
the game writes values into tags as it runs. So before anything reads a
map's tags, the port checks every tag against a schema of its group
(`game/tag_schema_*.c`, read by `game/tag_validate.c`), and each structure
BSP as it loads:

- Every block and every piece of data must lie in the tags (or the BSP) and
  overlap no other. Otherwise the game refuses the map.
- A block with more elements than the game has room for is cut to the
  maximum. A tag reference that is not a tag of the right group becomes
  none. So do an index past its block and an enum past its values (or they
  become 0, where the game cannot take none). A string gets its terminator.
  Values that the game sets as it runs are reset.
- Checks that the schema cannot express run last: the BSPs' and the models'
  graphs, vertex and index buffers, and indices into other tags.

Custom Edition and HaloMD maps go through the same checks as their tags
load, in Halo PC's layout (`game/tag_schema_pc.c`): its own groups
(gbxmodels and a few the Xbox has no tags of) before the Xbox's, which Halo
PC's tags share. Their resources' tags are checked with them, after the
repairs and before the conversions, and each BSP before its vertices are
compressed. Halo PC's retail tools left some blocks overlapping others.
In both kinds of map those are checked as their own, as HaloMD does, or
made empty where the check would write over another tag.

Each correction goes to `debug.txt`. The game's own maps need none.
`build/linux/map_validate [--strict] map.map...` runs the same checks on map
files without the game, and `tools/test_linux_port.py` runs it on the maps
in `assets/maps`. `map_validate --fuzz <runs> map.map` changes a few words
of the tags at random in each run. The checks must not crash or hang, and a
map that they let through must need no more corrections.

A map's scripts can call only the script functions that a map needs (the
allowlist in `hs/hs.c`). They cannot call the functions for files, the
saved state of the game, the console, debugging or cheats. A script that
calls one does not run. The developer console can call every function.

Defensive checks stay in the game code too. An index into a tag block, the
tags or a tag's data that is out of range gets zeros (`tag_empty_data` in
`tag_files/tag_groups.c`), not other memory.

A map's name must be its file's: the cache file slots are found by the name
in the map's header, so a map file whose header names another map (a
renamed one) is refused, not copied again for ever. The `loading.tga` (or
`xbox_loading.tga`) a map pack may put in the maps folder, shown with
`display.xbox_loading_picture` on, is read only if it is an uncompressed
24-bit picture of 320 by 240, the loading screen's texture.

A checkpoint (`savegame.bin`, in the profile's folder) and a core are
images of the game state's memory: with the data arrays' pointers to their
elements, the objects' memory pool's blocks and the references to them, and
the caches' procedures. Before one is taken, each of those is checked
against what the game made at startup (`game_state_image_accept` in
`saved games/game_state.c`): an image that does not match (a damaged or
crafted file) is refused, and the level starts over.

## What operates

| Area | Status |
| --- | --- |
| Game code | All 466 C files of the game. The changes are in "Game source changes". |
| Graphics | Direct3D 8 on OpenGL 4.5 core through SDL3 (`src/d3d8_gl.c`), or 3.3 core and up without the 4.3-4.5 functions on an older driver (`src/xgpu.h`). The port translates the NV2A vertex shaders and register combiners to GLSL. It decodes all the Xbox texture formats. The vertex and index buffers come from a GL copy of the Xbox memory. |
| High-res HUD | The HUD is drawn from high-res assets: redraws at 8x the size of the maps' bitmaps (4x for the largest), in `port/assets/hud`. They cover the meters, counters, panels and their outlines, the motion sensor, reticles, waypoints and scopes, but no bitmap with English text. `tools/hud_assets.py` makes them from the SVG redraws, and the build embeds them in the executable. When the game uploads one of those bitmaps, `src/hud_hires.c` gives the high-res texture in its place, if the bitmap's pixels are those of the English maps: another language's maps keep their own. The game sizes and places the HUD from its tags as before. `display.high_res_hud = false` turns this off. |
| High-res text | The menus' and HUD's text is drawn with Cyborg Interface Gothic (`port/assets/fonts`, by fizzy, SIL Open Font License) in place of the maps' bitmap fonts, which are Interstate. `src/text_hires.c` rasterizes each glyph with stb_truetype (`port/third_party/stb`) at the resolution the game draws at, into an atlas that a placeholder bitmap of the game stands for. The game lays the text out from its font tags as before. The menus' titles (the screens' headers and the main menu's items) are pictures of text in the maps, so they are drawn as the high-res HUD is: `tools/title_assets.py` sets each one again at 4x the bitmap's size over its own plate or glow, in two sets (`display.title_font`): in Chupathingy Titles, Roger White's public-domain Newtown respaced to match the maps' commercial title typeface (`tools/title_font.py`), each letter placed where the map's letter is, in `port/assets/titles`; and in Cyborg Interface Gothic, the text moved and tracked as a whole to cover the map's, in `port/assets/titles_cyborg`. The postgame carnage report's title is set over a hand-made SVG redraw of its panel (`port/assets/titles/svg`) instead. A third set ships nothing: with `display.title_font = "halo"`, `src/title_tool.c` reads the screens' headers out of the player's own `ui.map`, rebuilds each letter at a higher resolution from all the places it appears in them, and sets the headers again at 4x with those letters over their own plates, in memory, the first time one is drawn (under a second). `display.high_res_text = false` turns it off. |
| Anti-aliasing | Off unless `display.anti_aliasing` is set (`src/d3d8_gl.c`, `src/xgpu_post.c`). FXAA (written in the port) and SMAA (`port/third_party/smaa`, MIT licensed, at its HIGH preset, compiled as GLSL) are passes over the 3D view of each window, after the lens flares and before the HUD and the menus (`render/render.c`). Their programs are built when the setting is chosen. Supersampling draws the render targets the size of the screen at two times the resolution in each direction, and the display blit scales them down. Multisampling draws the back buffer and its depth buffer into multisampled renderbuffers, and with them any target that is drawn together with one of them (a mirror's view, in the secondary target with the back buffer's depth buffer), so that the attachments of a framebuffer are all multisampled or none is. A target's pixels are resolved into its texture before something reads the texture (as a texture, or at the display blit). Visibility tests count samples, divided by the samples of a pixel. An alpha-tested surface (foliage, grates) covers the samples of a pixel in proportion to its alpha past the reference (`gl_SampleMask`, not on Android). |
| HDR | Off unless `display.hdr` is set (`src/d3d8_gl.c`, `src/xgpu_post.c`, `src/xgpu_tone_map.h`; the bgfx renderer's in `src/d3d8_bgfx.inl`). The back buffer's texture, and its multisampled renderbuffer, is `GL_RGBA16F` (bgfx: RGBA16F), with the same depth buffer. The game's pixel shaders give colours from 0 to 1, as the NV2A's register combiners did, so the light past white comes from blending, which a floating-point target does not clamp; a frame whose draws add no light past white is the SDR frame, value for value. The draws the game's code marks as glows (`halo_hdr_draw_kind`: the first-person weapon's own displays and additive parts, a flashing HUD meter and the motion tracker's blips, and the light of the world: a transparent shader the map gives radiosity power, a plasma shader, a light's volume) are brightened past white toward a ceiling where they are bright (1.75, 1.5 and 3 times white's light). The tone mapping pass is a pass over the 3D view of each window, before the anti-aliasing (`render/render.c`): it takes each pixel from gamma 2.2 to linear light, multiplies it by `display.hdr_exposure`, applies the curve, and returns to gamma 2.2. It writes the colour only, since the game keeps its own data in the alpha. The display blit becomes a draw that clamps to 1, or, in a floating-point window, gives scRGB (linear light, paper white at `display.hdr_paper_white`); bgfx's blit encodes PQ for its HDR10 swap chain, and so does the overlay drawn over it. The settings are read between frames; a change of `display.hdr` makes the back buffer again in the other format. The OpenGL path and the curves are hkmodd's, from OpenCE's pull request 280 (before its license changed); the glows and the paper white in nits follow erin.cena's and g0atbutt's HDR in OpenH1, with the OpenH1 team's permission. |
| Sound | Xbox DirectSound on SDL3 audio (`src/dsound_sdl.c`): PCM and Xbox ADPCM, mixed at 48 kHz in stereo, 5.1 or 7.1, with volume, pitch, mix bins, distance, pan, occlusion, obstruction, the Doppler shift (`audio.doppler`) and sound cones, as DirectSound had them. On stereo, Headphone 3D renders the 3D sounds for headphones (`audio.hrtf`, the Xbox's HRTF in `src/dsound_xbox_hrtf.inl`). On surround the game gets the AC-3 speaker setting of the Xbox and sends its 2D sounds to the center and back speakers, 3D sounds pan across the front and back pairs (and the sides on 7.1), and the reverb plays from those speakers. The game sends nothing to the LFE channel. |
| Input | XInput on SDL3 (`src/xinput_sdl.c`): keyboard, mouse, gamepads with rumble, and the debug keyboard for the console. |
| Files | The Win32 file functions and the MSVC file functions on POSIX, with the translation of Xbox paths. |
| Threads | Threads, events, mutexes, critical sections, interlocked operations and alertable waits. |
| Memory | The port reserves the Xbox memory at `0x80000000`. Thus the game gets the fixed addresses that it expects. |
| Saved games | The Xbox `UDATA` layout, with SHA-1 signatures. |
| Networking | Winsock on BSD sockets. System link on a local network and on the internet. |
| Bink video | Decoded with FFmpeg behind the Bink calls the game makes (`port/linux/src/bink_ffmpeg.c`), from the disc's `bink/` folder (`d:\bink\*.bik`). The build makes its own static FFmpeg for its target (`tools/ffmpeg_build.py`; `configure.py --without-ffmpeg` leaves it out), LGPL only, with its license in THIRD-PARTY-NOTICES.txt. A map pack's own movie plays before the game's (`map_pack_menus_movie_path`; the order is in [docs/maps.md](../../docs/maps.md#xbox-map-packs)). A missing or unreadable movie is skipped, as on the Xbox. |

## How the port operates

### The compiler

`tools/linux_build.py` compiles the game with clang and these options, which
give the ABI of the MSVC compiler:

- `--target=i686-linux-gnu`: 32-bit x86.
- `-fms-extensions`: the MSVC extensions.
- `-fshort-wchar`: 16-bit `wchar_t`.
- `-malign-double`: 8-byte alignment of 64-bit members.
- `-fcommon`: tentative definitions, as in C89.

glibc gives only ISO C (`__STRICT_ANSI__`). Thus POSIX names, for example
`random`, do not conflict with the names of the game.

These files supply the MSVC functions that clang does not have:

| File | Contents |
| --- | --- |
| `include/halo_linux_prefix.h` | The first header of each file: the architecture macros of the SDK, MSVC `__inline`, SEH keywords, `__declspec(selectany)`. |
| `include/` | Headers that add MSVC names to the C runtime headers. |
| `port/include/xdk` | The Xbox SDK declarations. The compiler reads this folder after all the other folders. |
| `tools/linux_msvc_semantics.py` | Makes a header that declares each struct tag at file scope, as MSVC does. It also makes the header inline functions weak, as the COMDAT functions of MSVC. `game/msvc_comdat.c` gives one external copy of each. |
| `include/halo_linux_winsock_names.h` | Gives new names to the Winsock functions of the SDK. Thus they do not link to the glibc functions with the same names. |
| `include/halo_linux_source_fixups.h` | Declares the port's functions that the game's sources call. |

`tools/linux_link_check.py` stops the link if a weak reference has no
definition. Without this check, the linker gives the reference the address
0.

### The platform layer (`src/`)

- The files `posix_*.c` use glibc. The compiler uses the ABI of the host
  for these files, because some glibc structures have a different layout
  with `-malign-double`.
- The other files include the SDK declarations through `platform.h`. Thus
  the compiler examines each definition against the SDK prototype.
- `src/halo_linker_common.c` gives weak storage for some globals of the
  January link, and for `fast_ftol_C` and `main_crash`.
- `main/d3d_intimacy.cpp` reads a private structure of the Xbox Direct3D.
  The Linux build does not use this file. `src/d3d8_gl.c` gives
  `d3d_find_flipcount`.
- The build returns small structures and unions in registers
  (`-freg-struct-return`), as on Win32.

### Consoles and other devices

The console ports and the Steam Link build this same platform layer from
their own repositories ([docs/building.md](../../docs/building.md#console-ports)).
The shared code never tests a console's name. It tests capabilities that a
port turns on: `include/halo_console_features.h` (what a console asks of
the platform layer) and `include/halo_port_features.h` (the desktop's
extras a console leaves out, or adds). Each switch is described there.

The Steam Link (2015, Delta platform 19) uses these, among others:

- `HALO_CONSOLE_GLES2`: the renderer's OpenGL ES path on an ES 2 context,
  which the port fills out to the ES 3 that the renderer uses.
- `HALO_CONSOLE_LIGHT_AUDIO`: linear resampling and no reverb by default,
  for its one slow core.
- `HALO_CONSOLE_HUD_ON_DEMAND`: the high-res HUD's pictures decoded when
  first drawn, for its 256 MB.
- `HALO_CONSOLE_PERFORMANCE_MODE`: a lighter picture that the player
  switches in the game (F9, or Back and down on the d-pad).
- `HALO_CONSOLE_CACHE_SCREEN` and `HALO_CONSOLE_SETUP_SCREENS`: the port's
  own screens for the first start, the map import and updates, on a TV.
- `HALO_CONSOLE_APP_CERTIFICATES` and `HALO_CONSOLE_CONFIG_IN_DATA_ROOT`:
  its own certificate bundle for updates, and `config.toml` in the data
  folder.
- `HALO_PORT_UPDATE_PLATFORM`: updates from Chupathingy's releases, as
  `chupathingyce-<platform>-release.zip` in the signed `updates.json`. A
  release is offered only once it has that zip.

Custom Edition maps on a console (`HALO_CUSTOM_EDITION` with the port's
hooks):

- `HALO_CONSOLE_CE_BITMAPS`: a Custom Edition map's bitmaps are made the
  console's as they are read (`platform_ce_bitmap_loaded`); a HUD meter
  whose bitmap keeps Halo PC's channels (`platform_ce_meter_in_pc_channels`)
  is read from them by the meter shader.
- `HALO_CONSOLE_CE_SHARED_TAG_CACHE`: a console with no room for a second
  tag cache lends its own to the map while it plays (the `platform_ce_*`
  hooks).
- `HALO_CONSOLE_MAP_BROWSER`: the console's own Map Browser, under ONLINE
  GAMES.

The original Xbox shows only the disc's loading picture, not Chupathingy's
(`HALO_CONSOLE_NO_LOADING_PICTURE`). The Xbox 360 and the Wii U show the
disc's picture when the maps folder has it, and Chupathingy's when it
doesn't, as the desktop builds do.

### Game source changes

Five files of the game have changes for clang. These changes do not change
the MSVC objects: a comparison of all 612 C objects showed no difference in
code or data.

| File | Change |
| --- | --- |
| `cseries/cseries.c` | The naked function `stristr` uses `[ebp+8]` and `[ebp+12]` for its parameters. |
| `bitmaps/bitmap_drawing.c` | `*((word *)p)++` is now `*(*(word **)&p)++`. |
| `rasterizer/xbox/rasterizer_xbox_hardware_bitmaps.c` | `&(T *)x` is now `(T **)&x`. |
| `hs/hs.c` | Local prototypes that did not agree with `ai_script.h` are removed. |
| `units/vehicles.c` | The local prototype of `unit_update_animation` uses the type of `units.h`. |

`math/real_math.h` had a copy of `plane2d_from_points` that did not agree
with the function in `effects/decals.c`. clang used the copy, and parts of
levels were not visible. The copy now agrees with the function.

Other changes:

| File | Change |
| --- | --- |
| `scenario/scenario.c` | The BSP connection tables have names, not MSVC offsets. |
| `rasterizer/xbox/rasterizer_xbox_environment_fog.c` | A local pointer gets its value from the file-scope array with the same name. |
| `game/player_control.c` | The mouse aims the player on controller 1 directly. |
| `sound/game_sound.c` | The game calculates the obstruction of each sound one time for each tick, not for each frame. |
| `cseries/errors.c` | `debug.txt` stays open between lines. A line that is the same as the line before it is counted, not written again (`last line repeated N times`), and so is one of the last four lines said again within 5 seconds (`(the line "..." was said N more times)`, told when the line comes back after 5 quiet seconds, when another line takes its place, before a line starting with `EXCEPTION`, when the game quits, or every 1000). A line starting with `EXCEPTION` is always written. At 64 MB, `debug.txt` becomes `debug.old.txt` and a new `debug.txt` starts. |
| `networking/`, `game/`, `interface/`, `bungie_net/network/` and the pools of objects, effects and sounds | The system link limits and the memory for them. |
| `game/`, `objects/`, `units/`, `networking/` | The distributed netcode. Refer to `NETCODE.md`. |
| `cache/cache_files.c` | When a map's tags load and unload, the port finds the bitmaps that the high-res HUD replaces (`game/hud_hires_tags.c`), and adds the tags of the menus to the menus' map (`game/menu_tags.c`). |
| `interface/ui_widget.c`, `interface/ui_widget_event_handler_functions.c`, `interface/ui_widget_game_data_input_functions.c` | The main menu is the PC version's from `port/assets/menus` (`display.menus`); the menus' widgets can call the port's functions (`game/menu_functions.c`) and send the PC version's custom activation event; the widgets' memory is 256 KB, not 16 KB; the main menu and Multiplayer clear co-op's controllers, so that a gamepad going back to controller 1 is not a controller unplugged; the lobby's split screen players leave alone, and one who quits in game is not joined to the next game (`interface/player_ui.c`). |
| `input/input_abstraction.c`, `game/player_control.c`, `game/players.c`, `game/player_queues_new.c`, `units/units.h` | The keyboard and mouse's actions (`src/xinput_sdl.c`, `include/halo_keyboard.h`) join controller 1's game controls; their reload key reloads on its own, and their action key only acts (a control flag of the port's, sent with the player's action, stops the reload the controller's X falls back to). |
| `sound/sound_manager.c`, `interface/hud.c`, `game/game_engine.c` | The music's and the other sounds' volumes; the HUD's and the scoreboard's settings are read again when Settings changes them. |
| `rasterizer/xbox/rasterizer_xbox_shadows.c` | With larger shadow maps (`display.shadow_resolution`), the blur's taps stay half a texel apart, and more passes widen it to cover the same part of the map as on the Xbox. |
| `rasterizer/rasterizer.c` | The 128 KB of vertices of the debug display of a model's vertices are static, not on the stack: the compiler inlines the function in `render_model`, and the Windows build probed the stack a page at a time for every model drawn. |
| `rasterizer/xbox/rasterizer_xbox.c` | The first-person weapon's projection is scaled to its own view width (`display.viewmodel_field_of_view`). |
| `models/models.c` | With `display.full_model_detail`, models are drawn with their most detailed geometry at any distance. |
| `render/render.c` | The 3D view of each window is tone mapped (`display.hdr`) and antialiased (`display.anti_aliasing`) before the HUD is drawn. |
| `interface/hud.c` | In multiplayer, players' names are drawn above their heads (`display.player_names`, `display.player_name_scale`). |
| `interface/hud.c` | The seconds left on a player's powerups (`display.powerup_timers`, `game/powerup_timers.c`). |
| `interface/progress_bar.c` | The loading screen is made by the CPU (`game/loading_screen.c`) and put over the back buffer (`src/d3d8_gl.c`): the Xbox drew it from its front buffer, through a texture made from that buffer's address, with no vertex shader, which the port's Direct3D does not have. |
| `units/units.c`, `objects/damage.c`, `game/game_time.c`, `game/game.c`, `saved games/game_state.c`, `render/render_objects.c`, `hs/hs.c` | With `display.ragdolls`, a body that dies and the blow that killed it are told to `game/ragdolls.c`, which steps the dead bodies' ragdolls after each game tick and lets them go on a new map or a checkpoint revert; the render finds a ragdoll in the cluster it lies in, and `game/render_interpolation.c` draws its pose. The console's `ragdolls` command (`ragdolls stats`). |
| `game/game.c` | A level's load holds the loading screen for `display.loading_screen`'s seconds; the menus' accept skips the rest of the wait (`game/loading_screen.c`). |
| `rasterizer/rasterizer_text.c`, `text/draw_string.c` | Text is drawn from an atlas of the fonts' glyphs, rasterized at the resolution the game draws at (`src/text_hires.c`), when the font has every character of the string. Text can be drawn scaled about a point (`rasterizer_text_set_scale`), as the players' names are. Each glyph's advance is centred on the font tag character's, so the layout is the same, and a glyph is cut at a text box only where the font tag's character visibly was. |

The x86 inline assembly of the game is replaced by C. Thus the compiler
can optimize that code for each processor:

| File | Assembly | Replacement |
| --- | --- | --- |
| `cseries/cseries.h` | x87 `fistp` (`fast_ftol`) | `__builtin_rint` |
| `bitmaps/bitmaps_inlines.h` | x87 conversions | C conversions |
| `math/matrix_math.c` | SSE `matrix4x3_multiply` | a C loop |
| `effects/decals.c` | an x87 conversion | a C conversion |
| `cseries/profile.c` | `rdtsc` | `QueryPerformanceCounter` |
| `cseries/cseries.c` | naked `stristr` | a C `stristr` |
| `cseries/stack_walk_windows.c` | a read of EBP | `__builtin_frame_address` |
| `interface/hud_draw.c` | a read of `[ebp+4]` | `__builtin_return_address(1)` |
| `bink/bink_playback.c` | `int 3` | `__builtin_trap` |

The x87 control word (`_control87` in `src/msvc_crt.c`) uses `fenv.h`. On
Android, it uses the FPCR.
