# Building Ngine on Linux (WIP)
This has not been thoroughly tested and so this is a broad guideline. Currently Linux builds are known to compile, but no builds have actually been tested officially.

## Building with CMake
To build, first ensure that your environment has full C++ 17 support by running the following commands, as Ngine requires C++ 17 standards. To achieve this, we recommend the use of G++ 9, as that has better std::filesystem support. This installs this too

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install build-essential g++-9 xorg-dev libglu1-mesa-dev
```

Secondly, ensure that the required libraries are installed by running:

```
sudo apt install libasound2-dev mesa-common-dev libx11-dev libxrandr-dev libxi-dev xorg-dev libgl1-mesa-dev libglu1-mesa-dev
```

Then to build, run the following script:

```
mkdir build & cd build
cmake -DCMAKE_BUILD_TYPE=<Build Type: Release or Debug> -DCMAKE_CXX_COMPILER=/usr/bin/g++-9 ..
make
```
See the additional CMake options page for extra options.