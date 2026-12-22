# 2.1.8 / 2.1.9 / 2.2.0 / 2.2.1 / 2.2.2 / 2.2.3 — NTE 1.6.8 / Anomaly 3.2.1 兼容修复

## 2.2.3

- 修复 2.2.2 包在 Anomaly 3.2.1 显示“包已拒绝”的问题：`manifest.json` 的 `description`
  追加位置弹簧修复说明后达到 610 字符，超过 Anomaly 插件清单 schema 的 512 字符上限，
  清单校验返回 `InvalidManifest`，插件被标记为 rejected。现已把该字段恢复为原长度
  （486 字符），位置弹簧修复与其余内容不变。
- 如果你已经装过 2.2.2，请更新到 2.2.3，或在插件列表删除旧目录后重新安装；旧 2.2.2 ZIP
  已从仓库移除。

## 2.2.2

- 修复**镜头位置弹簧**的数值发散：原实现用“先更新速度、再更新位置”的离散欧拉步，稳定要求
  `w * dt < 约 0.83`。界面允许位置弹簧调到 30，而相机在场景视图阶段以约 18–25 Hz 推进
  （卡顿时更低）；实测配置 `positionSpring = 24.738` 在 20 Hz 下每个更新步都会放大误差，
  镜头会从车后约 5 m 迅速飞到数百米，甚至 5,800,000 m 外，画面只剩天空或城市俯视。
- 改为临界阻尼弹簧的**闭式解**（`exp(-w*dt)`），对任意步长和弹簧速度都稳定，60 fps 下
  手感与原来一致。
- 新增回归测试：`positionSpring = 24.7 / 30`，`dt = 1/25、1/20、1/18、0.1`，要求镜头偏移
  保持有界并收敛到车辆；旧实现会在第一个组合直接失败（偏移约 `9.5e18 m`）。

## 2.2.1

- 修复数值输入框被窗口右边缘裁掉的问题：按宿主文字测量结果为主滑条预留“标签 + 数值框”的宽度；
  放不下时把数值框换到下一行，不再超出内容区。
- 数值框改用 `input_text` 自管缓冲，显示 `%.6g`（不再显示 `%.17g` 的长尾浮点噪声），点击即可输入，
  失焦后按当前值刷新；输入内容按合法数字解析并按各滑块范围夹取。
- 明确“左右转弯时视角拖拽”的对应设置：`镜头弹簧 → 转弯视角拖拽（正常偏航弹簧）`，数值越小拖得越久、
  越大跟得越紧（`yawSpring`，默认 5.4）。

## 2.2.0

- 新增 **速度 / 加速机位升高倍率**（`speedHeightScale`，Rig 分组 → 自定义，0–2）：只缩放
  高速时相机基础高度与注视点高度的上升量（原版 `speed_rest_height` / `speed_look_height`
  与静止值的差），以及加速时的抬升量（`acceleration_up`）；0.5 即把“向上拉伸”减半，
  0 则高速/加速时不再抬升，1.0 为原版。刹车时的下降不受影响。
- 所有滑条右侧新增 **数值输入框**：点击即可输入精确数值（可超出滑块步进精度），
  范围仍按各自的最小/最大值夹取；输入后与拖动滑块一样立即生效并保存。宿主未提供
  `input_double` 时自动退回原来的纯滑条界面。
- 设置 schema 同步新增 `speedHeightScale` 键；旧文档缺少该键时按 1.0 处理。

## 2.1.9

- 新增“速度视野拉伸”可调项：**NFS 镜头（FOV）** 分组切到 **自定义** 后可调
  `speedFovScale`（0–2，1.0 为 NFS 2015 原版）。它只缩放“高于基础 FOV 的速度增量”，
  基础 FOV 默认值不变；0.5 即把高速时的视野拉伸减半，0 则视野不随速度变化。
- 配置文档新增键 `speedFovScale`（schema 同步）；旧文档缺少该键时按 1.0 处理，
  旧文档的 NFS 镜头分组仍推断为“默认”。


基于原作者 2.1.2（NTE 1.5.14 / Anomaly 3.1.2）的本地修复构建。相机模型、FOV、镜头行为与原作者版本一致；2.1.4–2.1.7 的临时诊断与实验性相机改动均已撤回。

## 适配 NTE 1.6.8 与 Anomaly 3.2.1

- 版本门禁白名单新增本构建：
  - HTGame.exe 构建指纹 `nte-win64-8664-5969c31c-12110000-0bfd32bc`
  - Anomaly NTE profile hash `01e4cf15691f327cfe65fffaf6cece8ac3a5c44a51e6b8ebf9a6e01ab6f606c6`
  - 未知游戏/Anomaly 版本仍为 fail-closed。
- PC 视档块（`CurrentCameraViewMode` / `AvailableCameraViewModeInstances` /
  `LimitManualToggleCameraViewCnt` / `ToggleCooldownDuration` /
  `ToggleCacheWindowDuration` / `VehicleSelfieCineCameraComponent`）和轮组数组
  （`FrontWheels` / `RearWheels`）不再依赖会过期的硬编码偏移：新增
  `src/reflection_layout.cpp`，在运行时从 `UClass::PropertyLink` 按属性名与类型解析，
  并用 `PropertyLink` 文本校验；解析失败时回退到游戏原视角，不会读错布局。
- 1.6.8 的旧偏移会使 PC 视档解析为受保护/电影状态、前轮反打几何不可用；这是本次修复的主因。

## 修复漂移时左侧轮毂消失（918 等使用镜像车轮的车辆）

- 进入漂移后插件会冻结游戏的车轮动画，并用自己合成的 `RelativeRotation` 驱动车轮。
- 原合成只写入“转向 × 滚动”，丢掉了车轮组件上的静态基旋转：镜像侧的轮毂通过绕轮轴的
  180° 基旋转让轮毂正面朝外，丢失后单面渲染的轮毂背向相机被剔除，轮胎却仍可见。
- 现在按 `steer × base × roll`（前轮）与 `base × roll`（后轮）合成，保留静态基旋转；
  转向角、轮轴方向与滚动方向不变。`tests/wheel_steer_test.cpp` 增加对应测试。

## 文件与测试

- 新增/修改：`src/reflection_layout.cpp`、`src/internal.hpp`、`src/state.hpp`、
  `src/constants.hpp`、`src/view_mode_cycle.cpp`、`src/wheel_steer.cpp`、
  `wheel_steer.hpp`、`tests/wheel_steer_test.cpp`、`manifest.json`、`plugin.cpp`。
- 版本 2.1.8；`ctest` 10/10 通过。
- 正常运行前请在插件设置“高级”里保持 `diagnosticTrace` 关闭（默认关闭）。

## 许可

AGPL-3.0-only。原作者 RobinEatCorn；本修复构建同样以 AGPL-3.0-only 发布，
随包附带 `LICENSE` 与对应源码。
