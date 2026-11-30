# Server changes (branch `sunny-city`)

This branch is the game code running on an OpenArena server, based on
[Parker1200/ratoa_gamecode](https://github.com/Parker1200/ratoa_gamecode)
branch `x-ratoa` (commit `9516a74`). See the commit messages for the list of
changes; code comments mark them with `x-ratoa:`.

The QVMs built from this branch are byte-identical to the ones the server
distributes:

    qagame.qvm  4b43f7994b33fdd2bd3b5568a6d40e6b
    cgame.qvm   a16aa2012e8a75db47e76a403b236ac1
    ui.qvm      69880469975eb24f467c06416a237df1

The name filter and the chat censor read word lists from text files in the
server's game folder (`badnames-*.txt`, `chatcensor.txt`); those lists are
server data and are not part of this repository.

`ioq3-patches/` holds the patches for the dedicated server engine (ioq3).

## Building

    make release BUILD_GAME_SO=0 BUILD_MISSIONPACK=0

With GCC 14 or newer (e.g. Ubuntu 26.04) the old lcc tools need:

    make release BUILD_GAME_SO=0 BUILD_MISSIONPACK=0 CC="gcc -std=gnu17 -fpermissive"

(The flags only affect the build tools; the QVMs come out the same.)

## License

GPL-2.0, see `LICENSE`.
