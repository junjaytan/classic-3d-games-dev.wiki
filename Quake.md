# Qwasm

WebAssembly port of quake

* repo: https://github.com/GMH-Code/Qwasm

## Compiling

On Windows:

* Use msys UCRT64
* Enscripten should be installed via their sdk (see [docs](https://emscripten.org/docs/getting_started/downloads.html), not via pacman. If you install via pacman, compilation will hang.
* the `id1/` pak files from Quake are case-sensitive on windows, so they should be kept in the casing in which they appear in the full game, i.e., uppercase.