# Mishka.F

[Mishka](https://github.com/YuKongA/Mishka) 的 fork。

**主分支与上游逐字一致**：包名、显示名、关于页条目、版本号这些身份差异一律由
[`scripts/ci-fork-identity.py`](scripts/ci-fork-identity.py) 在构建期改写 CI 的工作区，
仓库源码里没有任何 fork 改动 —— 所以每次同步上游都不会产生冲突。

## 定制清单

| 定制 | 落点 |
| --- | --- |
| 包名 `top.yukonga.mishka.fork`、显示名 `Mishka.F`、关于页 fork 条目、开机自启组件名 | `scripts/ci-fork-identity.py` |
| CI 版本号（`-PciVersionCode` 时间戳、`-PciVersionSuffix` 变体后缀） | 同上，构建期注入 `app/build.gradle.kts` |
| 出包流水线与产物门禁 | `.github/workflows/build-ci-release.yml` |
| 上游锚点每日巡检 | `.github/workflows/check-anchors.yml` |
| Compose 编译报告 | `.github/workflows/compose-report.yml` |
| 单测（Go 核心 + app JVM） | `.github/workflows/check-unit.yml` |

## 自动化

intent 定义与开关说明见上游 README（设置 → 自动化，默认关闭）；本 fork 的包名是 `top.yukonga.mishka.fork`，命令要据此改写：

```bash
# applicationId 换了但 namespace（类的全限定名前缀）仍是 top.yukonga.mishka，组件必须写全限定类名：
# `-n <包名>/.ExternalControlActivity` 会按 applicationId 展开成 top.yukonga.mishka.fork.ExternalControlActivity，
# 那个类不存在（Error type 3）。上游原版的组件是 top.yukonga.mishka/top.yukonga.mishka.ExternalControlActivity。
adb shell am start -a top.yukonga.mishka.action.TOGGLE_PROXY \
    -n top.yukonga.mishka.fork/top.yukonga.mishka.ExternalControlActivity
```

跳板不显示界面，也不会把 Mishka 的界面带到前台。**不要改成广播，也不要换成 `Theme.NoDisplay`**：两者都会让应用在启动服务时仍处后台，而 Android 12 起后台应用不能启动前台服务——「启动」会静默失败，启动一个 Activity 恰好是拿到该豁免的条件。

深链导入订阅：`clash://install-config?url=<encoded URI>`（兼容 `clashmeta://`），可选参数 `name`、`update-interval`（单位分钟）。

## CI 出包

任意分支 push 触发 `Build · CI Release`，每次构建发成一个独立 tag 的预发布页（`v1.0.1-r261213.2318.a0d8667` = 版本 + 年月日.时分 + 提交短号）：

- APK 名 `Mishka.F-v<版本>(<code>)-arm64-v8a-<变体>.apk`，`<code>` 是由构建时间戳生成的 versionCode（提交数会在 squash 合并、切分支后倒退，装机时被判成降级）。
- 出的是 **fork 包**（`top.yukonga.mishka.fork` / 显示名 `Mishka.F`），与上游原版并存安装。
- push 默认只出 `release`；要 `debug` 或两个都要时手动 dispatch 选变体。
- 只出 `arm64-v8a` 单 ABI，装包前确认设备架构。

## 同步上游

上游是 [YuKongA/Mishka](https://github.com/YuKongA/Mishka)（remote `upstream`）。因为 main 与上游逐字一致，合并永远不该有冲突——出现冲突就说明有人把 fork 改动写进了源码，先撤回。

1. `github upstream sync -C /workspace/Project/Mishka.F --dry-run`：fetch + 预检，只打印将合并的提交清单、文件规模与改动分布，不动工作区。
2. `github upstream sync -C /workspace/Project/Mishka.F --yes --push`：fetch → 预检 → 合并 → 锚点校验 → push（push 前自动预演工作区干净 / gitleaks / 版本门禁 / 远端比对）。不要手拼 git fetch / merge / push。
3. 锚点失配时单独跑一遍看清单：`python3 scripts/ci-fork-identity.py --app-id top.yukonga.mishka.fork --label Mishka.F --dry-run`。退出码非 0 = 上游动了脚本依赖的字面量。
4. 失配就改脚本里的锚点串，**永远不要改上游代码去迁就脚本**——那会让每一次合并都冲突。
5. mihomo 是官方 [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo) 子模块，宿主适配走 `app/src/main/native/mishka_core/overlay/*.patch`（构建时用 `patch` 应用，打不上即构建失败）——上游 bump mihomo 指针时先本地构建一次，确认 patch 仍能干净应用。
6. 推送即触发 CI，`Verify APK` 会断言包名与 versionCode；结果走邮件通知、不轮询，失败看 `github run view latest-failed --log`。

### 锚点清单

上游动到这些文件时，脚本大概率要跟着改：

| 文件 | 锚点 |
| --- | --- |
| `app/build.gradle.kts` | `applicationId = ProjectConfig.PACKAGE_NAME`、`val properties = Properties()`、`versionCode = gitVersionCode`、`($gitVersionCode)` |
| `build-logic/src/main/kotlin/ProjectConfig.kt` | `const val APP_NAME = "Mishka"` |
| `platform/BootStartManager.kt` | `"${context.packageName}.service.BootReceiver"` |
| `app/src/main/res/values/strings.xml` | `<string name="app_name" ...>Mishka</string>` |
| `ui/screen/settings/AboutScreen.kt` | `"Mishka" to "https://github.com/YuKongA/Mishka",` |
