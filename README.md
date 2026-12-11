<div align="center">

<!-- Replace the path below with your logo path in your repository, e.g., ./assets/logo.png --> <img src="./assets/logo.png" alt="Xcord Logo" width="160" height="160" />

# Xcord

**The fastest, lightest, and most flexible Discord client mod.**\
Fully customize your Discord experience with hundreds of built-in plugins and themes, with zero impact on performance.

[![License](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](LICENSE) [![Discord](https://img.shields.io/badge/Discord-Join%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/your-invite) [![GitHub Stars](https://img.shields.io/github/stars/username/Xcord?style=for-the-badge&color=gold)](https://github.com/username/Xcord/stargazers) [![Downloads](https://img.shields.io/github/downloads/username/Xcord/total?style=for-the-badge&color=success)](https://github.com/username/Xcord/releases)

[Features](#-key-features) • [Installation](#-installation) • [Build from Source](#-building-from-source) • [Plugins & Themes](#-plugins--themes) • [Contributing](#-contributing)

</div>

---

## 🚀 About Xcord

**Xcord** is a lightweight, open-source client modification for Discord, inspired by the power and flexibility of Vencord. It is designed to give you complete control over the user interface and unlock hidden features while keeping your app fast, stable, and privacy-focused.

## ✨ Key Features

* ⚡ **Ultra-Fast & Lightweight:** Minimal RAM and CPU footprint—runs just as fast as vanilla Discord.
* 🧩 **100+ Built-in Plugins:** Toggle features on and off with a single click, mostly without needing to restart Discord.
* 🎨 **Full Theme Support (CSS):** Seamlessly compatible with BetterDiscord and Vencord themes, featuring a built-in live CSS editor.
* 🛡️ **Privacy First:** Blocks Discord's telemetry and analytics tracking out of the box.
* 🔄 **Seamless Auto-Updates:** Stays up to date automatically without breaking when Discord pushes official updates.
* 🌐 **Cross-Platform:** Works smoothly on Windows, macOS, Linux, and even as a browser extension.

## 📥 Installation

### Easy Method (Via GUI Installer)

1. Head over to the [Releases](https://github.com/username/Xcord/releases) page.
2. Download the appropriate installer for your operating system (e.g., `XcordInstaller.exe` for Windows).
3. Run the installer, select your Discord installation path, and click **Install**.
4. Restart Discord and enjoy!

### Command Line Installation (CLI)

You can install Xcord directly using our quick install scripts:

**Linux / macOS:**

```bash
sh -c "$(curl -sS https://raw.githubusercontent.com/username/Xcord/main/install.sh)"
```

**Windows (PowerShell):**

```powershell
iwr -useb https://raw.githubusercontent.com/username/Xcord/main/install.ps1 | iex
```

## 🛠️ Building from Source

If you want to build Xcord yourself or contribute to its development, follow these steps:

### Prerequisites:

* [Node.js](https://nodejs.org/) (v18 or higher)
* [pnpm](https://pnpm.io/) (`npm install -g pnpm`)
* [Git](https://git-scm.com/)

### Build Steps:

```bash
# 1. Clone the repository
git clone https://github.com/username/Xcord.git
cd Xcord

# 2. Install dependencies
pnpm install

# 3. Build the project
pnpm build

# 4. Inject Xcord into your installed Discord client
pnpm inject
```

## 🔌 Plugins & Themes

**Xcord** comes pre-loaded with a massive collection of ready-to-use plugins right out of the box, including:

* **MessageLogger:** Locally save deleted and edited messages.
* **FakeNitro:** Use animated emojis and high-quality stickers for free.
* **SpotifyControls:** Control your Spotify playback directly from the Discord UI.
* **Translate:** Instantly translate messages right inside your chats.
* **NoTrack:** Completely disable Discord's tracking and telemetry endpoints.

> 💡 **Tip:** You can access Xcord settings, plugins, and themes by opening **User Settings** in Discord and scrolling down to the **Xcord** section.

## ⚠️ Disclaimer

Modifying the official Discord client is technically against Discord's Terms of Service (ToS). While there are no recorded bans for simply using client mods (as long as you avoid malicious plugins like self-bots or spam tools), please note that you use **Xcord** at your own risk.

## 🤝 Contributing

Contributions are always welcome! Whether you want to add a new plugin, fix a bug, or improve documentation:

1. **Fork** the repository.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a **Pull Request**.

## 📄 License

This project is licensed under the **GNU General Public License v3.0** - see the [LICENSE](LICENSE) file for details.

---

<div align="center"> Made with ❤️ for the <b>Xcord</b> community </div>
