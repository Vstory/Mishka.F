<div align="center">

# Mishka

**基于 [miuix](https://github.com/miuix-kotlin-multiplatform/miuix) 和 [mihomo](https://github.com/MetaCubeX/mihomo) 的 Android VPN 客户端**

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![minSdk](https://img.shields.io/badge/minSdk-31-3DDC84?logo=android&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue)](LICENSE)

</div>

---

## 简介

采用 [mihomo](https://github.com/MetaCubeX/mihomo) 内核的 Android VPN 客户端，UI 使用 [miuix](https://github.com/miuix-kotlin-multiplatform/miuix) 与 Jetpack Compose 构建，数据层使用 Room、Ktor 和 Koin。

## 特性

**代理与内核**

- **VPN** —— 内置 mihomo，支持 IPv4/IPv6、系统 HTTP 代理和按包名匹配规则。
- **分应用代理** —— 按应用选择启用或绕过 VPN。
- **系统 DNS 同步** —— 随网络切换更新 DNS。

**订阅管理**

- 支持链接、本地文件和扫码导入。导入可取消，失败时保留原订阅。
- **age 加密订阅** —— 每份订阅独立密钥，原样保存密文，内置密钥生成。
- 支持为每份订阅设置 User-Agent，可通过代理下载，支持定时更新和手动批量更新。

**界面与体验**

- 支持玻璃效果、宽屏布局、深浅色主题，以及 Monet 动态取色。
- 内置 YAML 配置编辑器（[scripta](https://github.com/YuKongA/scripta)）
- 实时流量、连接、日志、DNS 查询、Provider 管理
- 动态流量通知与快捷设置磁贴一键启停
- **Wi-Fi 自动切换** —— 匹配指定 SSID 时自动停止代理或切换 Direct 模式
- 开机自启、隐藏最近任务卡片等实用开关

## 自动化

Tasker、快捷方式、adb 等外部工具可经 intent 启停代理，或用深链导入订阅。包名以实际安装的为准（默认 `top.yukonga.mishka`）。

**默认关闭**：需在 设置 → 自动化 打开「允许外部应用控制」，否则下面这些 intent 一律静默返回 `RESULT_CANCELED`（不弹提示，避免被调用方轮询时反复打扰）。开关只作用于四个导出 action —— 磁贴、通知等用户主动操作的入口不经过它，关掉也不受影响。

- **启动 / 停止 / 切换 / 重启代理** —— 向 `ExternalControlActivity` 发送显式 intent，action 取以下之一：
  - `top.yukonga.mishka.action.START_PROXY`
  - `top.yukonga.mishka.action.STOP_PROXY`
  - `top.yukonga.mishka.action.TOGGLE_PROXY`
  - `top.yukonga.mishka.action.RESTART_PROXY` —— 仅在代理运行中生效（与界面上的重启按钮一致）；未运行时只提示、不顺手启动

  ```bash
  # 本 fork 的 applicationId 是 top.yukonga.mishka.fork，但 namespace（类的全限定名前缀）仍是
  # top.yukonga.mishka —— 组件必须写全限定类名：`-n <包名>/.ExternalControlActivity` 会按
  # applicationId 展开成 top.yukonga.mishka.fork.ExternalControlActivity，那个类不存在（Error type 3）。
  adb shell am start -a top.yukonga.mishka.action.TOGGLE_PROXY \
      -n top.yukonga.mishka.fork/top.yukonga.mishka.ExternalControlActivity
  ```

  上游原版的组件则是 `top.yukonga.mishka/top.yukonga.mishka.ExternalControlActivity`。

  这个跳板不显示界面（透明 + 无转场 + 立即结束），也不会把 Mishka 的界面带到前台。

  **不要改为广播，也不要给它换成 `Theme.NoDisplay`**：两者都会让应用在启动服务时仍处后台，而 Android 12 起后台应用不能启动前台服务——「启动」会静默失败。启动一个 Activity 恰好是拿到该豁免的条件，这就是这里保留一个（看不见的）Activity 的原因。

- **导入订阅** —— URL Scheme `clash://install-config?url=<encoded URI>` 或 `clashmeta://install-config?url=<encoded URI>`，可选参数 `name`、`update-interval`（单位分钟）

## 构建

### 环境要求

- JDK 21
- Android SDK + NDK（含 clang），SDK 版本见 `build-logic/src/main/kotlin/ProjectConfig.kt`
- Go（版本见 `app/src/main/native/mishka_core/go.mod`）
- Python 3（生成 Go 构建 overlay）
- Git（用于 submodule 与版本号生成）和 `patch`（用于应用 mihomo 构建补丁）

### 步骤

```bash
# 1. 克隆仓库
git clone https://github.com/YuKongA/Mishka.git
cd Mishka

# 2. 初始化官方 mihomo 与 scripta 编辑器
git submodule update --init --recursive

# 3. 首次构建前下载 GeoIP 数据（预置进 assets）
./gradlew :app:downloadGeoFiles

# 4. 构建 APK（assemble 自动触发 mihomo cgo 交叉编译 + CMake）
./gradlew :app:assembleDebug
./gradlew :app:assembleRelease

# 5. 只改 Kotlin 时可跳过 Go 构建（秒级验证）
./gradlew :app:compileDebugKotlin -x buildMihomo
```

> `mihomo` 通过 git submodule 固定到 [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo) 的提交。Gradle 按 ABI 编译 Go 共享库，并用同次构建生成的头文件编译 JNI 桥。

### CI 出包

任意分支 push 都会触发 `Build · CI Release`（[.github/workflows/build-ci-release.yml](.github/workflows/build-ci-release.yml)），**每次构建发成一个独立 tag 的预发布页**（tag 形如 `v1.0.1-r261213.2318.a0d8667` = 版本 + 年月日.时分 + 提交短号），页面永久可查：

- APK 名 `Mishka.F-v<版本>(<code>)-arm64-v8a-<变体>.apk`：前缀是 fork 显示名，`<code>` 是由构建时间戳生成的 versionCode。
- CI 出的是 **fork 包**（`top.yukonga.mishka.fork` / 显示名 `Mishka.F`）：与上游原版并存安装；身份在构建期改写工作区，仓库源码保持与上游一致。
- push 默认只出 `release`；要 `debug` 或两个都要时手动 dispatch 选变体。
- 只出 `arm64-v8a` 单 ABI（abi splits），装包前确认设备架构。
- 跑的就是上面这几步：子模块 → `downloadGeoFiles` → Go 核心 → `assemble<变体>`；两个变体共用同一把密钥，可互相覆盖安装。

## 致谢

- [mihomo](https://github.com/MetaCubeX/mihomo) —— 代理核心
- [miuix](https://github.com/miuix-kotlin-multiplatform/miuix) —— UI 组件库
- [ClashMetaForAndroid](https://github.com/MetaCubeX/ClashMetaForAndroid) —— VPN 实现参考
- [scripta](https://github.com/YuKongA/scripta) —— 代码编辑器

## 许可证

本项目以 [GPL-3.0](LICENSE) 许可证开源；与内核 [mihomo](https://github.com/MetaCubeX/mihomo) 一致
