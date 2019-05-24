# Building Ngine on Windows
This is the most well tested build type.

## Building with CMake
To build, you must have at least Visual Studio 2017 installed with relevant workloads. Once installed, run the VS command line and run the following:

```
mkdir build & cd build
cmake ..
cmake --build . --config <Debug or Release>
```
See the additional CMake options page for extra options.