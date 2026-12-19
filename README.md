<p align="center"><img src="logo.png" alt="WorldDL" width="160"></p>

# WorldDL

English | [简体中文](README.zh-CN.md) · [CodeOfCraft](https://github.com/CodeOfCraft) · [Discord](https://discord.gg/NyjNnuG2Rc)

WorldDL saves chunks received by the Minecraft Bedrock client as a local world.

**Supported setup** · Windows x64 · Minecraft Bedrock 26.60.5 (LeviLauncher `1.26.60.05`) · LeviLamina 26.60.14 client (`bedrockdata 26.60.5-client.22`).

## Install and use

1. Install [LeviLamina for the client](https://lamina.levimc.org/user_guides/install_on_client/).
2. Build from source or download a package for your client version from [Releases](https://github.com/CodeOfCraft/WorldDL/releases). Copy the whole `WorldDL` folder into the game’s `mods` folder.
3. Join a world or server, run `/wdl start "World name"` in chat, and explore. Run `/wdl stop` and wait for confirmation before exporting.

`/wdl` or `/wdl status` shows progress and the output path. `/wdl save` writes loaded chunks and keeps the session open. Commands run on the client and require no server permissions.

## Export

Worlds are saved under `mods/WorldDL/data/worlds/`. After stopping, copy the world folder into `minecraftWorlds`, or run the export script with PowerShell 7 and open the resulting `.mcworld` in Minecraft.

```powershell
pwsh -File scripts/Export-World.ps1 -WorldPath "C:\path\to\wdl_<timestamp>"
```

WorldDL saves received blocks, biomes, heightmaps, and block entities. Missing Overworld terrain stays empty. Exports exclude entities, inventories, and packs. Container contents depend on what the server sends.

## Build and test

Use Windows x64, Visual Studio C++ build tools, the Windows SDK, LLVM/clang-cl 22, xmake 3.0+, Git, and PowerShell 7. The build outputs `bin/WorldDL/`. Tests also require CMake 3.24+.

```powershell
pwsh -File scripts/Build.ps1
cmake -S tests -B build/tests -A x64
cmake --build build/tests --config Release --parallel
ctest --test-dir build/tests -C Release --output-on-failure
pwsh -File tests/ExportWorldTests.ps1
```

In Minecraft, test capturing chunks, changing blocks, switching dimensions, stopping or disconnecting, and importing the saved world.

[Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [CC0-1.0](LICENSE) · [Dependency notices](NOTICE.md)
