# BetterYuanshen

原神自动剧情工具：Win32 + C++20，MinGW 构建，**零第三方依赖**（视觉算法自实现，PNG 走系统 WIC），产物为 ~1 MB 单文件 exe。

核心约束：**不要引入任何第三方库**（OpenCV、vcpkg 等），单文件、无运行时依赖是本项目的设计目标。

## 构建与验证

工具链：MinGW g++ 13+（含 `windres`）+ GNU Make。无 CMake、无 CI、无单元测试框架。

```bash
make              # 正式版 -> release/BetterYuanshen.exe
make dev          # 开发版 -> build/dev/BetterYuanshen.exe（调试/自检都用它）
make cv-test      # 视觉算法自检（模板匹配 / HSV / 连通域 / 工作线程 COM）
make capture-test # 截图管线自检
make ui-preview   # 离屏渲染界面 -> docs/ui-preview.png
make run          # 构建并启动开发版
```

- **正式版清单是 `requireAdministrator`，普通终端里启动会被系统拒绝**。所有自检/运行目标（`cv-test` / `capture-test` / `ui-preview` / `run`）都自动走开发版（asInvoker）。
- 没有测试套件，改视觉/识别逻辑后的验证手段就是上面几个自检目标，外加离线验证：
  `build/dev/BetterYuanshen.exe --detect-image 截图.png`（对真实游戏截图跑底部指示器识别，输出 `.detect.txt` 与紫框标注图，不需要开游戏）。
- `make clean` 会 `rm -rf build release`——两个目录都未入库（.gitignore），删了重编即可，但不要误以为 release/ 里有需要保留的东西。

## 易踩的坑（README 第八节有完整记录）

- **工作线程必须自行 `CoInitializeEx`**：引擎在 `std::thread` 上跑，WIC 解码 PNG 依赖线程 COM。漏了会「离线测试全过、实机识别分数恒为 0」。`make cv-test` 有专项验证。
- **F12 不能用 `RegisterHotKey`**（Windows 保留给内核调试器），用 `WH_KEYBOARD_LL` 钩子；钩子回调里禁止耗时操作，只 `PostMessage` 给主窗口。
- **`LoadImage` 是 Windows 宏**，自定义方法不能叫这个名字（本项目用 `Image::LoadFromFile`）。
- **MinGW 用 `wWinMain` 入口必须 `-municode`**，否则链接报 `undefined reference to WinMain`。
- DXGI：空帧要判 `LastPresentTime.QuadPart == 0 && AccumulatedFrames == 0`；`D3D11CreateDevice` 传显式 adapter 时 `DriverType` 必须是 `D3D_DRIVER_TYPE_UNKNOWN`；FeatureLevel 请求 11_1 可能 `E_INVALIDARG`，需退回 11_0。
- **缩放系数按 `clientWidth / 1920.0` 单值计算，隐含 16:9 假设**。非 16:9 下底部指示器搜索区会越界漏检——这是已知未实现项（缺真实非 16:9 截图无法离线验证），不要顺手"修复"。

## 资源与模板

- 识别模板（`assets/1920x1080/*.png`）通过 `resources/templates.rcinc` 编成 exe 内 RCDATA；运行时先找 `<exe目录>\assets\1920x1080\`，找不到回退内嵌资源。**新增/改名模板必须同步 `templates.rcinc` 和 `resource.h`**。
- 版本号在 `resources/version.rcinc`（正式版与开发版 rc 共用）。

## 代码约定

- C++20，跨编译器写法（自实现 `util/ComPtr.h`，不用 MSVC 专有 `<wrl/client.h>`）。
- 全链路 UTF-8：源码 `-finput-charset=UTF-8`、`windres --codepage=65001`；`.gitattributes` 强制 LF。
- 代码注释与 UI 文案均为中文（与现有代码一致）；日志线程安全，落盘 `log/app_yyyyMMdd.log`。
- 布局坐标一律经 `Dp()` 按 DPI 缩放（PerMonitorV2），窗口禁止缩放。
