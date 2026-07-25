# tmuiDesignHelper

Desktop app for building **uni-app** / **uni-app x** Android and iOS packages locally: offline SDKs, HBuilderX resources, certificates, plugins, and compile commands in one place.

[Chinese documentation](./README.zh-CN.md)

| | |
|---|---|
| **Display name** | tmuiDesign Helper |
| **Package name** | `tmuiDesignHelper` |
| **Releases** | https://github.com/tmzdy888/tmuiDesignHelper/releases |
| **Support** | https://xui.tmui.design |
| **License note** | Personal use only — redistribution is not allowed |

---

## Download and install

### Windows

1. Open [Releases](https://github.com/tmzdy888/tmuiDesignHelper/releases).
2. Download the Windows package, e.g. `tmuiDesignHelp_x86_64_1.0.0.exe`.
3. Unzip if needed, then run the installer / `tmuiDesignHelper.exe`.

### macOS

1. Open [Releases](https://github.com/tmzdy888/tmuiDesignHelper/releases).
2. Download the matching Mac package:
   - Apple Silicon: `tmuiDesignHelp_arm64_1.0.0.dmg`
   - Intel: `tmuiDesignHelp_amd64_1.0.0.dmg`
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

In the app: **Help → Check for Updates**.

The app compares your version with GitHub **tags** (`vX.Y.Z`) and downloads the matching asset for your OS/CPU:

| Platform | Asset name |
|---|---|
| macOS Apple Silicon | `tmuiDesignHelp_arm64_X.Y.Z.dmg` |
| macOS Intel | `tmuiDesignHelp_amd64_X.Y.Z.dmg` |
| Windows | `tmuiDesignHelp_x86_64_X.Y.Z.exe` |

**Help → Release History** opens the full releases page.

---

## Sign in

Login is required for packing (membership and build quota are checked on the server).

1. Launch the app → login window.
2. Enter **email**, **password**, and **captcha**.
3. Optional: remember email/password.
4. **Register** opens the account site (default: https://store.tmui.design/login).

Notes:

- The device is bound by a machine code (single-device policy).
- Session data is stored under `~/.tmui4xbuildapp` and expires after a few days; sign in again if prompted.
- The status bar shows account, pack quota (**Packing allowed** / **Packing not allowed** / unlimited), **Refresh**, and **Sign out**.

---

## First-time environment setup

Open **Config → Environment**.

### Android (Windows & macOS)

| Field | What to set |
|---|---|
| **JDK Home** | JDK 17 recommended (e.g. Amazon Corretto) |
| **AndroidSdkPlatform** | An `platforms/android-*` folder under your Android SDK |
| **Gradle distribution** | Local Gradle distribution matching the project wrapper |
| **Offline SDK versions** | Add uni-app x and/or classic uni-app offline SDK paths; bind the matching **HBuilderX** app path per SDK version |

### iOS (macOS only)

Also set **Xcode**, **LLDB**, **iOS SDK**, and **Framework Tool** when packing for iPhone/iPad.

iOS local builds require a Mac with Xcode. On Windows you can build Android packages only.

### Certificates

**Config → Certificate Manager** — store Android keystore / iOS `.p12` + `.mobileprovision` packages per project, or fill paths on the Android / iOS tabs.

---

## Typical workflow

1. **File → Open** or use **Browse** — pick your uni-app / uni-app x project root.
2. Click **Refresh Project** — scan `manifest`, modules, and environment.
3. Check **Scan Summary**, **Environment Check**, **Offline SDK Modules**, and **Project Modules**.
4. On the **Android** or **iOS** tab, confirm offline SDK, package id / signing, ABI, release format (APK / AAB), etc.
5. Optional: **Generate Pack Resources** — run HBuilderX local-pack resource generation for the chosen platform.
6. **Build Debug** — custom debug base; or **Publish Release** — release APK/AAB/IPA.
7. **Run & Debug** — pick device / simulator and run with the debug log window.

### Pack modes (auto-detected, read-only)

| Mode | Meaning |
|---|---|
| **x (non-steam)** | uni-app x (supported) |
| **uniapp** | Classic uni-app (supported; needs offline AppKey) |
| **x (steam)** | Detected but **not supported** yet |

### Outputs

| Path | Role |
|---|---|
| `~/.tmui4xbuildapp/workspace` | Temporary native project workspace (safe to clean) |
| `~/.tmui4xbuildapp/outputs` | Release/debug artifacts (apk / aab / ipa) |
| Project `unpackage/debug` or `dist/debug` | Debug base copy into the uni-app project |

**Config → Cleanup → Clean Artifacts…** removes artifacts under outputs.  
**Clean Project Cache** clears workspace only (not your source project or outputs).

---

## Main menus

### File

Open project · Recent projects · Exit

### Config

Environment · Certificate manager · Cleanup · Save / Export / Import config

### Tools

| Menu | Purpose |
|---|---|
| **App Icon Maker** | Make app icons from a square PNG (≥1024) and apply to the project |
| **Android Splash Designer** | Nine-patch splash designer |
| **iOS Splash Designer** | LaunchScreen storyboard export |
| **APK Harden / Resign** | Inspect, harden, and resign APKs you own or are authorized to process |

### Help

About · Contact (WeChat QR) · Check for updates · Release history · Usage limit

---

## Usage limit

**Help → Usage Limit**

> Personal use only. Redistribution is not allowed.

Packing quota is controlled by your membership. Contact support if the status shows **Packing not allowed**.

---

## Troubleshooting

| Issue | What to try |
|---|---|
| macOS says the app is damaged / won’t open | **Privacy & Security → Open Anyway**, or run `xattr -cr /Applications/tmuiDesignHelper.app` (see [macOS install notes](#if-macos-says-the-app-is-damaged--cant-be-opened)) |
| Login expired / kicked | Sign in again; only one device may be bound |
| Environment check fails | Re-check JDK / Android platform / Gradle / offline SDK / HBuilderX in **Environment** |
| iOS build on Windows | Not supported — use a Mac with Xcode |
| No update found | Confirm a newer tag `vX.Y.Z` exists with the arch-matched asset above; network must reach GitHub |
| Need help | **Help → Contact**, or https://xui.tmui.design |
