<h1>
  <img src="./res/logo.png" width="48" height="48" align="middle" alt=""> Ciphora
</h1>

<p>
  <a href="https://github.com/loganchef/Ciphora/releases"><img src="https://img.shields.io/github/v/release/loganchef/Ciphora?style=flat-square&amp;label=Version&amp;labelColor=263445&amp;color=0969b9" alt="Latest release"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-ARL--1.0-006f74?style=flat-square&amp;labelColor=263445" alt="ARL-1.0"></a>
  <a href="https://github.com/loganchef/Ciphora/stargazers"><img src="https://img.shields.io/github/stars/loganchef/Ciphora?style=flat-square&amp;label=Stars&amp;logo=github&amp;logoColor=white&amp;labelColor=263445&amp;color=536173" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/Rust-Tauri%202.0-a24a22?style=flat-square&amp;logo=rust&amp;logoColor=white&amp;labelColor=263445" alt="Rust + Tauri 2.0">
  <img src="https://img.shields.io/badge/React-18-087697?style=flat-square&amp;logo=react&amp;logoColor=61dafb&amp;labelColor=263445" alt="React 18">
</p>

<p>
  <strong>本地优先的密码管理器</strong><br>
  在本机管理密码和动态验证码，无需注册账号。<br>两台设备都离线时，也能用摄像头扫描屏幕，传输加密的密码库。
</p>

<p>
  <a href="https://github.com/loganchef/Ciphora/releases"><strong>下载</strong></a> ·
  <a href="https://www.bilibili.com/video/BV1B61ZBgEDb/">演示</a> ·
  <a href="https://github.com/loganchef/Ciphora/wiki">文档</a> ·
  <a href="https://github.com/loganchef/Ciphora/issues">Issues</a> ·
  <a href="./README.md">English</a>
</p>

<p>
  <img src="./readme_res/e4cab2de-bcb0-4d33-865a-814290f05c9d.png" width="100%" alt="Ciphora 操作面板，可添加密码、导入数据和导出备份">
</p>

- **整理密码库。** 登录信息、笔记、JSON 数据和 Base64 附件都能放在一起。你可以自定义分组和图标，批量移动条目并调整顺序。
- **快速登录。** 在应用内生成和验证 TOTP 动态验证码，也可以让[浏览器扩展](#浏览器自动填充)帮你填写账号、密码和六位验证码。
- **随身携带。** 用摄像头[扫描另一台设备的屏幕](#离线传输)，或将便携版和密码库一起放进 U 盘。

<details>
<summary>查看更多截图 · 解锁、密码库与设置</summary>

<p>
  <a href="./readme_res/d793f7c0-259d-4901-8a9a-3f428743a0ba.png"><img src="./readme_res/d793f7c0-259d-4901-8a9a-3f428743a0ba.png" width="32%" alt="输入主密码解锁"></a>
  <a href="./readme_res/41ae95d8-944c-48d6-b360-b5314f80b422.png"><img src="./readme_res/41ae95d8-944c-48d6-b360-b5314f80b422.png" width="32%" alt="在密码库中搜索条目和复制动态验证码"></a>
  <a href="./readme_res/38fe97b6-a6b3-4991-bc0a-6fc6fdf8ff9e.png"><img src="./readme_res/38fe97b6-a6b3-4991-bc0a-6fc6fdf8ff9e.png" width="32%" alt="调整通用设置"></a>
</p>

</details>

## 快速开始

<p><a href="https://github.com/loganchef/Ciphora/releases"><img src="https://img.shields.io/badge/Platforms-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux%20%C2%B7%20Android%20%C2%B7%20iOS-315d88?style=flat-square&amp;labelColor=263445" alt="Windows, macOS, Linux, Android and iOS"></a></p>

1. **[下载应用][releases]**，选择与你的操作系统和处理器匹配的安装包。
2. **创建密码库**，设置主密码并妥善保管。**Ciphora 无法重置主密码。**
3. **添加第一条登录信息**，也可以导入从 1Password、Bitwarden 或 KeePass 导出的 JSON 或 CSV 文件。Ciphora 同样支持导出这两种格式。

<details>
<summary>我的设备应该下载哪个文件？</summary>

| 平台 | 发布文件 |
| --- | --- |
| Windows · x64 | `Ciphora_*_x64-setup.exe` |
| Windows · x86 | `Ciphora_*_x86-setup.exe` |
| macOS · Apple 芯片 | `Ciphora_*_aarch64.dmg` |
| macOS · Intel 芯片 | `Ciphora_*_x64.dmg` |
| Linux · amd64 | `Ciphora_*_amd64.AppImage` |
| Android | `Ciphora_*.apk` |
| iOS | `Ciphora_*.ipa` |
| 桌面便携版 | `Ciphora_*-portable.zip` |
| 浏览器扩展 | `ciphora-extension-*.zip` |

</details>

<details>
<summary>从 U 盘运行便携版</summary>

解压 `Ciphora_*-portable.zip`，把 `portable` 标记文件和应用留在同一目录。检测到标记后，Ciphora 会把密码库、设置和设备 ID 存进同目录下的 `ciphora-data/` 文件夹。

- **Windows** — 运行 `.exe` 文件，系统需安装 WebView2。
- **macOS** — 打开解压目录中的 `Ciphora.app`。
- **Linux** — 运行解压目录中的 `.AppImage` 文件。

便携版和安装版使用相同的密码库加密方式。请妥善保管 U 盘，另存一份密码库备份。

</details>

## 离线传输

把电脑里的密码库复制到手机上，只要用手机摄像头扫描电脑屏幕。整个过程可以在两台设备都断网的情况下完成。

1. **在发送端**，勾选要分享的条目，设置分享密码（Share Password）。
2. **在接收端**，扫描屏幕上的动态彩码，使用分享密码解密收到的数据。

<p>
  <img src="./readme_res/image.png" width="600" alt="Cimbar 离线传输界面，左侧选取条目，右侧显示动态彩码">
</p>

**中途漏扫了几帧？** 继续扫描就好。Cimbar 使用喷泉码，摄像头采集到足够多的帧就能还原数据。分享密码会为本次传输再加一层加密保护。

<details>
<summary>查看动态彩码演示 · Cimbar BM 模式，GIF 约 9.8 MB</summary>

<p>
  <img src="./readme_res/cimbar-bm.gif" width="440" alt="Cimbar 在 BM 模式下的动态彩码">
</p>

</details>

<sub>离线传输基于 <a href="https://github.com/sz3">sz3</a> 开发的 <a href="https://github.com/sz3/libcimbar">libcimbar</a>（Color Icon Matrix Barcode）。</sub>

## 浏览器自动填充

可选的 Manifest V3 扩展支持 **Chrome、Edge 和 Brave**，可以填入登录信息和 TOTP 动态验证码。你也可以按当前网站搜索条目、一键复制、生成密码，或打开页面内的悬浮填充按钮。

开启自动填充后，只有当**恰好一条记录与当前网站的可注册域名完全匹配**时，扩展才会自动填写。授权在桌面端完成，浏览器扩展不会要求你输入主密码。

<details>
<summary>连接浏览器扩展</summary>

1. 在桌面端打开 **设置 → 通用 → 浏览器扩展桥接**，记下端口号，默认为 `37123`。
2. 从[发布页][releases]下载并解压 `ciphora-extension-*.zip`，或直接使用源码中的 [browser-extension/](./browser-extension/) 目录，无需编译。
3. 打开浏览器的扩展管理页（Chrome 为 `chrome://extensions`），启用**开发者模式**，选择**加载已解压的扩展程序**，选中上一步的文件夹。
4. 在扩展的 **Options** 中填入相同端口。点击扩展图标，选择 **Request authorization**，再到桌面端点击 **Allow**。
5. 根据需要启用 **Auto-fill login pages by domain**（按域名自动填充）或 **Show a floating fill button**（显示悬浮按钮）。悬浮按钮默认关闭。

</details>

<details>
<summary>本地连接与授权机制</summary>

- 桥接服务默认关闭，仅监听 `127.0.0.1`。服务会根据白名单检查请求来源，并限制授权失败后的重试频率。
- 授权会话只保存在内存中，采用 15 分钟滑动过期机制。扩展不会持久化保存令牌。
- 关闭浏览器、锁定密码库或重启 Ciphora 后，需要重新授权。密码库锁定时，数据接口返回 `401`。

</details>

[阅读浏览器扩展完整指南 →](./docs/BROWSER_EXTENSION.md)

## 密码库如何工作

Ciphora 采用**零知识设计**，主密码在本机验证。React 界面通过 Tauri 调用 Rust 核心，密钥的派生和使用都在核心中完成。

| 步骤 | 本机执行的操作 |
| --- | --- |
| 解锁 | 通过已保存的哈希值验证主密码。应用不会保存主密码本身。 |
| 派生密钥 | 使用 PBKDF2-HMAC-SHA256，结合主密码和设备独有的盐值派生密钥。 |
| 保存密码库 | 使用 AES-256-GCM 加密数据，解密时检查密文是否被篡改。 |
| 清除密钥 | 使用结束后，核心会清除内存中的密钥材料。 |

<details>
<summary>对比 Ciphora、Bitwarden、1Password 和 KeePass</summary>

安装包大小为估算值。功能与定价可能因平台、套餐和版本而异。

| 项目 | Ciphora | Bitwarden | 1Password | KeePass |
| --- | --- | --- | --- | --- |
| 源码许可 | ARL-1.0 | 开源 | 专有 | 开源 |
| 密码库存储 | 本地 | 云端或自建 | 云端 | 本地 |
| 内置摄像头传输 | Cimbar | 无 | 无 | 无 |
| 生成 TOTP 验证码 | 内置 | 付费 | 付费 | 插件 |
| Rust 加密后端 | 是 | 否 | 否 | 否 |
| 安装包大小 | < 10 MB | 80 MB | 100 MB | 5 MB |
| iOS 与 Android 共用代码 | 是 | 是 | 是 | 否 |
| 价格 | 免费 | 有免费版 | 付费 | 免费 |

</details>

## 常见问题

<details>
<summary>忘记主密码怎么办？</summary>

Ciphora 没有密码重置或找回服务。请将主密码副本放在安全的地方，与密码库备份分开保管。

</details>

<details>
<summary>设备丢了怎么办？</summary>

密码库文件经过加密。要在另一台设备上恢复访问，需要密码库副本和主密码。建议在随身设备之外另存一份备份。

</details>

<details>
<summary>没有摄像头也能传输吗？</summary>

可以。通过 U 盘、隔空投送（AirDrop）或可信的局域网共享，复制加密的密码库文件即可。

</details>

<details>
<summary>为什么用 Rust 处理加密？</summary>

Rust 可以控制敏感数据在内存中的存留时间，并在密钥离开作用域时使用 `zeroize` 清除。Tauri 将这些操作与 JavaScript 界面隔离。

</details>

<details>
<summary>手机和电脑用的是同一套代码吗？</summary>

两端共用 Rust 核心和 React 界面，Tauri 负责连接 Android 和 iOS 的原生功能。桌面端还支持最小化或关闭到系统托盘，双击托盘图标恢复窗口，也可以从托盘菜单退出。

</details>

## 从源码构建

请先安装 Node.js 18+、Rust 1.75+，并按平台准备好 [Tauri 构建环境](https://tauri.app/start/prerequisites/)。

```bash
git clone https://github.com/loganchef/Ciphora.git
cd Ciphora
npm install
```

### 桌面端

```bash
npm run tauri:dev     # 启动开发环境，支持热更新
npm run tauri:build   # 构建发布版本
```

<details>
<summary>Android</summary>

```bash
npm run tauri:android:init
npm run mobile:permissions  # 添加相机权限
npm run tauri:android:build
```

</details>

<details>
<summary>iOS · 需要 macOS 和 Xcode</summary>

```bash
npm run tauri:ios:init
npm run mobile:permissions  # 添加相机权限
npm run tauri:ios:dev       # 在模拟器上调试
npm run tauri:ios:build     # 构建发布版本
```

</details>

<details>
<summary>技术栈与依赖</summary>

| 模块 | 技术 |
| --- | --- |
| 核心 | Rust 1.75+、Tauri 2.0 |
| 密码学库 | `aes-gcm`、`argon2`、`sha2`、`rand` |
| 界面 | React 18、Vite 7、Tailwind CSS 4、Heroicons、Lucide |
| 国际化 | 前后端使用 i18next，自动识别系统语言，支持简体中文和英文 |
| 动态验证码 | `totp-lite` 与 Base32 |
| 移动端 | 通过 Tauri Bridge 接入 Android 的 Kotlin 和 iOS 的 Swift |

密码库采用二进制序列化。据项目介绍，即使密码库中有一万多条记录，解锁和搜索也能在毫秒级完成。

</details>

## 开发计划

- [x] 浏览器自动填充 · [预览版](./browser-extension/)
- [ ] 支持 YubiKey 等硬件密钥
- [ ] 保留密码库历史记录，支持恢复修改前的内容
- [ ] 导出受密码保护的 ZIP 文件
- [ ] 支持更多语言
- [ ] 通过可信联系人紧急解锁

## 参与贡献

修复问题或改进翻译，可以直接提交 Pull Request。开发新功能前，请先[发起讨论][issues]，方便大家确认需求范围。

**发现安全问题？** 请通过 [GitHub Security Advisories](https://github.com/loganchef/Ciphora/security/advisories) 私下报告。

### 支持 Ciphora

<p><a href="https://github.com/sponsors/loganchef"><img src="https://img.shields.io/badge/Sponsor-loganchef-b03770?style=flat-square&amp;logo=githubsponsors&amp;logoColor=ffb5d5&amp;labelColor=263445" alt="GitHub Sponsors"></a></p>

我利用业余时间独立维护 Ciphora。项目没有风险投资，也没有订阅费、广告或遥测。如果用得顺手，欢迎[在 GitHub 上点一颗星](https://github.com/loganchef/Ciphora)，让更多人发现它。

<details>
<summary>使用微信支付或支付宝赞助</summary>

<p>
  <img src="./readme_res/wechatpay.png" height="140" alt="微信支付">&emsp;
  <img src="./readme_res/alipay.png" height="140" alt="支付宝">
</p>

如需署名，请在 [Issues][issues] 留下你的昵称。

</details>

<img src="./readme_res/sponsors/1764307417756.jpg" width="28" height="28" alt="" align="middle"> &nbsp; 感谢 **悟吉** 对 Ciphora 的支持。

## 许可协议

Ciphora 采用源码可见的 [AlephN Reciprocal License 1.0](./LICENSE)（ARL-1.0）。该协议尚未获得 OSI 批准，详见 [NOTICE.txt](./NOTICE.txt)。

<sub>版权所有 © 2026 <a href="https://github.com/loganchef">loganchef</a></sub>

[releases]: https://github.com/loganchef/Ciphora/releases
[issues]: https://github.com/loganchef/Ciphora/issues
