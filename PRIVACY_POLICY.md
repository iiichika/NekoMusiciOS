# 隐私政策 - Neko歌姬计划 (Neko Music for iOS)

> 我们如何收集、使用、保存与保护你的信息。  
> **更新日期 / Last Updated**：2026-12-21 · **开发者 / Developer**：千夏 (Chiho) · **联系邮箱 / Contact**：[i@kiho.cc](mailto:i@kiho.cc)

---

## 一、总则

本隐私政策适用于由千夏 (Chiho) 开发的闭源原生 Apple 客户端 **Neko歌姬计划（Neko Music for iOS / iPadOS / watchOS）**。  
本应用是一款双功能音乐播放器：既支持纯本地离线音频播放，也支持用户自行配置并连接兼容的自建音乐服务器（BYOS）。本应用本身不内置任何曲库，无应用内购买，也不接入任何第三方广告、行为统计或追踪 SDK。

---

## 二、我们收集与处理的信息

### 1. 仅保存在本机的数据（不回传开发者）
- **登录凭证（Token）**：采用 iOS 系统 Keychain 加密保存，退出登录或清除服务器配置时立即删除。
- **播放与界面偏好**：服务器地址、主题风格、歌词排版、播放队列、最近播放、本地收藏与屏蔽用户列表保存在本机存储及私有 App Group（仅用于桌面小组件同步播放状态）。
- **本地音乐与私有缓存**：你主动导入的音频与 `.lrc` 歌词、自定义背景图片、封面缓存与离线音频缓存保存在应用私有沙盒内，可随时在「设置 → 空间管理」一键清空。

### 2. 连接在线服务器时的必要通信数据
在纯本地模式下，本应用不发起任何内容相关的网络请求。当你主动连接自建服务器（或演示服务器）后，仅在实现对应功能时向你输入的服务器传输必要数据，**绝不用于跨应用追踪或广告**：
- **账号信息与标识符**：用户名、邮箱、用户 ID，用于登录认证、个人资料展示与歌单/收藏同步。
- **用户内容**：你主动创建/编辑的歌单与发表的评论内容。
- **音频数据（听歌识曲）**：仅在你主动点击「听歌识曲」时临时录制最长约 20 秒环境音频用于匹配，识别完成后立即丢弃，不在本机或开发者处保留录音文件。

### 3. 系统权限说明（全部按需申请）
- **麦克风（可选）**：仅用于「听歌识曲」临时录音匹配。
- **相机（可选）**：仅用于扫描桌面端/网页端登录授权二维码，不保存照片或视频。
- **照片图库（可选）**：通过系统原生 `PhotosPicker` 仅读取你主动选中的单张背景图片，不申请全量相册权限。
- **本地文件（可选）**：仅在你主动导入音频或 `.lrc` 歌词时访问所选文件。
- **通知（可选）**：仅在连服并主动开启后接收站内消息提醒。

---

## 三、信息的使用与保护

- 收集或传输的信息**仅用于提供、维护与改进音乐播放及同步服务**。
- **绝不向第三方出售、出租或共享你的个人信息**，零广告 SDK、零统计 SDK、零 IDFA 追踪。
- 采用系统 Keychain 加密、HTTPS 安全传输（ATS）及应用私有沙盒隔离等访问控制措施保护数据安全。
- 你所连接的自建服务器侧的数据存储、访问日志与隐私安全实践由对应服务器管理员负责。

---

## 四、你的权利

- **查看与管理**：可随时在应用内查看账号资料、管理屏蔽用户列表与本地曲库。
- **清除与删除**：可随时退出登录、在「设置 → 空间管理」清空缓存、移除本地音频或直接卸载本应用清除全部本机数据；如需删除你在演示服务器上的账号及相关数据，可联系对应服务器管理员或开发者处理。
- **举报与屏蔽**：在评论区可随时举报违规内容（立即本地隐藏）或屏蔽任意用户。
- **联系我们**：可通过 **[i@kiho.cc](mailto:i@kiho.cc)** 联系开发者千夏 (Chiho) 行使你的各项隐私权利，我们将在合理期限内回复。

---

## English Summary

**Neko Music (for iOS / iPadOS / watchOS)** is a closed-source native music player developed by **Chiho** supporting both offline local playback and user-configured self-hosted music servers (BYOS).
- **Zero Tracking**: No third-party ads, analytics, or IDFA tracking SDKs. We never sell or share personal data.
- **On-Device Storage**: Auth tokens are encrypted in iOS Keychain; preferences, local music, and caches stay in private app sandbox storage.
- **Server Communication (When Connected)**: Only transmits data necessary for app functionality to the server URL you enter — account identifiers (sign-in & sync), user content (playlists & comments), and temporary ~20s audio clips when you initiate Music Recognition (discarded immediately after matching, not linked to your identity, never used for tracking).
- **Your Rights & Contact**: Clear local data anytime via Sign Out, Storage Management, or uninstalling the app. For privacy inquiries or data deletion requests, contact **[i@kiho.cc](mailto:i@kiho.cc)**.
