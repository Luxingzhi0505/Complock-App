# CompLock 简体中文版

这是基于 [CompLock v0.1.0](https://github.com/jcStanii/Complock-App) 的非官方简体中文版本，用于安装和更新 Deadlock 的 [CompLock 模组包](https://deadlockconfig.com/)。你可以选择 HUD、视野和性能优化模组，并单独或一次性更新它们。

**[下载 Windows 简体中文版](https://github.com/Luxingzhi0505/Complock-App/releases/download/zh-cn-0.1.0/CompLock-ZH-CN.exe)** · [发布页面及校验文件](https://github.com/Luxingzhi0505/Complock-App/releases/tag/zh-cn-0.1.0) · [上游项目](https://github.com/jcStanii/Complock-App)

下载后运行 `CompLock-ZH-CN.exe`，无需安装程序或管理员权限。使用前请关闭 Deadlock，并检查**游戏文件夹**；如果路径不正确，点击**更改**并选择 Deadlock 文件夹。选择所需选项后点击安装。

本汉化版目前发布 Windows 可执行文件。模组名称、文件路径和技术标识保留原文；在线数据更新后新增或更改的文案可能暂时显示英文。

## 更改或移除模组包

- **应用**：保存选择的更改。
- **更新**：更新单个模组；**全部更新**：安装模组包中所有可用更新。
- **更多 → 从游戏中移除 CompLock**：移除 CompLock 文件并恢复备份的设置。之后由你修改过的文件会被保留。

## 程序会更改什么

| 位置 | 操作 |
| --- | --- |
| `game/citadel/addons/` | 将所选模组安装到空闲的 VPK 槽位，并仅移动 CompLock 自己的文件以保持加载顺序。 |
| `game/citadel/gameinfo.gi` | 应用模组包的引擎设置，并保留已有模组搜索路径。 |
| `video.txt` | **推荐视频设置**将此电脑上 Steam 账户的画质设为低、渲染比例设为 100%。如需保留原有设置，请在安装前关闭此选项。分辨率和窗口模式不变。 |
| `%LOCALAPPDATA%\CompLock-Rust\` | 存储游戏文件夹路径、日志和缓存的模组包数据。 |

CompLock 会在修改设置前创建备份，备份文件位于原文件旁，文件名带有 `.complock-bak` 后缀。

## 验证下载文件

Windows 可执行文件未签名，可能触发 SmartScreen 警告。可以在 PowerShell 中运行以下命令，并将输出与[同一发布页面](https://github.com/Luxingzhi0505/Complock-App/releases/tag/zh-cn-0.1.0)的 `SHA256SUMS-ZH-CN.txt` 比较：

```powershell
Get-FileHash .\CompLock-ZH-CN.exe -Algorithm SHA256
```

## 从源码构建

安装 [Rust](https://rustup.rs/)，在源码目录中运行：

```shell
cargo build --release --locked
```

生成的程序位于 `target/release/`。

## 隐私与许可

程序不使用账户、遥测或分析功能。CompLock 从 [deadlockconfig.com](https://deadlockconfig.com/) 获取模组包更新，并在更改游戏文件前验证签名数据和每个下载文件。

上游作者：[jcStanii](https://github.com/jcStanii)。本项目遵循 [MIT 许可证](LICENSE)。
