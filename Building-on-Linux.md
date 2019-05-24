# Building Ngine on Linux (WIP)
This has not been thoroughly tested and so this is a broad guideline. Currently Linux builds are known to compile, but no builds have actually been tested officially.

## Building with CMake
To build, first ensure that your environment has full C++ 17 support, as Ngine requires C++ 17 standards.
Secondly, ensure that the required libraries are installed by running:

```
sudo apt install libasound2-dev mesa-common-dev libx11-dev libxrandr-dev libxi-dev xorg-dev libgl1-mesa-dev libglu1-mesa-dev
```

Then to build, run the following script:

```
mkdir build & cd build
cmake -DCMAKE_BUILD_TYPE=<Build Type: Release or Debug> ..
make
```
See the additional CMake options page for extra options.

## TODO's
- [ ] Need to add support for different platforms (i.e. Desktop, Android, etc.)