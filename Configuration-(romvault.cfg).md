<div align=center>
<img width="1059" height="115" alt="romvault logo" src="https://github.com/user-attachments/assets/ae3cd18f-f747-47c8-884d-7f9dcd6ddb8d" />

**A modular command-line tool for managing, organizing, and tracking ROM collections.**

[![GPL-3.0 License](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![GitHub Workflow Status](https://img.shields.io/badge/status-active-success.svg)]()
[![WSL Compatible](https://img.shields.io/badge/WSL-ready-orange.svg)]()

</div>

# ⚙️ Configuration (`romvault.cfg`)

RomVault operates on a strict decoupled-configuration philosophy. You will ([almost](Customizing-Triage-Weights)) never need to edit the core Python script to adjust paths or settings. Everything is handled via the `romvault.cfg` file located in the root directory.

### 📝 Basic Structure
The configuration file uses a standard JSON format. Assuming you copied or renamed the `romvault.cfg.example` with the proper `romvault.cfg` name, open `romvault.cfg` with your favorite text editor (e.g., `vim`, `nano`, or Notepad) and customize the parameters to match your system architecture.

```json
{
    "VAR_ROMS_DIR"       : "/mnt/d/ES-DE/ROMs/",
    "VAR_GAMELIST_DIR"   : "/mnt/d/ES-DE/ES-DE/gamelists/",
    "VAR_INCOMING_DIR"   : "/mnt/d/romvault/incoming/",
    "VAR_REPORT_DIR"     : "/mnt/d/romvault/reports/",
    "VAR_GSHEET_EXPORT"  : "true",
    "VAR_GSHEET_NAME"    : "Rom ES-DE",
    "LANGUAGE"           : "en"
}
```

---

> ⚠️ **Windows Users Note (CRLF vs LF)**
> If you edit `romvault.cfg` directly from Windows using basic text editors (like Notepad), the file will likely be saved with Windows line endings (`CRLF`). Since RomVault runs in a POSIX environment (WSL/Linux/macOS), it strictly requires Unix line endings (`LF`).
> 
> If you encounter parsing errors, convert the file natively inside your WSL/Linux terminal using one of these commands:
> * **Using `sed`:** `sed -i 's/\r$//' romvault.cfg`
> * **Using `vim`:** Open the file, type `:set ff=unix` and save with `:wq`

---

### 📂 Core Parameters Explained

| Parameter | Description |
| :--- | :--- |
| `VAR_ROMS_DIR` | The absolute path to the root folder where your final, playable ROMs are stored and read by your ES-DE frontend. |
| `VAR_GAMELIST_DIR` | The absolute path to your ES-DE `gamelists` folder. RomVault parses the metadata XMLs inside this directory in **strict read-only mode** to cross-reference your collection. |
| `VAR_INCOMING_DIR` | The dedicated staging workspace where RomVault will perform triage, extraction, and validation, moving files into a tiered folder structure (T1-T5) for quicker and easier manual inspection and final deployment. |
| `VAR_REPORT_DIR` | The directory where RomVault will generate and save persistent log reports (including database synchronization changes, triage results, and other auditing operations). |
| `VAR_GSHEET_EXPORT` | Set to `"true"` to enable the optional private Google Sheets inventory export, or `"false"` to disable it. *(Note: Requires the `gspread` library).* See the **[[Google API & Cloud Sync]]** page for the full setup guide. |
| `VAR_GSHEET_NAME` | The exact name of the target Google Sheet document. **Important:** The spreadsheet must be created manually (empty) beforehand and shared with your dedicated Google Service Account. See the **[[Google API & Cloud Sync]]** page for the full setup guide. |
| `LANGUAGE` | Defines the interface localization. Set to `"en"` for English or `"it"` for Italian. RomVault will look for the corresponding `lang_<language>.json` file.  See the **[[Localization (Language JSON)]]** page for more details about this file. |

---
*Once your configuration is saved, you are ready to use RomVault! 
You can launch the application by running `./romvault.py` *(make sure it has execution permissions, or assign them using `chmod +x ./romvault.py`)*. From here, you can refer to the **[[Main Menu]]** page to understand the core features, or you can learn more about how to expand the interface languages in the **[[Localization (Language JSON)]]** section.*

*Once your configuration is saved, you are ready to launch RomVault! Make sure the script has execution permissions, or assign them using:

```bash
chmod +x ./romvault.py
```

You can then start the application by running `./romvault.py`. From here, you can proceed to fine-tune how the engine evaluates your files by checking out [[Customizing Triage Weights]], or explore the [[The RomVault Workflow]] to start managing your collection.