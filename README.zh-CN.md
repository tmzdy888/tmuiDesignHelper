# tmuiDesignHelper 使用说明

用于在本地完成 **uni-app / uni-app x** 的 Android、iOS 离线打包：串联离线 SDK、HBuilderX 本地打包资源、证书、插件与编译命令。

[English](./README.md)

| | |
|---|---|
| **显示名称** | tmuiDesign助手 |
| **安装包名** | `tmuiDesignHelper` |
| **发布页** | https://github.com/tmzdy888/tmuiDesignHelper/releases |
| **技术支持** | https://xui.tmui.design |
| **使用限制** | 仅限个人使用，不可以分发使用 |

---

## 安装与更新

### Windows

1. 打开 [Releases](https://github.com/tmzdy888/tmuiDesignHelper/releases)。
2. 下载 Windows 包，例如 `tmuiDesignHelp_x86_64_1.0.0.exe`。
3. 如需解压，解压后运行安装包 / `tmuiDesignHelper.exe`。

### macOS

1. 打开 [Releases](https://github.com/tmzdy888/tmuiDesignHelper/releases)。
2. 按芯片下载对应包：
   - Apple Silicon：`tmuiDesignHelp_arm64_1.0.0.dmg`
   - Intel：`tmuiDesignHelp_amd64_1.0.0.dmg`
3. 打开应用（若使用 `.dmg`，可先拖到「应用程序」）。

#### 若提示「已损坏，无法打开」

应用未做 Apple 公证时，Gatekeeper 可能提示 **「已损坏，无法打开」**，或拦截来自身份不明开发者的应用。可用下面任一方案。

**方案 A — 在系统设置中仍打开**

1. 先尝试打开一次应用（让系统记录拦截）。
2. 打开 **系统设置 → 隐私与安全性**。
3. 找到关于 `tmuiDesignHelper` 的提示，点击 **仍要打开**。
4. 在确认对话框中再次选择打开。

也可对应用 **右键**（或 Control + 点击）→ **打开** → **打开**。

**方案 B — 用终端清除隔离属性**

将应用安装/复制到目标位置后（示例路径：`/Applications/tmuiDesignHelper.app`），在「终端」执行：

```bash
xattr -cr /Applications/tmuiDesignHelper.app
```

若应用在其他位置，请替换路径，例如：

```bash
xattr -cr ~/Downloads/tmuiDesignHelper.app
```

然后重新打开应用即可。

### 检查更新

应用内：**帮助 → 检查更新**。

会对照 GitHub **标签**（`vX.Y.Z`），并按本机系统/架构下载对应资源：

| 平台 | 资源文件名 |
|---|---|
| macOS Apple Silicon | `tmuiDesignHelp_arm64_X.Y.Z.dmg` |
| macOS Intel | `tmuiDesignHelp_amd64_X.Y.Z.dmg` |
| Windows | `tmuiDesignHelp_x86_64_X.Y.Z.exe` |

**帮助 → 历史版本** 打开完整发布页。

---

## 登录

打包前需要登录（服务端校验会员与打包次数）。

1. 启动应用 → 登录窗口。
2. 填写 **邮箱**、**密码**、**验证码**。
3. 可选：记住邮箱和密码。
4. **注册** 打开账号站点（默认：https://store.tmui.design/login）。

说明：

- 设备按机器码绑定（单设备策略）。
- 会话保存在 `~/.tmui4xbuildapp`，数日后可能失效，按提示重新登录即可。
- 状态栏显示账号、是否可打包（**可打包** / **不可打包** / 不限）、**刷新**、**退出**。

---

## 首次环境配置

打开 **配置 → 环境配置**。

### Android（Windows 与 macOS）

| 界面字段 | 填写内容 |
|---|---|
| **JDK Home** | 建议 JDK 17（如 Amazon Corretto） |
| **AndroidSdkPlatform** | Android SDK 下的 `platforms/android-*` 目录 |
| **Gradle 发行包** | 与工程 wrapper 匹配的本地 Gradle 发行包 |
| **离线 SDK 版本** | 添加 uni-app x / 经典 uni-app 离线 SDK 路径，并为每个 SDK 版本绑定对应的 **HBuilderX** 应用路径 |

### iOS（仅 macOS）

打包 iPhone / iPad 时还需配置 **Xcode**、**LLDB**、**iOS SDK**、**Framework Tool**。

iOS 本地编译需要 Mac + Xcode。Windows 上仅可进行 Android 打包。

### 证书

**配置 → 证书管理**：按项目管理 Android Keystore、iOS `.p12` 与 `.mobileprovision`，或在 Android / iOS 页直接填写路径。

---

## 常用流程

1. **文件 → 打开** 或点击 **选择** — 选择 uni-app / uni-app x 项目根目录。
2. 点击 **刷新项目** — 扫描 `manifest`、模块与环境。
3. 查看 **扫描摘要**、**环境检测**、**离线SDK模块**、**项目模块**。
4. 在 **Android** 或 **iOS** 页确认离线 SDK、包名/签名、架构、正式包格式（APK / AAB）等。
5. 可选：**生成打包资源** — 调用 HBuilderX 生成本地打包资源。
6. **编译Debug** 生成自定义调试基座；或 **发布正式包** 输出 APK/AAB/IPA。
7. **运行调试** — 选择设备 / 模拟器，并在调试日志窗口中查看输出。

### 打包模式（自动识别，只读）

| 界面标签 | 含义 |
|---|---|
| **x（非蒸汽）** | uni-app x（支持） |
| **uniapp** | 经典 uni-app（支持；需离线 AppKey） |
| **x（蒸汽）** | 可识别，但**暂不支持** |

### 产物目录

| 路径 | 用途 |
|---|---|
| `~/.tmui4xbuildapp/workspace` | 临时原生工程工作区（可安全清理） |
| `~/.tmui4xbuildapp/outputs` | 正式/调试产物（apk / aab / ipa） |
| 项目 `unpackage/debug` 或 `dist/debug` | 调试基座同步到 uni-app 工程 |

**配置 → 清理 → 产物清理…** 清理 outputs 下的产物。  
**清理工程缓存** 仅清空 workspace（不会删除源码项目或 outputs）。

---

## 主菜单说明

### 文件

打开项目 · 历史项目 · 退出

### 配置

环境配置 · 证书管理 · 清理 · 保存 / 导出 / 导入配置

### 快捷工具

| 菜单 | 用途 |
|---|---|
| **应用图标制作** | 用正方形 PNG（建议 ≥1024）制作图标并应用到项目 |
| **Android 启动图设计** | Nine-patch 启动图设计 |
| **iOS 启动图设计** | LaunchScreen storyboard 导出 |
| **APK 加固/重签名** | 检查、加固并重签名你有权处理的 APK |

### 帮助

关于 · 联系我（微信群二维码）· 检查更新 · 历史版本 · 使用限制

---

## 使用限制

**帮助 → 使用限制**

> 仅限个人使用不可以分发使用。

打包次数由会员额度控制。若状态为 **不可打包**，请联系技术支持。

---

## 常见问题

| 问题 | 处理建议 |
|---|---|
| macOS 提示已损坏 / 无法打开 | **隐私与安全性 → 仍要打开**，或执行 `xattr -cr /Applications/tmuiDesignHelper.app`（详见 [macOS 安装说明](#若提示已损坏无法打开)） |
| 登录失效 / 被踢下线 | 重新登录；同一账号通常仅绑定一台设备 |
| 环境检测失败 | 在 **环境配置** 中复查 JDK / Android Platform / Gradle / 离线 SDK / HBuilderX |
| Windows 上打 iOS 包 | 不支持，请使用装有 Xcode 的 Mac |
| 检查不到更新 | 确认已有更新的标签 `vX.Y.Z`，且带有上表对应架构的资源文件；并确保可访问 GitHub |
| 需要帮助 | **帮助 → 联系我**，或访问 https://xui.tmui.design |
