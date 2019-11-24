# Building Ngine on Linux (WIP)
This has not been properly reviewed since the removal of std::filesystem. The requirements here are greater than that you require. This will be updated once the features/old-todos branch is merged.

## Building with CMake
To build, first ensure that your environment has full C++ 17 support by running the following commands, as Ngine requires C++ 17 standards. On Linux, Ngine must be built using GCC-8 or later, other compilers such as clang are currently untested.

```
sudo apt-get update
sudo apt-get install build-essential g++-8 xorg-dev libglu1-mesa-dev
```

Secondly, ensure that the required libraries are installed by running:

```
sudo apt install libasound2-dev mesa-common-dev libx11-dev libxrandr-dev libxi-dev xorg-dev libgl1-mesa-dev libglu1-mesa-dev
```

Then to build, run the following script:

```
mkdir build & cd build
cmake -DCMAKE_BUILD_TYPE=<Build Type: Release or Debug> -DCMAKE_CXX_COMPILER=/usr/bin/g++-8 ..
make
```
See the additional CMake options page for extra options.