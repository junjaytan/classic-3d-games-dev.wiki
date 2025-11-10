# Qwasm

WebAssembly port of quake

* repo: https://github.com/GMH-Code/Qwasm

## Compiling

### On Windows

* Use msys UCRT64
* Enscripten should be installed via their sdk (see [docs](https://emscripten.org/docs/getting_started/downloads.html), not via pacman. If you install via pacman, compilation will hang.
* the `id1/` pak files from Quake are case-sensitive on windows, so they should be kept in the casing in which they appear in the full game, i.e., uppercase.

If building [hardware-rendered Qwasm](https://github.com/GMH-Code/Qwasm/tree/master?tab=readme-ov-file#building-hardware-rendered-qwasm-on-linux), some things to be aware of running in msys MinGW include:

- You will need to compile gl4es to be able to include it (AFAIK there are no precompiled libraries available?)
  - the emsdk provides emcmake as a bat file, so when following the [gl4es compilation notes](https://github.com/ptitSeb/gl4es?tab=readme-ov-file#compiling) for emscripten you'll need to `emcmake.bat cmake...` instead of just `emcmake cmake...`
  - additionally, just running it will probably not create the makefile because cmake is choosing a generator incompatible with `make` (e.g., Visual Studio). You should also explicitly tell it to generate Unix Makefiles: `emcmake.bat cmake ... -G "Unix Makefiles"`
  - The compiled output is then in `gl4es/lib`