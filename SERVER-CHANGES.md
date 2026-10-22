# Server changes (branch `sunny-city`)

This branch is the game code running on an OpenArena server, based on
[Parker1200/ratoa_gamecode](https://github.com/Parker1200/ratoa_gamecode)
branch `x-ratoa` (commit `9516a74`). See the commit messages for the list of
changes; code comments mark them with `x-ratoa:`.

The `qagame.qvm` built from this branch is byte-identical to the one the
server distributes (md5 `d42f872baea06bfed0a9dd69914d88ce`).

`ioq3-patches/` holds the patches for the dedicated server engine (ioq3).

## Building

    make release BUILD_GAME_SO=0 BUILD_MISSIONPACK=0

With GCC 14 or newer (e.g. Ubuntu 26.04) the old lcc tools need:

    make release BUILD_GAME_SO=0 BUILD_MISSIONPACK=0 CC="gcc -std=gnu17 -fpermissive"

(The flags only affect the build tools; the QVMs come out the same.)

## License

GPL-2.0, see `LICENSE`.
