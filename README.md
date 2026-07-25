# tmuiDesignHelper

Desktop app for building **uni-app** / **uni-app x** Android and iOS packages locally: offline SDKs, HBuilderX resources, certificates, plugins, and compile commands in one place.

[中文说明](./README.zh-CN.md)

| | |
|---|---|
| **Display name** | tmuiDesign助手 |
| **Package name** | `tmuiDesignHelper` |
| **Releases** | https://github.com/tmzdy888/tmuiDesignHelper/releases |
| **Support** | https://xui.tmui.design |
| **License note** | Personal use only — redistribution is not allowed |

---

## Download and install

### Windows

1. Open [Releases](https://github.com/tmzdy888/tmuiDesignHelper/releases).
2. Download the Windows package (e.g. `v1.0.0.exe` or the Windows zip in the release).
3. Unzip if needed, then run `tmuiDesignHelper.exe`.

### macOS

1. Open [Releases](https://github.com/tmzdy888/tmuiDesignHelper/releases).
2. Download the macOS package (e.g. `v1.0.0.dmg` or the macOS zip).
3. Open the app (drag to Applications if you use a `.dmg`).

#### If macOS says the app is damaged / can’t be opened

Because the app is not notarized, Gatekeeper may show **“is damaged and can’t be opened”** or block it as from an unidentified developer. Use either option below.

**Option A — Open from System Settings**

1. Try to open the app once (so macOS records the block).
2. Go to **System Settings → Privacy & Security**.
3. Find the message about `tmuiDesignHelper` and click **Open Anyway**.
4. Confirm again in the dialog.

You can also **right‑click** (or Control‑click) the app → **Open** → **Open**.

**Option B — Clear quarantine with Terminal**

After installing/copying the app (example path: `/Applications/tmuiDesignHelper.app`), run:

```bash
xattr -cr /Applications/tmuiDesignHelper.app
```

If the app is elsewhere, replace the path, e.g.:

```bash
xattr -cr ~/Downloads/tmuiDesignHelper.app
```

Then open the app again.

### Check for updates

In the app: **帮助 → 检查更新** (Help → Check for updates).

The app compares your version with GitHub release tags / assets (`vX.Y.Z.exe` on Windows, `vX.Y.Z.dmg` on macOS) and can download the newer package.

**帮助 → 历史版本** opens the full releases page.

---

## Sign in

Login is required for packing (membership and build quota are checked on the server).

1. Launch the app → login window.
2. Enter **email**, **password**, and **captcha**.
3. Optional: remember email/password.
4. **注册** opens the account site (default: https://store.tmui.design/login).

Notes:

- The device is bound by a machine code (single-device policy).
- Session data is stored under `~/.tmui4xbuildapp` and expires after a few days; sign in again if prompted.
- The status bar shows account, pack quota (**可打包** / **不可打包** / unlimited), **刷新**, and **退出**.

---

## First-time environment setup

Open **配置 → 环境配置** (Config → Environment).

### Android (Windows & macOS)

| Field (UI) | What to set |
|---|---|
| **JDK Home** | JDK 17 recommended (e.g. Amazon Corretto) |
| **AndroidSdkPlatform** | An `platforms/android-*` folder under your Android SDK |
| **Gradle 发行包** | Local Gradle distribution matching the project wrapper |
| **离线 SDK 版本** | Add uni-app x and/or classic uni-app offline SDK paths; bind the matching **HBuilderX** app path per SDK version |

### iOS (macOS only)

Also set **Xcode**, **LLDB**, **iOS SDK**, and **Framework Tool** when packing for iPhone/iPad.

iOS local builds require a Mac with Xcode. On Windows you can build Android packages only.

### Certificates

**配置 → 证书管理** — store Android keystore / iOS `.p12` + `.mobileprovision` packages per project, or fill paths on the Android / iOS tabs.

---

## Typical workflow

1. **文件 → 打开** or use **选择** — pick your uni-app / uni-app x project root.
2. Click **刷新项目** — scan `manifest`, modules, and environment.
3. Check **扫描摘要**, **环境检测**, **离线SDK模块**, and **项目模块**.
4. On the **Android** or **iOS** tab, confirm offline SDK, package id / signing, ABI, release format (APK / AAB), etc.
5. Optional: **生成打包资源** — run HBuilderX local-pack resource generation for the chosen platform.
6. **编译Debug** — custom debug base; or **发布正式包** — release APK/AAB/IPA.
7. **运行调试** — pick device / simulator and run with the debug log window.

### Pack modes (auto-detected, read-only)

| UI label | Meaning |
|---|---|
| **x（非蒸汽）** | uni-app x (supported) |
| **uniapp** | Classic uni-app (supported; needs offline AppKey) |
| **x（蒸汽）** | Detected but **not supported** yet |

### Outputs

| Path | Role |
|---|---|
| `~/.tmui4xbuildapp/workspace` | Temporary native project workspace (safe to clean) |
| `~/.tmui4xbuildapp/outputs` | Release/debug artifacts (apk / aab / ipa) |
| Project `unpackage/debug` or `dist/debug` | Debug base copy into the uni-app project |

**配置 → 清理 → 产物清理…** removes artifacts under outputs.  
**清理工程缓存** clears workspace only (not your source project or outputs).

---

## Main menus (UI labels)

### 文件 (File)

Open project · Recent projects · Exit

### 配置 (Config)

Environment · Certificate manager · Cleanup · Save / Export / Import config

### 快捷工具 (Tools)

| Menu | Purpose |
|---|---|
| **应用图标制作** | Make app icons from a square PNG (≥1024) and apply to the project |
| **Android 启动图设计** | Nine-patch splash designer |
| **iOS 启动图设计** | LaunchScreen storyboard export |
| **APK 加固/重签名** | Inspect, harden, and resign APKs you own or are authorized to process |

### 帮助 (Help)

About · Contact (WeChat QR) · Check for updates · Release history · Usage limit

---

## Usage limit

**帮助 → 使用限制**

> Personal use only. Redistribution is not allowed.

Packing quota is controlled by your membership. Contact support if the status shows **不可打包**.

---

## Troubleshooting

| Issue | What to try |
|---|---|
| macOS says the app is damaged / won’t open | **Privacy & Security → Open Anyway**, or run `xattr -cr /Applications/tmuiDesignHelper.app` (see [macOS install notes](#if-macos-says-the-app-is-damaged--cant-be-opened)) |
| Login expired / kicked | Sign in again; only one device may be bound |
| Environment check fails | Re-check JDK / Android platform / Gradle / offline SDK / HBuilderX in **环境配置** |
| iOS build on Windows | Not supported — use a Mac with Xcode |
| No update found | Confirm a newer `vX.Y.Z.exe` / `.dmg` exists on Releases; network must reach GitHub |
| Need help | **帮助 → 联系我**, or https://xui.tmui.design |
