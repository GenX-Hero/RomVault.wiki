<div align=center>
<img width="1059" height="115" alt="romvault logo" src="https://github.com/user-attachments/assets/ae3cd18f-f747-47c8-884d-7f9dcd6ddb8d" />

**A modular command-line tool for managing, organizing, and tracking ROM collections.**

[![GPL-3.0 License](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![GitHub Workflow Status](https://img.shields.io/badge/status-active-success.svg)]()
[![WSL Compatible](https://img.shields.io/badge/WSL-ready-orange.svg)]()

</div>

# 📦 Requirements & Installation

RomVault is designed to be lightweight and non-intrusive. It does not require complex database setups or background services.

### 🖥️ System Requirements & Prerequisites
To run RomVault successfully, your system must meet the following baseline requirements:

* **Working ES-DE Installation:** You must have a functional installation of [ES-DE (EmulationStation Desktop Edition)](https://es-de.org/). 
  * <p align="justify">*Windows Users:* We highly recommend using the **Portable version** of ES-DE for Windows, paired with **WSL (Windows Subsystem for Linux)** to run RomVault's Python environment. This keeps your OS clean and allows RomVault to utilize native Linux paths and tools efficiently.</p>
* **Python 3:** Python 3.8 or higher installed on your system (or within your WSL environment).
* <p align="justify">**Direct File System Access:** RomVault needs direct, local access to your ROM directories and your ES-DE `/gamelists/` folder. If you are running RomVault via WSL or a remote mount, ensure these paths are properly mounted and accessible natively via the file system.</p>

### 📚 Dependencies
RomVault relies on standard Python libraries, with a few specific additions depending on the features you want to enable.

**Mandatory Library:**
* `py7zr`: Required for the deep-analysis and parsing of compressed `.7z` archives in your staging folders.

**Optional Library:**
* `gspread`: Required **only** if you want to use the cloud synchronization feature. This allows RomVault to export your personal game inventory and collection metrics directly to a private Google Sheet for your own tracking purposes.

---

### 🛠️ Installation Guide

**1. Download RomVault**
Clone the repository to your preferred local directory:
```bash
git clone https://github.com/GenX-Hero/RomVault.git
cd RomVault
```

**2. Setup Python Environment (Recommended)**
While you can install the required libraries globally, it is highly recommended to use a Virtual Environment (`venv`) to keep your system clean and avoid dependency conflicts:
```bash
# Create the virtual environment
python3 -m venv venv

# Activate it (Linux / macOS / WSL)
source venv/bin/activate
```

**3. Install Libraries**
Install the mandatory archive management library:
```bash
pip install py7zr
```

*(Optional)* If you plan to use the private Google Sheets inventory export feature, install the additional library:
```bash
pip install gspread
```

Once installed, proceed to the **[[Configuration (romvault.cfg)]]** page to set up your paths and environments.