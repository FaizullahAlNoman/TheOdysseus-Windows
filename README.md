<p align="center">
  <img src="logo.png" width="100">
</p>

<h1 align="center">TheOdysseus-Windows</h1>

<p align="center">
  A one-click Windows installer for <a href="https://github.com/pewdiepie-archdaemon/odysseus">Odysseus</a> — the self-hosted local AI workspace.
</p>

<p align="center">
  <a href="https://github.com/faizullahalnoman/TheOdysseus-Windows/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/Download-v1.0.0-blue?style=for-the-badge">
  </a>
</p>

---

## 🚀 What is this?
TheOdysseus-Windows is a one-click Windows installer for Odysseus — a self-hosted, fully offline local AI workspace. This installer handles everything automatically so you don't need any technical knowledge to get started.

## ❓ Why was this made?
The original Odysseus requires manual setup through the command line — installing Python, Git, cloning the repo, setting up virtual environments, and more. This project was created to make that process effortless for everyday Windows users who just want to run a local AI without the hassle.

## ⚙️ How does it work?
When you launch the installer, it:
- Detects what's already installed on your PC
- Skips anything already present
- Automatically installs what's missing (Git, Python 3.11, Ollama)
- Clones and sets up Odysseus
- Downloads the AI model
- Launches Odysseus directly — no browser, no terminal

## 📋 Pre-Installation Requirements
- Windows 10 or Windows 11 (64-bit)
- At least **4GB RAM** (8GB or more recommended)
- At least **5GB free disk space**
- Internet connection for first-time setup only

## 📥 Installation Process
1. Download `Odysseus Setup 1.0.0.exe` from [Releases](https://github.com/faizullahalnoman/TheOdysseus-Windows/releases/tag/v1.0.0)
2. Run the installer — installs silently in one click
3. Launch **Odysseus** from your Start menu or Desktop
4. On first launch it will automatically set everything up
5. Create your admin account
6. Start chatting with your local AI — fully offline!

## ✅ Post-Installation
- Runs completely **offline** after first setup
- No subscriptions, no API costs, no data sent anywhere
- To add more models: `ollama pull <modelname>`
- Default model: `qwen2.5:3b` (best for 8GB RAM)

## ⚡ Fast Install (Recommended)
Pre-install Ollama and pull the model before running the installer to skip the long wait:
1. Install Ollama from [ollama.com](https://ollama.com)
2. Run: `ollama pull qwen2.5:3b`
3. Then run the installer — it detects everything and skips those steps

## 📸 Screenshots
![Loading Screen](Screenshot%202026-06-12%20052345.png)
![Chat Page](Screenshot%202026-06-12%20052257.png)

## 🙏 Credits
- [Odysseus](https://github.com/pewdiepie-archdaemon/odysseus) by [@pewdiepie-archdaemon](https://github.com/pewdiepie-archdaemon)
- [Ollama](https://ollama.com) for local model inference
