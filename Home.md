<div align=center>
<img width="1059" height="115" alt="romvault logo" src="https://github.com/user-attachments/assets/ae3cd18f-f747-47c8-884d-7f9dcd6ddb8d" />

**A modular command-line tool for managing, organizing, and tracking ROM collections.**

[![GPL-3.0 License](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![GitHub Workflow Status](https://img.shields.io/badge/status-active-success.svg)]()
[![WSL Compatible](https://img.shields.io/badge/WSL-ready-orange.svg)]()

</div>

# 🏛️ Welcome to the RomVault Wiki!

Welcome to the official documentation for **RomVault** — the ultimate command-line companion for retro-gaming enthusiasts and collectors. 

If you are looking to bring order to your massive ROM collections, automate the tedious triage process, and keep your emulation frontend perfectly synced without breaking a sweat, you are in the right place.

### 👾 What is RomVault?
RomVault is an independent, lightweight, and highly efficient ROM management utility. Built to work seamlessly alongside **ES-DE (EmulationStation Desktop Edition)**, it helps you parse, audit, and organize your games using an advanced tier-based staging system (T1-T5) and a bulletproof triple-source cross-check engine.

It is shaped entirely by personal use, reflecting known features and current limitations—such as the lack of native RetroAchievements integration in the current release. To bridge this gap, I adopted a custom tagging workflow appended directly to scraped game names:
* ` - ( Y )`: For games fully supported with active achievements.
* ` - ( W )`: For games recognized by RetroAchievements, but rendered untrackable due to unsupported localizations or mismatched hashes.

*Feedback and suggestions are always welcome and will be evaluated for future implementations.*

Whether you are managing a few dozen classic games or a massive library of tens of thousands of titles, RomVault keeps your collection clean, your metadata safe, and your terminal strictly at 80x24.

---

### 🧭 Where to start?
Use the sidebar on the right to navigate through the documentation, or jump directly to one of the main sections below:

* ⚙️ **[[Requirements & Installation]]**: Learn how to install and configure your `RomVault` installation, set up your `romvault.cfg` and learn the workflow to start using the program.
* 🚦 **[[Core Workflows]]**: Master the T1-T5 staging triage, the incremental database sync, and the Rom Manager cross-check engine.
* 🏗️ **[[Architecture and Integrations]]**: Deep dive into how RomVault interacts with ES-DE's XML files, upcoming RetroAchievements integrations, and its safe read-only philosophy.