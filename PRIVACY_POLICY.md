# 隐私政策 / Privacy Policy

**更新日期 / Last Updated**：2026-12-19  
**应用名称 / App Name**：Neko音乐 (NekoMusic for iOS)  
**开发者 / Developer**：千夏 (Chiho)  
**联系邮箱 / Contact Email**：[i@kiho.cc](mailto:i@kiho.cc)

---

## 中文版

欢迎使用 **Neko音乐（NekoMusic for iOS）**。我们高度重视你的个人隐私与数据安全。本隐私政策旨在清晰说明本应用如何处理你的信息。

### 1. 应用性质与零追踪承诺
- 本应用是一款**本地优先（Local-First）**的音乐播放器，同时支持连接用户自行部署的兼容自建音乐服务器（BYOS）。
- 本应用**不接入任何第三方广告 SDK、行为统计 SDK、崩溃追踪 SDK 或跨应用广告标识符（IDFA）**，不会出售、出租或向任何第三方共享你的个人数据。

### 2. 仅保存在本机的数据
以下数据仅存储在你的设备本地，不会回传给开发者：
- **账户认证凭证（Token）**：加密保存在 iOS 系统 Keychain 中，退出登录或清除服务器配置时立即删除。
- **播放与偏好配置**：服务器地址、外观主题、歌词样式、播放队列、最近播放、本地收藏与屏蔽用户列表保存在设备本地存储及 App Group（仅用于桌面小组件同步当前播放状态）。
- **本地音乐与缓存**：你主动导入的本地音频、同名 `.lrc` 歌词、自定义背景图片、封面图片缓存与离线音频缓存保存在应用私有沙盒目录中；你可随时在应用内「设置 → 空间管理」中查看或一键清空。

### 3. 系统权限使用说明（全部按需申请）
- **麦克风（可选）**：仅在你主动点击「听歌识曲」时临时录制最长约 20 秒环境音频用于识别匹配，识别完成后立即丢弃，不在设备或开发者处保留录音文件。
- **相机（可选）**：仅在你主动使用「扫码登录」为桌面端授权时调用摄像头识别二维码，不保存任何照片或视频。
- **照片图库（可选）**：采用系统原生照片选择器（`PhotosPicker`），仅读取你主动选中的单张图片作为页面背景，不申请全量相册访问权限。
- **本地文件（可选）**：仅在你主动选择导入本地音频或 `.lrc` 歌词时访问你指定的文件。
- **通知（可选）**：仅在你连接服务器并主动开启后，用于接收站内消息提醒。

### 4. 自建服务器通信说明
在纯本地模式下，本应用不发起任何内容相关的网络请求。当你主动配置并连接在线服务器后，本应用仅与你输入的服务器地址直接通信。你所连接服务器的数据存储、账户安全及隐私保护实践由该服务器运营者自行负责。

### 5. 你的权利与数据删除
你可以随时在应用内退出登录、清空空间缓存、删除本地导入音频或直接卸载本应用，以彻底清除本机保存的全部数据。

### 6. 未成年人保护
我们非常重视未成年人的隐私保护。如你为未成年人，请在监护人指导与同意下使用本应用。

### 7. 联系我们
如你对本隐私政策有任何疑问、建议或数据隐私相关请求，请发送邮件至 **[i@kiho.cc](mailto:i@kiho.cc)**，我们将在合理期限内回复。

---

## English Version

Welcome to **NekoMusic for iOS**. We respect your privacy and are committed to protecting your personal data.

### 1. Local-First & Zero Tracking
- NekoMusic for iOS is a **Local-First** music player with optional support for user-configured self-hosted music servers (**BYOS**).
- The app contains **no third-party advertising SDKs, analytics SDKs, crash trackers, or IDFA tracking**. We do not sell, rent, or share your personal data with third parties.

### 2. On-Device Data Only
All application data is stored locally on your device and is never transmitted to the developer:
- **Authentication Tokens**: Stored securely in the iOS Keychain and removed immediately upon sign-out or server removal.
- **Preferences & Playback State**: Server URL, UI theme, lyric styles, playback queue, play history, local favorites, and blocked user list are stored locally (and in the app's private App Group solely to update Home Screen Widgets).
- **Local Audio & Caches**: User-imported audio files, `.lrc` lyrics, custom background images, cover caches, and offline audio caches are stored in the app's private sandbox and can be cleared anytime in **Settings → Storage Management**.

### 3. Optional System Permissions
- **Microphone**: Used solely when you initiate Music Recognition (captures up to ~20 seconds temporarily for matching; never saved).
- **Camera**: Used solely when you scan a QR code to authorize a desktop/web session; no photos or videos are saved.
- **Photos**: Uses Apple's system `PhotosPicker` to read only the single image you choose for a custom background without requesting full photo library access.
- **Files**: Accesses only the audio or `.lrc` files you explicitly pick to import.
- **Notifications**: Optional; used only if enabled while connected to a server.

### 4. Self-Hosted Servers
In Local Mode, no content network requests are made. When you connect to a server, the app communicates exclusively with the server URL you entered. Data handling on that server is governed by its administrator.

### 5. Data Deletion & Contact
You can delete all local data anytime via Sign Out, Storage Management, removing local tracks, or uninstalling the app. For any privacy inquiries, please contact **[i@kiho.cc](mailto:i@kiho.cc)**.
