<div align=center>
<img width="1059" height="115" alt="romvault logo" src="https://github.com/user-attachments/assets/ae3cd18f-f747-47c8-884d-7f9dcd6ddb8d" />

**A modular command-line tool for managing, organizing, and tracking ROM collections.**

[![GPL-3.0 License](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![GitHub Workflow Status](https://img.shields.io/badge/status-active-success.svg)]()
[![WSL Compatible](https://img.shields.io/badge/WSL-ready-orange.svg)]()

</div>

# ⚙️ Configuration (`romvault.cfg`)

RomVault operates on a strict decoupled-configuration philosophy. You will never need to edit the core Python script to adjust paths or settings. Everything is handled via the `romvault.cfg` file located in the root directory.

### 📝 Basic Structure
The configuration file uses a standard INI format. Open `romvault.cfg` with your favorite text editor (e.g., `nano`, `vim`, or Notepad) and customize the parameters to match your system architecture.

```ini
[Paths]
gamelists_directory = /path/to/ES-DE/gamelists
roms_root_directory = /path/to/your/roms
staging_workspace = /path/to/RomVault/staging

[Settings]
interface_language = en
log_verbosity = INFO
```

### 📂 Core Parameters Explained

**`[Paths]` Section:**
* `gamelists_directory`: The absolute or relative path to your ES-DE `gamelists` folder. RomVault parses the metadata XMLs inside this directory in **strict read-only mode** to cross-reference your collection.
* `roms_root_directory`: The root folder where your final, playable ROMs are stored and read by your frontend.
* `staging_workspace`: The dedicated workspace folder where RomVault will perform T1-T5 triage, extraction, and validation before moving clean files to your main ROM directory.

**`[Settings]` Section:**
* `interface_language`: Defines the interface localization. Set to `en` for English or `it` for Italian. RomVault will look for the corresponding `lang_<language>.json` file in its directory.
* `log_verbosity`: Determines terminal output verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`). Set to `INFO` for standard daily usage, or `DEBUG` if you need deep troubleshooting during cross-check operations.

---
*Once your configuration is saved, you can learn more about how to expand the interface languages in the **[[Localization (Language JSON)]]** section.*