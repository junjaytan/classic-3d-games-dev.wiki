# OpenJKDF2

- instructions here aren't accurate anymore for building windows binary on windows or ubuntu: https://github.com/shinyquagsire23/OpenJKDF2/blob/master/BUILDING.md
  - Visual Studio 2022 runs into c compilation errors. I think it needs to use a non MSVC compiler, but there's no specific instructions in the readme
  - Also doesn't work for me on mingw64 running on msys. Ran into zlib and protobuf errors which may not be the root cause, since the required libraries exist
- I was able to compile the windows 64 build on ubuntu 24.04.3 LTS running on Windows Subsystem for Linux (WSL)
  - Seems to need a few additional dependencies not mentioned there (and may be others as well, don't remember all I did):
    - libcurl: `sudo apt install libcurl4-openssl-dev`
    - OpenAL: `sudo apt-get install libopenal-dev`
  - The `build_win64.sh` script could never succeed. Because jobs are running in parallel, there's no consistent single failure, but it runs into a variety of OpenAL, OpenAL pipewire, and maybe some other failure.
  - Instead, I manually ran the cmake and make commands in the github action: https://github.com/shinyquagsire23/OpenJKDF2/blob/master/.github/workflows/win64.yml