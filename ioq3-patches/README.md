# ioq3 dedicated server patches

`ioq3-server.diff` applies to [ioquake/ioq3](https://github.com/ioquake/ioq3)
commit `87a99d18` (2026-10-12). It only touches the dedicated server:

1. **sv_pakNames is sent empty** (`code/server/sv_init.c`). Clients store the
   pk3 name list but never use it; the pure check uses the checksums
   (`sv_paks`), which are still sent, so `sv_pure 1` works as before. Saves
   about 4.5 KB of every gamestate - servers with many pk3s no longer hit the
   16 KB gamestate limit on big maps.
2. **Bot route limit per frame** (`code/botlib/be_aas_route.c`). When a door or
   button toggles routing areas, all portal caches are thrown away and every
   bot rebuilt its routes in the same frame, freezing the server for seconds
   on big maps. Now new route caches are limited per frame; a bot that would
   need one gets "no route" and retries next frame.
3. **`kickmsg <slot> "text"`** rcon command (`code/server/sv_ccmds.c`,
   `sv_client.c`): the kicked player sees the text in the disconnect dialog,
   everyone else only "was disconnected".

Build (Linux):

    git clone https://github.com/ioquake/ioq3.git && cd ioq3
    git checkout 87a99d18
    git apply ../ioq3-server.diff
    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_CLIENT=OFF \
        -DBUILD_RENDERER_GL1=OFF -DBUILD_RENDERER_GL2=OFF \
        -DBUILD_GAME_LIBRARIES=OFF -DBUILD_GAME_QVMS=OFF
    cmake --build build -j

License: GPL-2.0-or-later, like ioq3.
