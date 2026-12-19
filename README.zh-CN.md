<p align="center"><img src="logo.png" alt="WorldDL" width="160"></p>

# WorldDL

[English](README.md) | 简体中文 · [CodeOfCraft](https://github.com/CodeOfCraft) · [Discord](https://discord.gg/NyjNnuG2Rc)

WorldDL 将 Minecraft 基岩版客户端收到的区块保存为本地世界。

**支持环境** · Windows x64 · Minecraft 基岩版 26.60.5（LeviLauncher `1.26.60.05`）· LeviLamina 26.60.14 客户端（`bedrockdata 26.60.5-client.22`）。

## 安装与使用

1. 安装 [LeviLamina 客户端](https://lamina.levimc.org/user_guides/install_on_client/)。
2. 从源码编译，或在 [Releases](https://github.com/CodeOfCraft/WorldDL/releases) 下载匹配客户端版本的包。将整个 `WorldDL` 文件夹放入游戏的 `mods` 目录。
3. 进入世界或服务器，在聊天栏执行 `/wdl start "世界名称"`，然后探索要保存的区域。导出前执行 `/wdl stop` 并等待成功提示。

`/wdl` 或 `/wdl status` 查看进度和输出路径。`/wdl save` 保存已加载区块并继续下载。命令在客户端运行，无需服务器权限。

## 导出

存档位于 `mods/WorldDL/data/worlds/`。停止下载后，将整份存档复制到 `minecraftWorlds`，或用 PowerShell 7 打包，再用 Minecraft 打开生成的 `.mcworld` 文件。

```powershell
pwsh -File scripts/Export-World.ps1 -WorldPath "C:\path\to\wdl_<时间戳>"
```

WorldDL 保存客户端收到的方块、生物群系、高度图和方块实体。未下载的主世界地形保持空白。实体、背包和资源／行为包不会导出，容器内容取决于服务器发送的数据。

## 构建与测试

构建需要 Windows x64、Visual Studio C++ 构建工具、Windows SDK、LLVM/clang-cl 22、xmake 3.0+、Git 和 PowerShell 7，输出位于 `bin/WorldDL/`。测试另需 CMake 3.24+。

```powershell
pwsh -File scripts/Build.ps1
cmake -S tests -B build/tests -A x64
cmake --build build/tests --config Release --parallel
ctest --test-dir build/tests -C Release --output-on-failure
pwsh -File tests/ExportWorldTests.ps1
```

在游戏内验证区块捕获、修改方块、切换维度、停止下载或断开连接，以及导入存档。

[参与贡献](CONTRIBUTING.md) · [更新日志](CHANGELOG.md) · [CC0-1.0](LICENSE) · [依赖声明](NOTICE.md)
