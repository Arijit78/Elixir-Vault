# 🛡️ Elixir Vault

[![Platform](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0-purple.svg)](https://kotlinlang.org)
[![Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-blue.svg)](https://developer.android.com/jetpack/compose)
[![Downloads](https://img.shields.io/github/downloads/Arijit78/Elixir-Vault/total?color=blue)](https://github.com/Arijit78/Elixir-Vault/releases)
[![Visits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2FArijit78%2FElixir-Vault&count_bg=%2379C83D&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=Visits&edge_flat=false)](https://github.com/Arijit78/Elixir-Vault)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Elixir Vault** is a professional-grade, high-performance Android utility that combines an elite multi-part download manager with a privacy-centric secure browser. Engineered for power users, it brings desktop-class concurrency, military-grade security protocols, and free neural intelligence assistance to your mobile device.

---

## 🚀 Recent Innovations (v2.2+)

We are constantly evolving. Our latest release introduces groundbreaking features for a more stable and fluid experience:

- **🤖 Smart Assistant "Ultron"**: A free neural engine (Gemini/GPT fallback) integrated to automate tasks, summarize content, and assist with technical queries through natural chat.
- **📈 Live Analytics**: Real-time, animated speed curves for every download, featuring Min/Max/Avg indicators for deep network insight.
- **⚡ ETag Rate-Limit Shield**: Drastically reduced API overhead using ETag caching and intelligent fallbacks to bypass GitHub rate limits for changelogs and updates.
- **🧠 Intelligent File Naming**: AI-powered naming logic that strips junk metadata from web files to suggest clean, organized titles.
- **📳 Sensory Feedback**: Precise haptic vibration patterns for task completion, errors, and manual pauses.
- **📂 Modern App Drawer**: Redesigned navigation system for quick access to the Assistant, Settings, and Dashboard.

---

## ✨ Key Features

### 🌐 Elite Browser Engine
- **Privacy First**: Built-in Ad-blocker, JavaScript control, and **Incognito Mode** with zero-trace caching.
- **Glassmorphism UI**: Cutting-edge transparent navigation elements with real-time background blur.
- **Tab Management**: Fluid tab manager with high-performance cross-fade transitions.
- **Custom DNS & Proxy**: Full support for SOCKS5/HTTP proxies and custom DNS servers to ensure global accessibility.

### ⚡ Turbocharged Download Manager
- **Multi-Part Acceleration**: Split files into up to **32 concurrent streams** for maximum throughput.
- **Auto-Resume & Backgrounding**: Robust persistence that continues downloads even after app closure or network loss.
- **Media Mastery**: Built-in player for video and music with instant-preview while downloading.
- **Smart Categorization**: Automatic organization of files (APKs, PDFs, Music, Videos) into dedicated vault folders.

### 🔒 Privacy & Security
- **WireGuard® VPN**: Integrated high-speed VPN tunneling for secure, anonymous downloads.
- **Biometric Vault**: Secure access via Fingerprint, Face ID, or high-security device credentials.
- **Integrity Checks**: On-the-fly MD5/SHA verification to ensure file authenticity.

### 🤖 Instant AI Localization
- **Instant Translation**: Powered by ML Kit, the entire app interface translates into 12+ languages instantly without requiring a restart.

---

## 📂 Project Structure

Elixir Vault follows a strict **Clean Architecture** and **MVVM** pattern for maximum reliability.

```text
app/src/main/java/com/darkelixir/downloader/
├── data/               # Data Layer
│   ├── local/          # Room DB, DataStore Preferences, Repositories
│   └── model/          # Entity definitions and UI state models
├── engine/             # Core Logic
│   └── DownloadEngine/ # Multi-part download & speed management logic
├── service/            # Background Processing
│   ├── DownloadService/# Foreground service for persistent downloads
│   ├── ElixirVpnService/# WireGuard VPN implementation
│   └── UpdateWorker/   # Periodic background update checks
├── translate/          # AI Translation engine & resources
├── ui/                 # Presentation Layer (Jetpack Compose)
│   ├── assistant/      # Ultron AI Chat Interface
│   ├── browser/        # Advanced Browser implementation
│   ├── dashboard/      # Download management & Settings
│   ├── theme/          # Material 3 Design System & Custom Fonts
│   └── update/         # Polished App Updater UI
└── util/               # Cross-cutting concerns (Haptics, Logging, Helpers)
```

---

## 🛠️ Technical Stack

- **UI**: 100% Jetpack Compose (Material 3)
- **Concurrency**: Kotlin Coroutines & Flow
- **Networking**: OkHttp 4 & Retrofit
- **Persistence**: Room Database & DataStore
- **Machine Learning**: Google ML Kit & Hercai AI
- **VPN Engine**: WireGuard Android Tunnel

---

## 🚀 Getting Started

1. **Build Requirements**: Ensure you have Android Studio (Koala+) and JDK 17.
2. **Setup**: Clone the repository and sync with Gradle 8.0+.
3. **Usage**: Access the **App Drawer** from the Dashboard to explore the Smart Assistant or tweak advanced engine settings.

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for more details.

---

## 👷 Developer
**Arijit Saha**  
*Building professional tools for the modern mobile era.*
