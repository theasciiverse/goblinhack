# Asciiverse changes to Goblin Hack

Goblin Hack is Neil McGill's (goblinhack) "2d smooth scrolling ascii
dungeon romp", first written in 1999, here from upstream
github.com/goblinhack/goblinhack-game at `c3c1567` (2021-09-26), version
1.20. Upstream is the `upstream` remote; our changes are on the
`asciiverse` branch. The upstream autoconf build (`RUNME`) is untouched and
still builds the windowed game.

## The terminal edition

`asciiverse/Makefile` builds the game for a terminal: no window, no OpenGL,
no video driver. Everything new lives in `asciiverse/platform/`; the game's
own sources change only in small hooks, all under `GHACK_TERMINAL`.

- **No window, no OpenGL** (`asciiverse/platform/include`): the part of the
  SDL 1.2 API the game uses, with no video (`sdl.cpp`), and its OpenGL calls
  as empty inline functions (`ghack_gl_shim.h`). Surfaces are plain memory.
  The end of each frame the game draws (`SDL_GL_SwapBuffers`) puts the frame
  on the terminal.
- **The picture** (`render.cpp`): the game's console grid (menus, score,
  messages) as the game draws it, captured in `gh_term_refresh`
  (`term/console.cpp`), over the dungeon, one terminal cell a map square,
  centred on the hero (`map/gfx.cpp` hands over the map and the hero's light
  at the end of `display_map`). What shows follows `display_map`'s own rules:
  things in sight this frame, lit rooms, remembered walls, doors, water and
  exits. The floor is lit by the hero's own light rays, as the windowed game's
  light polygon does, and remembered floor stays, dim.
- **One character a thing**: by kind (the folder it comes from: `monst/orc`
  is `o`, `treasure/gems` is `*`, `magic/potion` is `!`, walls `#`, doors
  `+`, exits `>`), coloured by the strongest colour in its own picture.
- **Tab: the pictures.** The zoomed view draws every thing as its own
  picture of characters, as the windowed game does, one character a cell.
- **Keys and mouse from the terminal** (`terminal.cpp`, after the Zorbash
  terminal edition's): the kitty keyboard protocol where the terminal has
  it, with real key releases, else plain bytes with a short hold, so a tap of
  a direction walks about one square and a held key walks on. SGR mouse.
  Ctrl-C quits.
- **The console is the terminal**: as wide and tall as it is, up to 200 by
  100 (`term/term.cpp`, `gh_term.h`), following a resize.
- **Short consoles**: the game was laid out for 46 rows. Below that, chooser
  lists show as many entries as fit and scroll (`gh_term_list_rows`), the
  intro's keys go one to a row with the verse after them, and the high
  scores one to a row (`ui/intro.cpp`, `ui/hiscore.cpp`). On 46 rows or more
  nothing changes.
- **Boxes cover the map**: the help and quit boxes hide what is under them
  (`term/term.cpp`, `gh_term_text_box`).
- **Files**: the game's working folder is the player's state folder
  (`$XDG_STATE_HOME/goblinhack`, else `~/.local/state/goblinhack`, on macOS
  `~/Library/Application Support/goblinhack`), so saves, high scores, bones,
  config and the game's own `stdout.txt` and `stderr.txt` land there. The
  game's files are found beside the binary (`resources/`), in the source
  tree, or in `/usr/share/goblinhack` (`main/global.cpp`).
- **No self-updater**: the terminal build never runs `gh_main_installer`,
  which downloads the next version from SourceForge with curl
  (`main/main.cpp`).
- **Sound** through SDL2_mixer (`audio.cpp`, the only file that sees the
  real SDL2 headers); `--silent` or `GOBLINHACK_SILENT=1` opens no audio
  device. `make -f asciiverse/Makefile SOUND=0` builds with no SDL at all.
- **Windows** (10 and later, x64 and ARM64): the console in VT mode takes
  the same escape sequences and sends keys and mouse reports as the same
  bytes, so `terminal.cpp` differs only in its console handling, under
  `_WIN32`: output to `CONOUT$`, input and resizes through
  `ReadConsoleInputW` (keys turned into the UTF-8 bytes a terminal
  sends), the console's window size, `%APPDATA%\goblinhack` as the state
  folder, `wcwidth()` (Windows' C library has none) from Markus Kuhn's
  public-domain one, shortened, and the program's arguments from
  `__argv`, since Windows hands start-up constructors none. Windows
  consoles have no kitty keyboard protocol, so keys take the plain-bytes
  path with its short hold. `ghack_sdl_shim.h` gives `SDL_SysWMinfo` the
  `window` member the game's own Windows code reads (`src/sdl/window.cpp`;
  never reached, as there is no window); that code also gets an explicit
  `(HWND)` cast clang wants. For clang on Windows: `gh_pixel.h` keeps
  `gh_sys.h`'s `int64` macro out of `<windows.h>`
  (`push_macro`/`pop_macro`), whose `typedef`s it broke, and pointers
  turned into `long` go through `long long` first (`(long)(long long)p`
  in `gh_stream.h`, `src/misc/ptr.cpp` and two log lines in
  `src/levels/level.cpp`), as clang refuses a direct cast where `long` is
  32 bits; the value is the same on Linux and macOS and the same as gcc's
  on Windows x64. `src/main/updater.cpp`, the old Windows release's
  self-updater (curl from SourceForge), is left out of the terminal
  edition, which never called it. `gh_sys.h` includes
  `<iterator>`, which clang's C++ library does not bring in with the
  others (`back_insert_iterator` in `src/io/dir.cpp` and
  `src/ui/player_powerup_chooser.cpp`).
  `terminal.cpp`'s three strings (`term_in`, `term_state`, `term_exe`) are
  made on first use on Windows (since v1.20+20210926-av.3): there their
  own constructors ran after `term_early()`, the priority-101 constructor
  that fills them, and emptied them again, so the game looked for
  `/resources` and exited at once.
- **Session log**: `GOBLINHACK_LOG=1` writes `goblinhack-terminal.log` in
  the state folder: every key, resizes, and a snapshot (level, hero square)
  once a second.

## Packaging

- `asciiverse/build.sh`: SDL2 2.32.10 (no video) and SDL2_mixer 2.8.1 (WAV
  only) built from source and linked statically, then the terminal build;
  glibc Linux in ubuntu:22.04, macOS on the runner.
- `asciiverse/stage.sh`: the av archive, the binary with `resources/`
  beside it.
- `asciiverse/nfpm.yaml`: .deb, .rpm and Arch packages, the binary in
  `/usr/bin`, the game's files in `/usr/share/goblinhack/resources`.
- `asciiverse/build.sh` on Windows (MSYS2: UCRT64 with gcc for x64,
  CLANGARM64 with clang for ARM64): the same SDL2 and SDL2_mixer builds
  (with Ninja; SDL plays through WASAPI), the game linked fully static,
  and without SDL2main and `-mwindows`, which SDL's pkg-config adds on
  Windows and which would make it a windowed program with no console.
- `.github/workflows/release.yml`: Linux x86-64 and ARM64, macOS x86-64 and
  ARM64 (both on the Intel runner, arm64 cross-compiled, since the arm64
  runners were often not available), Windows x64 and ARM64
  (`goblinhack-<target>.zip`, since v1.20+20210926-av.2).
- `asciiverse/record-preview.py`: the catalog preview.

- **macOS archives carried over.** The macOS archives in
  v1.20+20210926-av.3 are the ones from v1.20+20210926-av.2, unchanged:
  that release changed only Windows code (`_WIN32`), and GitHub's Mac
  runners were oversubscribed. The `macos` job is off (`if: ${{ false }}`)
  and `macos-carry` downloads them instead; remove the `if` to build them
  again.
