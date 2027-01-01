# Level Thumbnails for Geometry Dash 2.2091

An unofficial port for Windows x64. The archive Level Thumbnails 2.6.1 by cdc, was used as the basis. The mod identifier, the original version number, and the settings keys were preserved. The build is marked as unofficial in the description and the About section.

## Compatibility

| Component | Build version |
| --- | --- |
| Geometry Dash | 2.2091 for Windows x64 |
| Geode SDK and loader | 6.2.0 |
| Geode CLI | 4.0.2 |
| Node IDs | 1.25.1 |
| ImagePlus | 1.2.3 |
| Argon | 2.0.1 |
| Eclipse Menu | 1.10.2, optional integration |

## What’s changed

- Level launch, pause button search, and checkpoint handling have been updated. After shooting, the positions of hidden objects are restored.
- Input fields, mouse wheel handling, action confirmation, and screenshot loading from paths containing Cyrillic characters have been updated.
- Cache, image validation, and level reopening handling have been updated. The original thumbnail service and quality settings have been preserved.
- Authorization uses the Argon 2 mod API. New ImagePlus and Eclipse Menu headers are enabled.

## Re‑building on Windows

You need Geode SDK 6.2.0 with the Geode.lib library for Win64, a configured Geode CLI profile, C++ tools from Visual Studio 2022 17.14 or newer, LLVM Clang 19 or newer, CMake, and Ninja. The GEODE_SDK variable must point to the SDK directory. To precisely select the game bindings, you can set GEODE_BINDINGS_REPO_PATH to the geode-sdk/bindings directory of commit a5dce6f769ca335e5bdbfb7e04b691cafb73d46c.

Run the commands from the mod.json directory in the x64 developer terminal.

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_CXX_SCAN_FOR_MODULES=OFF -DGEODE_DONT_INSTALL_MODS=ON -DGEODE_TARGET_PLATFORM=Win64
cmake --build build --parallel 4
python tests/verify_package.py build/cdc.level_thumbnails.geode
```

The finished package will appear in the build directory. The verification script requires Python 3.10 or later. Manual assembly via GitHub Actions for Windows without releasing the package has also been added.

## Verification and limitations

The supplied assembly was built using Clang 19 and LLD with the target platform x86_64-pc-windows-msvc, MSVC 14.44, and Windows SDK 10.0.26100. The package check covers the PE structure, the game manifest, connection points, and resources of three qualities. For test level 128, the server returned WebP in three sizes and thumbnail data. Launching on the Geometry Dash client and actions with the account were not checked.

## Sources and authorship

- [The original cdc project and contributors](https://github.com/Level-Thumbnails/level-thumbs-mod)
- [Syncroned proposal for the transition to Geode 6](https://github.com/Level-Thumbnails/level-thumbs-mod/pull/87), against which the API changes were compared.
- [Geode SDK 6.2.0](https://github.com/geode-sdk/geode/releases/tag/v6.2.0 )
- [GD Bindings 2.2091](https://github.com/geode-sdk/bindings/tree/a5dce6f769ca335e5bdbfb7e04b691cafb73d46c/bindings/2.2091 )
- [Node IDs](https://github.com/geode-sdk/NodeIDs ), [ImagePlus](https://github.com/prevter/ImagePlus ), [Argon](https://github.com/GlobedGD/argon )

The authors’ acknowledgments are saved in about.md. Notifications about libraries are located in resources/THIRD_PARTY.txt.
