GodotXterm can be installed from the Godot Asset Library: <https://godotengine.org/asset-library/asset/1007>.

Alternatively, GodotXterm can be installed in two steps:
1. Add the [`addons/godot_xterm`](/addons/godot_xterm) directory to the `addons` directory of your Godot project.
2. Install GDNative binaries into `addons/godot_xterm/native/bin`.

The easiest way to obtain the GDNative binaries is to download them from the [Releases](https://github.com/lihop/godot-xterm/releases) page.
Download the zip archive named `libgodot-xterm-release.zip` and extract its contents into the `/addons/godot_xterm/native/bin` directory of your project.
After this your `addons/godot_xterm/native/bin` directory should contain the following files:
- `libgodot-xterm.javascript.32.wasm`
- `libgodot-xterm.linux.32.so`
- `libgodot-xterm.linux.64.so`
- `libgodot-xterm.osx.64.dylib`
- `libgodot-xterm.windows.32.dll`
- `libgodot-xterm.windows.64.dll`

Debug builds are also available on the [Releases](https://github.com/lihop/godot-xterm/releases) page if required.
If you prefer to compile the binaries yourself or want to modify the GDNative libraries see the section on [Building from Source](Building-from-Source).
