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
  <strong>A local-first password manager</strong><br>
  Manage passwords and one-time codes on your device without an account.<br>Transfer your encrypted vault by scanning a screen, even when both devices are offline.
</p>

<p>
  <a href="https://github.com/loganchef/Ciphora/releases"><strong>Download</strong></a> ·
  <a href="https://www.bilibili.com/video/BV1B61ZBgEDb/">Demo</a> ·
  <a href="https://github.com/loganchef/Ciphora/wiki">Docs</a> ·
  <a href="https://github.com/loganchef/Ciphora/issues">Issues</a> ·
  <a href="./README_CN.md">中文</a>
</p>

<p>
  <img src="./readme_res/e4cab2de-bcb0-4d33-865a-814290f05c9d.png" width="100%" alt="Ciphora dashboard showing password creation, import and backup controls">
</p>

- **Organize your vault.** Keep notes, JSON and Base64 attachments alongside your logins. Create groups with custom icons, move entries in batches and reorder them.
- **Sign in faster.** Generate and verify one-time codes (TOTP) in the app, or use [browser autofill](#browser-autofill) for logins and six-digit codes.
- **Switch devices.** [Scan the screen](#offline-transfer) to copy your vault, or run the portable edition from a USB drive.

<details>
<summary>More screenshots · Unlock, vault and settings</summary>

<p>
  <a href="./readme_res/d793f7c0-259d-4901-8a9a-3f428743a0ba.png"><img src="./readme_res/d793f7c0-259d-4901-8a9a-3f428743a0ba.png" width="32%" alt="Unlock the vault with a master password"></a>
  <a href="./readme_res/41ae95d8-944c-48d6-b360-b5314f80b422.png"><img src="./readme_res/41ae95d8-944c-48d6-b360-b5314f80b422.png" width="32%" alt="Search vault entries and copy a TOTP code"></a>
  <a href="./readme_res/38fe97b6-a6b3-4991-bc0a-6fc6fdf8ff9e.png"><img src="./readme_res/38fe97b6-a6b3-4991-bc0a-6fc6fdf8ff9e.png" width="32%" alt="Change general settings"></a>
</p>

</details>

## Get started

<p><a href="https://github.com/loganchef/Ciphora/releases"><img src="https://img.shields.io/badge/Platforms-Windows%20%C2%B7%20macOS%20%C2%B7%20Linux%20%C2%B7%20Android%20%C2%B7%20iOS-315d88?style=flat-square&amp;labelColor=263445" alt="Windows, macOS, Linux, Android and iOS"></a></p>

1. **[Download the app][releases]** for your device. Choose the installer that matches your operating system and processor.
2. **Create a vault** and choose a master password. Keep a copy of the password somewhere safe. **Ciphora cannot reset it.**
3. **Add your first login** or import a JSON or CSV export from 1Password, Bitwarden or KeePass. Ciphora also exports to JSON and CSV.

<details>
<summary>Which file should I download?</summary>

| Platform | Release file |
| --- | --- |
| Windows · x64 | `Ciphora_*_x64-setup.exe` |
| Windows · x86 | `Ciphora_*_x86-setup.exe` |
| macOS · Apple silicon | `Ciphora_*_aarch64.dmg` |
| macOS · Intel | `Ciphora_*_x64.dmg` |
| Linux · amd64 | `Ciphora_*_amd64.AppImage` |
| Android | `Ciphora_*.apk` |
| iOS | `Ciphora_*.ipa` |
| Portable desktop app | `Ciphora_*-portable.zip` |
| Browser extension | `ciphora-extension-*.zip` |

</details>

<details>
<summary>Run the portable edition from a USB drive</summary>

Extract `Ciphora_*-portable.zip`. Keep the `portable` marker next to the app. With this marker present, Ciphora saves the vault, settings and device ID in the adjacent `ciphora-data/` folder.

- **Windows** — Run the `.exe`. WebView2 is required.
- **macOS** — Open `Ciphora.app` from the extracted folder.
- **Linux** — Run the `.AppImage` from the extracted folder.

The portable edition uses the same vault encryption as the installed app. Keep the drive safe and back up the vault separately.

</details>

## Offline transfer

To copy a vault from your laptop to your phone, point the phone’s camera at the laptop screen. Both devices can stay offline.

1. **On the sending device**, select the entries to share and set a **Share Password**.
2. **On the receiving device**, scan the moving color pattern and use the Share Password to open the transfer.

<p>
  <img src="./readme_res/image.png" width="600" alt="Cimbar transfer screen with selected entries on the left and a color barcode on the right">
</p>

**Missed a few frames?** Keep scanning. Cimbar uses fountain codes to reconstruct the data once the camera has captured enough frames. The Share Password adds a separate layer of encryption to the transfer.

<details>
<summary>See the moving barcode · Cimbar BM mode, 9.8 MB GIF</summary>

<p>
  <img src="./readme_res/cimbar-bm.gif" width="440" alt="Animated Cimbar barcode in BM mode">
</p>

</details>

<sub>Built with <a href="https://github.com/sz3/libcimbar">libcimbar</a> (Color Icon Matrix Barcode) by <a href="https://github.com/sz3">sz3</a>.</sub>

## Browser autofill

The optional Manifest V3 extension for **Chrome, Edge and Brave** fills logins and TOTP codes. You can also search by site, copy a value, generate a password or show a floating fill button.

With automatic filling enabled, Ciphora fills a login only when **exactly one entry matches the site’s registrable domain**. You approve access in the desktop app. The extension never asks for your master password.

<details>
<summary>Connect the browser extension</summary>

1. In the desktop app, turn on **Settings → General → Browser extension bridge**. Note the port, which defaults to `37123`.
2. Unzip `ciphora-extension-*.zip` from [Releases][releases] or use the [browser-extension/](./browser-extension/) source folder directly. No build step is required.
3. Open the browser’s extensions page (`chrome://extensions` in Chrome). Enable **Developer mode**, choose **Load unpacked** and select the folder.
4. In the extension’s **Options**, enter the same port. Click the extension icon, select **Request authorization** and click **Allow** in Ciphora.
5. Optionally enable **Auto-fill login pages by domain** or **Show a floating fill button**. The floating button is off by default.

</details>

<details>
<summary>How the local connection and authorization work</summary>

- The bridge is off by default. It listens only on `127.0.0.1`, checks the request origin against an allowlist and rate-limits failed authorization attempts.
- Authorization creates an in-memory session with a sliding 15-minute timeout. The extension stores no persistent token.
- Closing the browser, locking the vault or restarting Ciphora requires another approval. Data endpoints return `401` while the vault is locked.

</details>

[Read the browser extension guide →](./docs/BROWSER_EXTENSION.md)

## How the vault works

In Ciphora’s **zero-knowledge** design, your device verifies the master password locally. The React interface calls the Rust core through Tauri. The core derives and uses the encryption key without passing it to the interface.

| Step | What happens on your device |
| --- | --- |
| Unlock | Ciphora verifies the master password against a stored hash. It never saves the password itself. |
| Derive the key | PBKDF2-HMAC-SHA256 combines your master password with a device-specific salt. |
| Save the vault | AES-256-GCM encrypts the data and detects changes to the encrypted file during decryption. |
| Clear the key | The core clears key material from memory after use. |

<details>
<summary>Compare Ciphora, Bitwarden, 1Password and KeePass</summary>

Package sizes are approximate. Features and pricing can vary by platform, plan and release.

| Feature | Ciphora | Bitwarden | 1Password | KeePass |
| --- | --- | --- | --- | --- |
| Source access | ARL-1.0 | Open source | Proprietary | Open source |
| Vault storage | Local | Cloud or self-hosted | Cloud | Local |
| Built-in camera transfer | Cimbar | No | No | No |
| TOTP generation | Included | Paid | Paid | Plugin |
| Rust cryptography backend | Yes | No | No | No |
| Installer size | < 10 MB | 80 MB | 100 MB | 5 MB |
| Shared iOS and Android codebase | Yes | Yes | Yes | No |
| Pricing | Free | Free tier | Paid | Free |

</details>

## FAQ

<details>
<summary>What if I forget my master password?</summary>

There is no password reset or recovery service. Store a copy of the master password in a safe place, separate from the vault backup.

</details>

<details>
<summary>What if I lose my device?</summary>

The vault file is encrypted. To restore access on another device, you need a copy of the vault and your master password. Keep a backup somewhere other than the device you carry.

</details>

<details>
<summary>Can I transfer a vault without a camera?</summary>

Yes. Copy the encrypted vault file using a USB drive, AirDrop or a local network share you trust.

</details>

<details>
<summary>Why use Rust for cryptography?</summary>

Rust lets the core control the lifetime of sensitive data and clear keys with `zeroize` when they go out of scope. Tauri separates this work from the JavaScript interface.

</details>

<details>
<summary>What do the mobile and desktop apps share?</summary>

They share the Rust core and React interface. Tauri connects the app to native Android and iOS features. On desktop, you can minimize or close to the system tray, double-click to restore and quit from the tray menu.

</details>

## Build from source

Install Node.js 18+, Rust 1.75+ and the [Tauri prerequisites](https://tauri.app/start/prerequisites/) for your platform.

```bash
git clone https://github.com/loganchef/Ciphora.git
cd Ciphora
npm install
```

### Desktop

```bash
npm run tauri:dev     # Start with hot reload
npm run tauri:build   # Build a release
```

<details>
<summary>Android</summary>

```bash
npm run tauri:android:init
npm run mobile:permissions  # Add camera permission
npm run tauri:android:build
```

</details>

<details>
<summary>iOS · macOS and Xcode required</summary>

```bash
npm run tauri:ios:init
npm run mobile:permissions  # Add camera permission
npm run tauri:ios:dev       # Run in the simulator
npm run tauri:ios:build     # Build a release
```

</details>

<details>
<summary>Technology and dependencies</summary>

| Layer | Components |
| --- | --- |
| Core | Rust 1.75+, Tauri 2.0 |
| Cryptography | `aes-gcm`, `argon2`, `sha2`, `rand` |
| Interface | React 18, Vite 7, Tailwind CSS 4, Heroicons, Lucide |
| Localization | i18next in the UI and backend, with automatic language detection for English and Chinese |
| One-time codes | `totp-lite` with Base32 |
| Mobile | Kotlin for Android and Swift for iOS via Tauri Bridge |

The vault uses binary serialization. The project reports that it can unlock and search a vault of over 10,000 entries in milliseconds.

</details>

## Roadmap

- [x] Browser autofill · [early preview](./browser-extension/)
- [ ] YubiKey and other hardware keys
- [ ] Vault history and non-destructive edits
- [ ] Password-protected ZIP exports
- [ ] Additional languages
- [ ] Emergency access through a trusted contact

## Contribute

Pull requests for fixes and translations are welcome. For a new feature, [open an issue][issues] first so we can agree on the scope.

**Found a security issue?** [Report it privately through GitHub Security Advisories](https://github.com/loganchef/Ciphora/security/advisories).

### Support Ciphora

<p><a href="https://github.com/sponsors/loganchef"><img src="https://img.shields.io/badge/Sponsor-loganchef-b03770?style=flat-square&amp;logo=githubsponsors&amp;logoColor=ffb5d5&amp;labelColor=263445" alt="GitHub Sponsors"></a></p>

I build Ciphora in my spare time, without venture funding, subscriptions, ads or telemetry. If you use it, a [star on GitHub](https://github.com/loganchef/Ciphora) helps others find it.

<details>
<summary>Support via WeChat Pay or Alipay</summary>

<p>
  <img src="./readme_res/wechatpay.png" height="140" alt="WeChat Pay">&emsp;
  <img src="./readme_res/alipay.png" height="140" alt="Alipay">
</p>

If you’d like to be listed, leave your preferred display name in [Issues][issues].

</details>

<img src="./readme_res/sponsors/1764307417756.jpg" width="28" height="28" alt="" align="middle"> &nbsp; Thank you, **悟吉**, for supporting Ciphora.

## License

Ciphora is source-available under the [AlephN Reciprocal License 1.0](./LICENSE) (ARL-1.0). The Open Source Initiative (OSI) has not approved this license. See [NOTICE.txt](./NOTICE.txt).

<sub>Copyright © 2026 <a href="https://github.com/loganchef">loganchef</a></sub>

[releases]: https://github.com/loganchef/Ciphora/releases
[issues]: https://github.com/loganchef/Ciphora/issues
