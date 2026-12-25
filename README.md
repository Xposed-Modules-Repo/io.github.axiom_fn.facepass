# FacePass

下载 / Downloads: https://github.com/axiom-fn/FacePass/releases

简体中文 / 繁體中文 / English

<p align="center"><img src="https://raw.githubusercontent.com/axiom-fn/FacePass/main/docs/screenshots.png" width="560" alt="FacePass"></p>

## 简体中文

FacePass 是一个 LSPosed 模块，让 ColorOS 17 的人脸解锁可以用于 App 的身份验证。

### 功能

- **人脸验证**：勾选的 App 可用人脸，和指纹同时启用
- **不注入任何第三方 App**：只作用于系统
- **重构验证面板**：从界面到验证流程，全面重构
- **兼容**：旧版指纹 API、应用分身、系统应用、锁屏
- **是否自动继续**：人脸通过后直接完成，或点「继续」才完成
- **2D 人脸防护**：用密码或指纹解锁屏幕后，App 才能用人脸；严格模式只认密码
- **Keystore 密钥解锁**（实验性）：用密钥保护登录的 App 也能用人脸；付款、转账可设为只用指纹
- **流体云**：人脸识别时显示，长度可调，锁屏也支持
- **灵动岛**（实验性）：宽度、高度可调
- **感应付款**（NFC）：刷 POS 机时展开灵动岛，实时显示付款结果
- **成功音效**：人脸和感应付款分开，可自定义
- **单独设置**：以上多数选项可按 App 调整
- **设置备份**：导出、导入设置和音效

### 安装

需要 ColorOS 17，以及支持 libxposed API 102 的 LSPosed。

1. 在 LSPosed 中启用 FacePass，勾选「系统框架」、「系统界面」和「NFC 服务」。
2. 重启手机。
3. 打开 FacePass，勾选要使用人脸的 App。

[详细说明](https://github.com/axiom-fn/FacePass/blob/main/README.zh-Hans.md)

---

## 繁體中文

FacePass 是一個 LSPosed 模組，讓 ColorOS 17 的人臉解鎖可以用於 App 的身份驗證。

### 功能

- **人臉驗證**：勾選的 App 可用人臉，和指紋同時啟用
- **不注入任何第三方 App**：只作用於系統
- **重構驗證面板**：從介面到驗證流程，全面重構
- **相容**：舊版指紋 API、分身 App、系統 App、鎖屏
- **是否自動繼續**：人臉通過後直接完成，或點「繼續」才完成
- **2D 人臉防護**：用密碼或指紋解鎖螢幕後，App 才能用人臉；嚴格模式只認密碼
- **Keystore 密鑰解鎖**（實驗性）：以密鑰保護登入的 App 也能用人臉；付款、轉帳可設為只用指紋
- **流體雲**：人臉辨識時顯示，長度可調，鎖屏也支援
- **動態島**（實驗性）：寬度、高度可調
- **感應付款**（NFC）：刷 POS 機時展開動態島，即時顯示付款結果
- **成功音效**：人臉和感應付款分開，可自訂
- **單獨設定**：以上多數選項可按 App 調整
- **設定備份**：匯出、匯入設定和音效

### 安裝

需要 ColorOS 17，以及支援 libxposed API 102 的 LSPosed。

1. 在 LSPosed 中啟用 FacePass，勾選「系統框架」、「系統介面」與「NFC 服務」。
2. 重新開機。
3. 開啟 FacePass，勾選要使用人臉的 App。

[詳細說明](https://github.com/axiom-fn/FacePass/blob/main/README.zh-Hant.md)

---

## English

FacePass is an LSPosed module that lets apps on ColorOS 17 use face unlock for authentication.

### Features

- **Face authentication**: for the apps you choose, together with fingerprint
- **No injection into any third-party app**: works in the system only
- **Rebuilt authentication panel**: reworked throughout, from its look to how it runs
- **Compatibility**: the legacy fingerprint API, cloned apps, system apps, the lock screen
- **Auto-continue or not**: finish as soon as face passes, or only after tapping Continue
- **2D face protection**: apps can use face only after the screen was unlocked with a password or fingerprint; Strict takes only the password
- **Keystore keys** (experimental): face for apps that protect sign-in with a key; payments can be kept to fingerprint
- **Fluid Cloud**: shown during face recognition, on the lock screen too; adjustable length
- **Island** (experimental): adjustable width and height
- **NFC payment**: the island unfolds at a POS terminal and shows the result live
- **Success sounds**: separate for face and NFC, customizable
- **Per app**: most of the above can be set app by app
- **Backup**: export and import settings and sounds

### Installation

Requires ColorOS 17 and LSPosed with libxposed API 102.

1. Enable FacePass in LSPosed and select "System Framework", "System UI" and "NFC Service".
2. Reboot.
3. Open FacePass and choose the apps that should use face.

[More details](https://github.com/axiom-fn/FacePass)
