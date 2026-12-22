# NFS 2015 Chase Cam（异环 / NTE）

用 NFS 2015 的 Action Camera 替换异环的驾驶追车视角，并在漂移时提供前轮视觉反打。
本构建适配 **NTE 1.6.8 + Anomaly 3.2.1**，版本 **2.2.3**。

## 在 Anomaly 内安装（第三方插件源，推荐）

在游戏内打开 **Anomaly 插件平台** 面板：

1. 进入 **插件 → 第三方插件**，勾选“启用第三方插件”；
2. 在“添加插件源”里填入：

   ```text
   https://raw.githubusercontent.com/0SaltFish0/-NFS-/main/pluginmaster.json
   ```

3. 应用/保存后，到 **插件 → 可用** 刷新，找到 **NFS 2015 Chase Cam**，点“安装”；
4. 以后在 **插件 → 更新** 中更新。

> 如果访问 `raw.githubusercontent.com` 较慢，可以打开 GitHub 加速工具（如 Watt Toolkit / Steam++）后再试。

## 手动 / 一键安装（备用）

1. 下载仓库里的 `Nfs2015ChaseCam-2.2.3-nte168.zip`；
2. 完整解压到一个文件夹，双击 `安装-NFS2015追逐镜头.bat`：
   脚本会自动定位异环目录、备份旧文件、清理旧 ID 插件、复制并启用本插件；
3. 或手动把 `plugin.dll`、`manifest.json`、`locales` 解压到
   `<游戏>\Client\WindowsNoEditor\HT\Binaries\Win64\Anomaly\plugins\robineatcorn.nfs2015-chase-cam\`，
   然后在 Anomaly 插件列表勾选“NFS 2015 Chase Cam”。

> 注意：AnomalyLauncher 的 **模组 → 导入压缩包** 导入的是游戏模组（`.pak` / `.utoc` / `.ucas` / `.anomod`，进入 `HT\Content\Paks\~mods`），**不是 Anomaly 插件**。本插件不会从那里加载。

## 适配版本

| 项 | 值 |
|---|---|
| 游戏 | NTE 1.6.8，HTGame.exe 构建指纹 `nte-win64-8664-5969c31c-12110000-0bfd32bc` |
| Anomaly | 3.2.1，NTE profile hash `01e4cf15691f327cfe65fffaf6cece8ac3a5c44a51e6b8ebf9a6e01ab6f606c6` |
| 插件 ID | `robineatcorn.nfs2015-chase-cam` |
| 插件 ABI | Anomaly v1 |

其他游戏/Anomaly 版本会被插件的版本门禁拒绝并回退到游戏原相机。

## 本构建相对原版的修复

- 适配 NTE 1.6.8 / Anomaly 3.2.1：版本门禁、PC 视档与轮组偏移改为运行时反射解析；
- 修复 918 等镜像车轮在漂移时左侧轮毂消失；
- 新增“速度视野拉伸强度”（NFS 镜头（FOV）→ 自定义）与“速度 / 加速机位升高倍率”（机位几何 → 自定义），0.5 为减半；
- 所有滑条带数值输入框，可点击输入精确值；
- 明确“转弯视角拖拽”设置（镜头弹簧 → 转弯视角拖拽，原“正常偏航弹簧”）；
- **2.2.2**：修复位置弹簧在高弹簧值（如 24.7）与游戏相机更新率（约 18–25 Hz）下数值发散、镜头飞到数百米甚至数百万米外的问题；改用闭式临界阻尼积分，任意步长稳定（详见 `RELEASE-NOTES-2.1.8.md`）。
- **2.2.3**：修复 2.2.2 的 manifest.json 描述超过 Anomaly 插件清单 schema 的 512 字符上限、导致插件列表显示“包已拒绝”的问题（详见 RELEASE-NOTES-2.1.8.md）。

更多内容见 `使用说明.md` 与 `Nfs2015ChaseCam-2.2.3-nte168.zip` 内的说明。

## 来源与许可

- 原作者：RobinEatCorn（原仓库 `RobinEatCorn/Anomaly-nfs19-cam`，已归档）
- 许可：**AGPL-3.0-only**；源码见仓库里的 `Nfs2015ChaseCam-2.2.3-nte168-source.zip` 与 `LICENSE`
- 本构建为第三方社区适配，游戏或 Anomaly 更新后可能被版本门禁拒绝。
