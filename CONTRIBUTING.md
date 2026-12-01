# 贡献指南

感谢你对 GravityLiveWallpaper3D 项目的关注！本项目是一个基于 Kotlin + Gradle 的 Android 原生动态壁纸应用，以下是参与贡献的建议流程。

## 开发环境准备

本地构建需要：

- JDK 17
- Android SDK 35（或 README 中说明的对应版本）
- Gradle（项目自带 `gradle` wrapper，版本 8.10.2）

## 常用命令

```bash
# 校验 Android 项目结构
python scripts/validate_android_project.py

# 运行单元测试
gradle testDebugUnitTest

# 构建 Debug APK
gradle assembleDebug

# 组合命令（CI 中使用的流程）
gradle testDebugUnitTest assembleDebug
```

## 提交前自查清单

- [ ] 本地执行 `gradle testDebugUnitTest` 全部通过
- [ ] 本地执行 `gradle assembleDebug` 构建成功，无编译警告级错误
- [ ] 若修改了 `PhysicsWorld3D` 或渲染相关逻辑，建议在真机或模拟器上实际预览动态壁纸效果，确认帧率与视觉效果正常
- [ ] 代码遵循仓库现有的 Kotlin 代码风格（命名、缩进、文件组织方式与现有文件保持一致）
- [ ] 新增/修改的功能已补充或更新相应的单元测试

## 代码规范

项目未提供独立的代码规范文档（如 `.editorconfig` / ktlint 配置），建议：

- 遵循 Kotlin 官方代码风格（[Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)）
- 保持与现有文件一致的命名习惯（如 `PhysicsWorld3D`、`WallpaperService` 等驼峰命名）
- 新增物理材质主题或视差层时，尽量复用现有的抽象结构，而不是复制粘贴整段逻辑

## 如何提交 Issue

- 使用仓库提供的 Issue 模板（Bug 报告 / 功能建议）
- 尽量提供设备型号、Android 系统版本、复现步骤和（如有）日志或截图

## 如何提交 Pull Request

1. Fork 本仓库并基于 `main` 分支创建你的功能分支
2. 完成修改并通过上述自查清单
3. 提交 PR 并按照 PR 模板填写改动说明
4. 等待维护者 review，根据反馈调整
