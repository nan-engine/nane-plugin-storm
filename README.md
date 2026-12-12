# Thunderstorm for Nane

Schedules lightning over the cloud layer, flash strength and the delay until thunder.

Exports nane.weather.storm version 1 for Windows x64. Requires [clouds 1.0.0](https://github.com/nan-engine/nane-plugin-clouds).

## Install

Download the [1.0.0 package](https://github.com/nan-engine/nane-plugin-storm/releases/tag/1.0.0) and extract it.
In Nane 0.1.8 or Launcher 0.1.5, open **Project plugins → + Add plugin** and paste the extracted directory
under **Prebuilt DLLs**. Click **Import package**, review the binaries, enable **storm** and restart.
The package includes its dependencies. Only enable trusted native code.

## Build from source

Use the registry or Git URL in the same panel, then build and enable.
For a manual build with Visual Studio 2022 and CMake 3.22 or newer, run

~~~bat
cmake -S . -B build/windows-release -G "Visual Studio 17 2022" -A x64 -DNANE_PLUGIN_SDK=C:/nane/bin
cmake --build build/windows-release --config Release --target nane_plugin
~~~
