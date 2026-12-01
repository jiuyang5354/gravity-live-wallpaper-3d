# 更新日志

本项目的所有重要变更都会记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [未发布]

### 新增

### 变更

### 修复

## [0.1.0] - {2026-11-22}

### 新增

- 新增基于 OpenGL ES 3.0 / EGL14 的 3D 重力物理引擎（引擎 A），支持离轴非对称视差投影和纯 Kotlin 刚体仿真（`PhysicsWorld3D`）。
- 新增基于 Canvas 的三层视差动态壁纸引擎（引擎 B），支持 `background` / `glow` / `foreground` 三层不同速度视差滚动。
- 新增 6 种物理材质主题（网球、钻石、篮球、金条、足球、透明主板）供用户切换。
- 新增 GitHub Actions CI 工作流（`android-ci.yml`），自动执行单元测试并构建 Debug APK。
