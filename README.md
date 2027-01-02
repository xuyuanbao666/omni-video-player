<h1 align="center">Omni Player · 跨平台视频播放器</h1>

<p align="center">从本地文件或网络地址开始播放。用 Flutter 与 media_kit 管理视频画面、字幕、音轨和队列。</p>

<p align="center">
  <a href="https://github.com/xuyuanbao666/omni-video-player/releases/tag/v0.4.1">下载 v0.4.1</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">版本记录</a> &nbsp;·&nbsp; <a href="https://github.com/xuyuanbao666/omni-video-player/actions/runs/52451494000">六平台检查</a> &nbsp;·&nbsp; <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/xuyuanbao666/omni-video-player/releases/tag/v0.4.1"><img src="docs/readme/playback.svg" width="100%" alt="桌面与移动端的播放布局示意。视频画面与拖动进度条分开显示。"></a>
</p>

## 下载时先看版本

**公开发布版是 [v0.4.1](https://github.com/xuyuanbao666/omni-video-player/releases/tag/v0.4.1)，默认分支的 [项目版本](pubspec.yaml) 为 0.5.0。** 上图是布局示意。新控制条与锁屏改动见 [界面与播放验证](https://github.com/xuyuanbao666/omni-video-player/pull/6)，不要用源码版本号判断下载包里的功能。

| 平台 | 在 v0.4.1 中选择 | 使用提示 |
| --- | --- | --- |
| Android | `OmniPlayer-Android-universal-test.apk` | 也有三种 ABI 分包。测试签名不同可能无法覆盖安装，卸载前先备份 |
| Windows | x64 安装程序或 portable ZIP | 未签名。便携版解压后保留同目录文件 |
| macOS | arm64 DMG | Apple Silicon 构建，未公证 |
| Linux | x64 tar.gz | 需要系统提供 GTK 和 libmpv 等依赖 |
| iOS | unsigned-app ZIP | 内含未签名的 Runner.app，无法直接装入真机 |
| Web | Web ZIP | 解压到 HTTP(S) 静态站点，解码取决于浏览器 |

同页提供 `SHA256SUMS.txt`，可核对下载文件。首次使用先打开一个本地视频，拖动进度条后松手跳转，再切换全屏。网络播放需选择有权访问的媒体地址。

## 播放与媒体库

- 可以选择本地音视频文件或添加 HTTP(S) 地址。队列支持切换、移除和清空，播放区支持倍速、循环、静音与全屏锁定。
- 原生端用 media_kit 解码。Web 受浏览器编码、跨域与混合内容策略限制，本地临时地址在页面刷新后需要重新选择。
- Android 支持系统画中画入口，具体能力取决于设备。其他平台不保证有系统级画中画。DRM、投屏和离线下载尚未实现。

## 从源码运行

[六平台构建记录](https://github.com/xuyuanbao666/omni-video-player/actions/runs/52451494000) · [Android 模拟器播放与转屏检查](https://github.com/xuyuanbao666/omni-video-player/actions/runs/52451494000/job/162264957563)

本次构建验证了竖屏播放、横屏全屏、锁定与解锁、退出后恢复竖屏。普通检查使用测试签名，未执行正式证书签名或覆盖升级测试。

安装 Flutter stable（建议 Flutter 3.38 或更新版本）、Python 3、对应平台 SDK。该源码包采用按需生成官方平台 runner 的方式，运行前请生成目标平台的工程。

```sh
python scripts/bootstrap.py
flutter analyze
flutter test
flutter run -d chrome
```

第一次构建前先运行 `flutter doctor`，确认所需目标的工具链已经就绪。生成平台工程后，再核对权限与构建设置。

| 平台 | 环境 | 构建命令 |
| --- | --- | --- |
| Windows | Windows 主机、Visual Studio C++ 桌面工作负载 | `flutter build windows` |
| macOS | Mac、Xcode、CocoaPods | `flutter build macos` |
| Linux | Flutter 桌面依赖和 libmpv，Ubuntu 可用 `libmpv-dev` 和 `mpv` | `flutter build linux` |
| Android | Android SDK | `flutter build apk --split-per-abi` |
| iOS | Mac、Xcode、CocoaPods。发布前还需要签名 | `flutter build ios --no-codesign` |
| Web | 支持的浏览器和 Flutter Web 工具链 | `flutter build web --release` |

只需要单个平台时，可以运行 `python scripts/bootstrap.py --platform windows`，目标也可换成 `android`、`macos`、`linux`、`ios` 或 `web`。

## 源码与验证边界

[播放器入口](lib/main.dart) · [媒体库](lib/media_library.dart) · [历史记录](lib/playback_history.dart) · [测试](test/) · [版本记录](CHANGELOG.md)

[平台构建工作流](.github/workflows/release.yml) 在开发分支代码更新或手动触发时执行。仅修改 README 不会自动生成新版安装包。合并前的构建、内部候选包和 Releases 有各自的验证范围。模拟器播放通过仍需在目标真机上核对解码、音轨与转屏。

<details>
<summary>版本演进与已知平台差异</summary>

### v0.2.0 新功能

- 内嵌字幕轨道选择、关闭/自动字幕与本地 UTF-8 SRT/VTT/ASS/SSA 文件（上限 2 MiB，实际格式支持由播放引擎决定，Web 支持有限）。
- 本地播放历史（最多 100 条），支持删除、清空、关闭历史和断点续播。临时 Blob/content 地址以及带查询参数、片段或用户信息的网络地址不保存。本地媒体路径失效时需重新选择。
- 保存当前帧为 PNG 时，桌面端使用保存对话框，移动端/Web 使用系统分享或下载能力。浏览器 CORS、视频引擎和设备限制可能导致截图不可用。截图不保证包含字幕。
- 更改硬件加速设置后，原生端重启生效，Web 由浏览器控制。
- Android 8.0+ 受支持设备可尝试系统画中画。桌面端提供应用内精简模式，窗口层级不变。iOS/macOS/Web/Linux/Windows 系统级画中画仍待实现和验证。
- 新增历史解析、容量、续播、隐私规则测试。所有平台实际体验仍需真机测试。

### v0.3.0 专业播放器开发版

- 响应式播放器、深浅主题、中英文切换、媒体库与队列切换。
- 导入文件或桌面授权目录（扫描上限 1000 个媒体文件，忽略符号链接），收藏、搜索、排序、删除。最多保存 2000 项。Web 临时地址仅会话内有效。移动端文件路径受系统访问权限限制，失效时重新导入。媒体图标为占位图，尚未生成真实缩略图。
- 双击左/右快退快进。横滑预览进度，右侧上下滑调音量，左侧上下滑调画面暗度（非系统屏幕亮度），长按 2 倍速。键盘 Space、方向键、M、F、S 控制播放。音轨切换、原比例/裁剪/拉伸、沉浸式界面。桌面沉浸模式仅改变应用内布局，系统窗口大小不变。
- 启动时可检查 GitHub 最新正式版，可关闭。手动检查及打开发行页面，不自动下载或安装。只在检查更新时访问固定 GitHub API。
- feature/v0.3.0 分支推送后执行六平台 CI、保存 Actions Artifacts，不自动发行。自 v0.3.1 起采用独立的校验发布工作流，不因合并重复构建。
- 新增媒体库、版本比较、隐私规则单元测试。真机体验与签名仍待验证。

### v0.3.1 玻璃 UI

应用内默认启用磨砂玻璃风格，包含半透明圆角面板、柔和渐变背景与玻璃控制栏。深浅色主题均支持。设置中可以关闭磨砂玻璃效果以减少渲染开销。模糊范围限制在界面面板，不模糊视频纹理。不读取系统壁纸，不提供系统窗口级透明。实际性能与各平台视觉表现需真机验证。

### v0.4.0 极简玻璃界面

- 新的应用内 Omni 标志、轻量入场动画（遵循系统减少动画设置）、悬浮播放控制栏，播放时 4 秒无操作隐藏，触摸或鼠标移动恢复。高级播放选项集中在菜单。移动端独立播放器/媒体库/队列导航，桌面端双栏布局。
- 媒体库网格/列表、收藏标记、进度展示。真实缩略图仅在本地已导入视频播放时尝试截图生成，不后台解码未播放文件、不上传。缓存最多 24 张、每张不超过 64 KiB。关闭缩略图设置会清空缓存。浏览器临时文件与网络地址不缓存。不支持截图的媒体显示占位图。
- 可选视频动态取色从本地缓存的真实视频帧取样，不获取壁纸或系统颜色。分类设置（外观、播放、隐私与更新）。玻璃风格为 Flutter 模拟，作用范围限于应用内部。启动器图标尚未替换。各平台视觉及性能仍需真机测试。

### v0.4.1 播放体验修复

- 强制播放器填满可用宽度。手机竖屏采用横向 16:9 播放区，未播放时显示简洁封面、文件/链接入口及最近播放，并保持画面宽度。
- 滑块独立局部刷新，只在松手时 seek。视频纹理 widget 保持稳定，拖动时暂停控制栏自动隐藏、缩略图截图及瞬时缓冲提示。解码器/网络跳转仍可能短暂等待，真机验证后才能判断闪屏是否完全消失。
- Android/iOS 显式选择自动、横屏、竖屏。手机全屏请求横屏，退出恢复原方向策略。系统或大屏窗口可能限制方向/系统栏控制。
- Android 同时构建通用 APK 与三种 ABI APK，增加签名校验、Android 模拟器安装/启动检查。通用包为测试签名，更新前请备份。不同构建密钥可能需要卸载旧版。真机测试仍需执行。

### v0.5.0 简洁播放界面

- 竖屏及普通窗口的控制条独立放在视频下方，时间与细进度条同一行。横屏全屏使用轻薄底部黑色渐变，点击视频切换显隐，播放时按设置自动隐藏。
- 全屏纯黑背景，遵循原视频比例。锁定后禁用触控和播放快捷键，保留解锁按钮，返回键可解除。普通模式顶部保留一个旋转入口，可快速调整倍速、比例、循环、字幕、音轨及队列。
- 保留 v0.4.1 已验证的松手跳转、独立滑块状态与稳定视频纹理，用户反馈闪屏已修复。Android 真机跨型号与实际播放仍需验证。
- Android 播放检查在独立的 Android 14 模拟器任务上运行，使用构建任务上传的通用 APK。通过系统文件选择器打开合成测试视频，检查竖屏播放、横屏全屏、锁定与解锁以及退出全屏后恢复竖屏。截图和失败诊断见 Actions 的 `android-ui-smoke` 归档。
- Android 模拟器启用硬件加速时，使用 MediaCodec 直接输出到视频 Surface，绕过模拟器的 EGL 黑屏问题。此路径上的播放器内截图、字幕合成和缩略图生成受播放引擎限制。[media_kit 上游问题](https://github.com/media-kit/media-kit/issues/1343)

</details>

<details>
<summary>维护者参考 · Android 固定签名候选包</summary>

开发分支、PR 和常规测试使用测试签名。固定签名只在 `main` 手动运行 **Six-platform build and release** 且勾选 `sign_android` 时启用。签名模式在六平台构建及 Android 播放检查通过后，生成独立的 `signed-android-candidates`，不发布预览版、不更新 Releases。未勾选时，在 main 手动运行沿用原有的测试预览发布流程。

### 首次配置

仓库所有者在可信电脑上准备 Python 3.9+、JDK 和已登录的 GitHub CLI。先确认是否已有发布私钥。已有证书要沿用原密钥，切勿为覆盖更新另建密钥。首次设定时，使用仓库外的私有路径，确认指纹并将密钥和密码分别备份。

```sh
python scripts/setup_android_signing.py --keystore "$HOME/omni-release.p12"
```

脚本使用本机交互输入，经 `gh` 设置 `OMNI_ANDROID_KEYSTORE_B64`、`OMNI_ANDROID_KEYSTORE_PASSWORD` 和 `OMNI_ANDROID_CERT_SHA256`。已有配置会阻止覆盖。上传中断时用原密钥补齐缺项，不要把密钥或密码发到聊天、日志、工单或仓库中。

### 签名与升级检查

- 缺少配置、指纹不匹配或四种 APK 不完整时，签名任务失败，不会用测试签名代替。候选包附证书指纹及 SHA-256 校验文件。
- 首次迁移只用校验过原始 SHA-256 的 v0.4.1 通用 APK 重新签名作为内部测试样本。此测试无法证明旧公开版能原地更新。后续版本使用上一个正式发布的同证书通用包。
- 通用版构建号从 5007 开始递增。升级测试用 `adb install -r`，验证版本号增长、首次安装时间不变以及升级后能启动。不同 ABI 分包的版本号可能有偏移，升级时请保持包型一致。
- 在所有者配置证书并通过签名、升级和真机检查前，公开下载仍以 v0.4.1 的说明为准。

</details>

## 许可范围

Omni Player 的原创 Dart 播放器代码、平台配置脚本和测试采用 [MIT 许可证](LICENSE)。

媒体文件、字幕、第三方库与编解码器各有独立权利和许可。分发应用前，请按目标平台和实际构建核对 [依赖清单](pubspec.yaml) 及其中使用的原生媒体组件。
