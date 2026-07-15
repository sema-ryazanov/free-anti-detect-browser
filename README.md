<p align="center">
  <img src="banner.svg" alt="Free Anti-Detect Browser" width="900"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-blue?style=for-the-badge&logo=windows" alt="Platform"/>
  <img src="https://img.shields.io/badge/Engine-Chromium-orange?style=for-the-badge&logo=googlechrome" alt="Chromium"/>
  <img src="https://img.shields.io/badge/.NET-8.0-purple?style=for-the-badge&logo=dotnet" alt=".NET"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License"/>
  <img src="https://img.shields.io/github/stars/user/Free-Anti-Detect-Browser?style=for-the-badge&color=yellow" alt="Stars"/>
  <img src="https://img.shields.io/github/downloads/user/Free-Anti-Detect-Browser/total?style=for-the-badge&color=brightgreen" alt="Downloads"/>
</p>

<p align="center">
  <a href="https://fullsofts.org">
    <img src="https://img.shields.io/badge/⬇_DOWNLOAD-Latest_Release-6C5CE7?style=for-the-badge&logoColor=white" alt="Download" width="300"/>
  </a>
</p>

---

## 🔍 About

**Free Anti-Detect Browser** is a free, open-source anti-detect browser for managing multiple browser profiles with unique digital fingerprints. Each profile operates in complete isolation with its own cookies, cache, local storage, and configurable fingerprint parameters.

Built on Chromium, it provides enterprise-grade fingerprint management for social media management, e-commerce, and multi-accounting workflows.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| **Canvas Spoofing** | Unique canvas fingerprint per profile via noise injection |
| **WebGL Spoofing** | Spoofed WebGL renderer, vendor, and parameters |
| **AudioContext** | Randomized audio fingerprint per profile |
| **WebRTC Control** | Disable or spoof WebRTC leak protection |
| **Navigator Props** | Custom User-Agent, platform, language, hardware concurrency |
| **Screen Resolution** | Configurable screen size, color depth, device pixel ratio |
| **Font Fingerprint** | Custom font list per profile |
| **Timezone Spoofing** | Set timezone per profile independent of system |
| **Proxy Per Profile** | HTTP/SOCKS5 proxy assignment per profile |
| **Isolated Storage** | Separate cookies, cache, localStorage, IndexedDB per profile |
| **Profile Import/Export** | Share profile configs as JSON |
| **Selenium Support** | WebDriver automation compatible |

---

## 📁 Project Structure

```
Free-Anti-Detect-Browser/
├── src/
│   ├── Core/
│   │   └── BrowserManager.cs        # Browser instance lifecycle management
│   ├── Fingerprint/
│   │   ├── CanvasSpoofing.cs        # Canvas fingerprint noise injection
│   │   └── WebGLSpoofing.cs         # WebGL parameter spoofing
│   ├── Profiles/
│   │   └── ProfileStorage.cs        # Profile persistence and isolation
│   ├── Proxy/
│   │   └── ProxyAssigner.cs         # Per-profile proxy configuration
│   └── UI/
│       └── ProfileLauncher.cs       # Profile management interface
├── bin/
│   └── Release/
├── banner.svg
└── README.md
```

---

## 🚀 Getting Started

1. Download the latest release from the button above
2. Extract the archive to any folder
3. Run `FreeAntiDetectBrowser.exe`
4. Create a new profile and configure fingerprint parameters
5. Assign a proxy (optional) and launch the browser

---

## ⚙️ Configuration

Each profile stores its configuration in JSON format:

```json
{
  "profileName": "Profile-1",
  "fingerprint": {
    "canvas": "noise",
    "webgl": { "vendor": "Google Inc.", "renderer": "ANGLE" },
    "timezone": "America/New_York",
    "language": "en-US",
    "screenResolution": "1920x1080"
  },
  "proxy": {
    "type": "socks5",
    "host": "127.0.0.1",
    "port": 1080
  }
}
```

---

## 📜 License

This project is provided under the MIT License. See [LICENSE](LICENSE) for details.

---

<p align="center">
  <b>Free Anti-Detect Browser</b> — Manage unlimited profiles with unique fingerprints
</p>
