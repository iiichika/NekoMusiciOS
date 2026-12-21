# 隐私政策 / Privacy Policy / プライバシーポリシー

**应用名称 / App Name / アプリ名**：Neko歌姬计划 (Neko Music for iOS / iPadOS / watchOS)  
**开发者 / Developer / 開発者**：Fantasy Network「梦幻网络」  
**联系邮箱 / Contact Email / お問い合わせ**：[support@nekocore.cn](mailto:support@nekocore.cn)  
**更新日期 / Last Updated / 最終更新日**：2026-12-21

- [简体中文](#简体中文)
- [English](#english)
- [日本語](#日本語)

---

## 简体中文

### 一、总则
本隐私政策适用于由 **Fantasy Network「梦幻网络」** 开发的闭源原生 Apple 客户端 **Neko歌姬计划（Neko Music for iOS / iPadOS / watchOS）**。  
本应用是一款支持纯本地离线播放与自建音乐服务器（BYOS）的双功能音乐播放器，本身不内置任何曲库，无应用内购买，也不接入任何第三方广告、行为统计或追踪 SDK。

### 二、我们收集与处理的信息

#### 1. 仅保存在本机的数据（不回传开发者）
- **登录凭证（Token）**：采用 iOS 系统 Keychain 加密保存，退出登录或清除服务器配置时立即删除。
- **播放与界面偏好**：服务器地址、外观主题、歌词排版、播放队列、最近播放、本地收藏与屏蔽用户列表保存在本机存储及私有 App Group（仅用于桌面小组件同步播放状态）。
- **本地音乐与私有缓存**：你主动导入的音频与 `.lrc` 歌词、自定义背景图片、封面缓存与离线音频缓存保存在应用私有沙盒内，可随时在「设置 → 空间管理」一键清空。

#### 2. 连接在线服务器时的必要通信数据
在纯本地模式下，本应用不发起任何内容相关的网络请求。当你主动连接自建服务器（或演示服务器）后，仅在实现对应功能时向你配置的服务器传输以下必要数据，**绝不用于跨应用追踪或广告**：
- **账号信息与标识符**：用户名、邮箱、用户 ID，用于登录认证、个人资料展示与歌单/收藏同步。
- **用户内容**：你主动创建/编辑的歌单与发表的评论内容。
- **音频数据（听歌识曲）**：仅在你主动点击「听歌识曲」时临时录制最长约 20 秒环境音频用于匹配，识别完成后立即丢弃，不在本机或开发者处保留录音文件。

#### 3. 系统权限说明（全部按需申请）
- **麦克风（可选）**：仅用于「听歌识曲」临时录音匹配。
- **相机（可选）**：仅用于扫描桌面端/网页端登录授权二维码，不保存照片或视频。
- **照片图库（可选）**：通过系统原生 `PhotosPicker` 仅读取你主动选中的单张背景图片，不申请全量相册权限。
- **本地文件（可选）**：仅在你主动导入本地音频或 `.lrc` 歌词时访问所选文件。
- **通知（可选）**：仅在连服并主动开启后接收站内消息提醒。

### 三、信息的使用与保护
- 收集或传输的信息**仅用于提供、维护与改进音乐播放及同步服务**。
- **绝不向第三方出售、出租或共享你的个人信息**，零广告 SDK、零统计 SDK、零 IDFA 追踪。
- 采用系统 Keychain 加密、HTTPS 安全传输（ATS）及应用私有沙盒隔离等措施保护数据安全。
- 你所连接自建服务器侧的数据存储、访问日志与隐私安全实践由对应服务器管理员负责。

### 四、你的权利
- **查看与管理**：可随时在应用内查看账号资料、管理屏蔽用户列表与本地曲库。
- **清除与删除**：可随时退出登录、在「设置 → 空间管理」清空缓存、移除本地音频或直接卸载本应用清除全部本机数据；如需删除在演示服务器上的账号及相关数据，可联系我们处理。
- **举报与屏蔽**：在评论区可随时举报违规内容（立即本地隐藏）或屏蔽任意用户。
- **联系我们**：可通过 **[support@nekocore.cn](mailto:support@nekocore.cn)** 联系 Fantasy Network「梦幻网络」行使查询、更正、删除或投诉权利，我们将在合理期限内回复。

---

## English

### 1. General
This Privacy Policy applies to **Neko Music (for iOS / iPadOS / watchOS)**, a closed-source native Apple client developed by **Fantasy Network「梦幻网络」**.  
Neko Music is a dual-mode music player supporting both offline local playback and user-configured self-hosted music servers (BYOS). The app does not bundle any music catalog, contains no in-app purchases, and integrates zero third-party advertising, analytics, or tracking SDKs.

### 2. Information We Collect and Process

#### 1. Data Stored Only on Your Device (Never Sent to the Developer)
- **Authentication Tokens**: Encrypted and stored in the iOS Keychain; deleted immediately upon sign-out or server removal.
- **Playback & UI Preferences**: Server URL, theme style, lyric layout, playback queue, recent history, local favorites, and blocked users list are stored locally and in a private App Group (solely to sync playback state with Home Screen Widgets).
- **Local Audio & Private Caches**: User-imported audio files and `.lrc` lyrics, custom background photos, artwork caches, and offline audio caches are stored inside the app's private sandbox and can be cleared anytime in **Settings → Storage Management**.

#### 2. Necessary Data Transmitted When Connected to an Online Server
In Local Mode, the app makes no content-related network requests. When you connect to a self-hosted server (or demo server), only data required for the requested feature is sent directly to the server URL you entered, and it is **never used for cross-app tracking or advertising**:
- **Account Information & Identifiers**: Username, email address, and user ID for authentication, profile display, and syncing playlists/favorites.
- **User Content**: Playlists you create/edit and comments you post.
- **Audio Data (Music Recognition)**: When you tap Music Recognition, a temporary ambient audio clip (up to ~20 seconds) is captured solely for acoustic matching and discarded immediately afterward; no recording is stored on-device or by the developer.

#### 3. Optional System Permissions (Requested Only on Demand)
- **Microphone (Optional)**: Used solely for temporary audio capture during Music Recognition.
- **Camera (Optional)**: Used solely to scan QR codes for desktop/web login authorization; no photos or videos are saved.
- **Photos (Optional)**: Uses Apple's system `PhotosPicker` to read only the single image you choose as a custom background without requesting full photo library access.
- **Local Files (Optional)**: Accesses only the audio or `.lrc` files you explicitly select to import.
- **Notifications (Optional)**: Used only when connected to a server and explicitly enabled by you.

### 3. Use and Protection of Information
- Information is used **exclusively to provide, maintain, and improve music playback and synchronization services**.
- **We never sell, rent, or share your personal information with third parties** — zero ad SDKs, zero analytics SDKs, zero IDFA tracking.
- Data security is protected via iOS Keychain encryption, HTTPS transport security (ATS), and private app sandbox isolation.
- Data storage, access logs, and privacy practices on any self-hosted server you connect to are governed by that server's administrator.

### 4. Your Rights
- **Access & Management**: View your account details, manage blocked users, and manage local tracks anytime within the app.
- **Clearing & Deletion**: Sign out, clear caches in **Settings → Storage Management**, remove local tracks, or uninstall the app to erase all on-device data. To request deletion of a demo server account and related data, please contact us.
- **Reporting & Blocking**: Report objectionable comments (hidden locally immediately) or block any user anytime in the comments section.
- **Contact Us**: Contact **Fantasy Network「梦幻网络」** at **[support@nekocore.cn](mailto:support@nekocore.cn)** to exercise your rights of access, correction, deletion, or inquiry. We will respond within a reasonable timeframe.

---

## 日本語

### 一、総則
本プライバシーポリシーは、**Fantasy Network「梦幻网络」** が開発するクローズドソースのネイティブ Apple クライアント **Neko Music（iOS / iPadOS / watchOS 版）** に適用されます。  
本アプリは、ローカルでのオフライン再生と、ユーザーが独自に構築した音楽サーバー（BYOS）への接続の両方に対応するデュアル機能音楽プレイヤーです。楽曲カタログを内蔵せず、アプリ内課金もなく、サードパーティ製の広告・解析・トラッキング SDK は一切組み込んでいません。

### 二、収集および処理する情報

#### 1. 端末内のみに保存されるデータ（開発者へ送信されません）
- **ログイン認証情報（トークン）**：iOS の Keychain に暗号化して保存され、ログアウトまたはサーバー設定の削除時に直ちに削除されます。
- **再生および表示設定**：サーバー URL、テーマスタイル、歌詞レイアウト、再生キュー、再生履歴、ローカルお気に入り、ブロック済みユーザー一覧は端末内およびプライベート App Group（ホーム画面ウィジェットとの再生状態同期専用）に保存されます。
- **ローカル音楽およびプライベートキャッシュ**：ユーザーがインポートした音声ファイルや `.lrc` 歌詞、カスタム背景画像、ジャケットキャッシュ、オフライン音声キャッシュはアプリのプライベートサンドボックス内に保存され、「設定 → ストレージ管理」からいつでも一括削除できます。

#### 2. オンラインサーバー接続時に送信される必要最小限のデータ
ローカルモードではコンテンツ関連の通信を一切行いません。自前サーバー（またはデモサーバー）に接続した場合に限り、該当機能の提供に必要な以下のデータのみを入力先のサーバーへ送信します。**クロスアプリ追跡や広告目的には一切使用しません**：
- **アカウント情報および識別子**：ユーザー名、メールアドレス、ユーザー ID（認証、プロフィール表示、プレイリスト・お気に入り同期のため）。
- **ユーザーコンテンツ**：ユーザーが作成・編集したプレイリストおよび投稿したコメント内容。
- **音声データ（楽曲認識）**：「楽曲認識」を実行した際のみ、最大約 20 秒の周囲音声を一時的に録音して照合に利用し、照合完了後に直ちに破棄します。録音ファイルは端末内にも開発者側にも保存されません。

#### 3. システム権限について（すべて必要時のみ要求）
- **マイク（任意）**：「楽曲認識」の一時的な録音照合にのみ使用します。
- **カメラ（任意）**：PC / Web 版ログイン承認用の QR コード読み取りにのみ使用し、写真や動画は保存しません。
- **写真ライブラリ（任意）**：システム標準の `PhotosPicker` を使用し、ユーザーが背景用に選択した 1 枚の画像のみを読み込みます（ライブラリ全体へのアクセス権限は要求しません）。
- **ローカルファイル（任意）**：ユーザーが明示的に選択した音声または `.lrc` ファイルのインポート時にのみアクセスします。
- **通知（任意）**：サーバー接続中にユーザーが有効にした場合のみ、サーバーからの通知受信に使用します。

### 三、情報の利用と保護
- 情報は**音楽再生および同期サービスの提供・維持・改善のみ**に使用します。
- **個人情報を第三者へ販売、貸与、または共有することは一切ありません**（広告 SDK・解析 SDK・IDFA トラッキングはすべてゼロ）。
- iOS Keychain による暗号化、HTTPS 通信（ATS）、およびプライベートサンドボックス分離によりデータ安全性を保護します。
- 接続先の自前サーバーにおけるデータ保存、アクセスログおよびプライバシー管理は、当該サーバーの管理者によって管理されます。

### 四、ユーザーの権利
- **閲覧と管理**：アプリ内からいつでもアカウント情報、ブロック済みユーザー一覧、ローカル曲庫を確認・管理できます。
- **消去と削除**：ログアウト、「設定 → ストレージ管理」でのキャッシュ削除、ローカル音声の削除、またはアプリのアンインストールにより端末内データを完全に消去できます。デモサーバー上のアカウントや関連データの削除をご希望の場合はお問い合わせください。
- **通報とブロック**：コメント欄からいつでも不適切なコンテンツを通報（直ちにローカル非表示）または任意のユーザーをブロックできます。
- **お問い合わせ**：情報の照会、訂正、削除、その他のお問い合わせは **[support@nekocore.cn](mailto:support@nekocore.cn)**（Fantasy Network「梦幻网络」）までご連絡ください。合理的な期間内に対応いたします。
