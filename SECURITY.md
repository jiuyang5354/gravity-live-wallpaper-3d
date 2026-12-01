# 安全说明

## 项目背景

本项目（GravityLiveWallpaper3D）是一个纯本地运行的 Android 动态壁纸应用，使用 Kotlin + OpenGL ES 3.0 / EGL14 实现 3D 物理渲染，以及 Canvas 实现视差效果，通过系统的 `WallpaperService` 接口提供壁纸展示。根据 README 描述，项目当前没有提到任何网络通信、账号系统或云同步功能。

## 威胁模型简述

由于该应用属于"本地渲染展示型"应用，其攻击面相对有限：

- **无已知网络通信**：README 中未描述任何联网行为（无接口调用、无数据上报、无远程配置拉取）。因此远程攻击面（如 MITM、服务端数据泄露）在当前文档范围内不适用。
- **系统权限面**：作为动态壁纸应用，运行时会被 Android 系统以 `WallpaperService` 的方式托管，运行权限受 Android 壁纸引擎沙箱约束。具体 `AndroidManifest.xml` 中声明的权限列表未在 README 中列出，建议用户在安装 APK 前自行检查 {实际 AndroidManifest.xml 中声明的权限}。
- **第三方 APK 分发风险**：README 提到 CI 产出的 `GravityWallpaper3D-debug-apk` 可直接下载安装，用户应仅从仓库官方 Releases/Actions 构建产物获取 APK，避免从不可信渠道下载被二次打包的版本。

## 已实现的安全措施（基于 README 描述）

- 项目通过 GitHub Actions（`.github/workflows/android-ci.yml`）在 `ubuntu-latest` 环境中自动化执行单元测试和构建（`gradle testDebugUnitTest assembleDebug`），保证发布的 APK 经过基本的自动化验证。
- 核心物理仿真模块（`PhysicsWorld3D`）为纯 Kotlin 实现，配有零耗时 JVM 单元测试，不依赖外部不可信输入或动态执行逻辑。

## 已知限制

- 本文档基于公开的 README 与仓库元数据编写，未能访问完整源码（如 `AndroidManifest.xml`、具体权限声明、是否读取设备传感器等），以下信息需要用 {} 标注的占位符由维护者补充确认：
  - 实际申请的 Android 权限列表：{待补充}
  - 是否读取加速度计/陀螺仪等传感器用于视差效果：{待补充，README 中提到"随手腕/手机倾斜"实现视差，可能涉及传感器读取}
  - 是否有广告 SDK 或第三方统计 SDK 集成：{待补充}
- 仓库当前未声明 License（`license` 字段为空），这意味着默认版权保留，使用者在复用代码前应与作者确认授权条款。

## 报告安全问题

如果你发现本项目存在安全问题（例如异常权限请求、疑似数据外传行为等），请通过以下方式联系维护者：

- 邮箱：{security@example.com}
- 或通过 GitHub Issues 提交（如涉及敏感信息，请先联系维护者协调私下披露渠道）：{issue 链接占位}

请在报告中包含：问题描述、复现步骤、涉及的设备/系统版本、影响范围评估。
