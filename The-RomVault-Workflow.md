<div align=center>
<img width="1059" height="115" alt="romvault logo" src="https://github.com/user-attachments/assets/ae3cd18f-f747-47c8-884d-7f9dcd6ddb8d" />

**A modular command-line tool for managing, organizing, and tracking ROM collections.**

[![GPL-3.0 License](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![GitHub Workflow Status](https://img.shields.io/badge/status-active-success.svg)]()
[![WSL Compatible](https://img.shields.io/badge/WSL-ready-orange.svg)]()

</div>

# 🔄 The RomVault Workflow

To get the most out of RomVault and keep your collection pristine, it is essential to follow a precise sequence of operations. This ensures that your ES-DE frontend remains the single source of truth and your RomVault database stays perfectly synchronized.

> 💡 **Important Notice:** We will repeat this concept later, but it is crucial to understand that RomVault works by reading the `gamelist.xml` files for each emulated system. Therefore, the ROMs in ES-DE must have their metadata populated, either manually or via the internal scraper.

---

### 🏗️ Phase 1: Initialization (Fresh Install or Major Update)
If you have just installed RomVault or downloaded a major software update, you must initialize the database and align it with your current ES-DE state.

**Step 1: Create/Update the Database**
* **RomVault:** Run `[Option 1] - Check Database Integrity` to build the required SQLite structure from scratch.

**Step 2: Align with ES-DE**

Depending on the current state of your frontend, follow one of these two paths:

* **Scenario A: ES-DE is already populated** *(You have an existing ROM collection)*
  1. **RomVault:** Run `[Option 2-1] - Incremental Database Sync` to ingest all your existing metadata into the database.
  2. **RomVault:** Run `[Option 4-2] - Deep Audit` to calculate CRC hashes for all your existing files and establish the baseline.
     > 💡 *Note on Deep Audit:* On an active system, this may flag misplaced files (e.g., a GBA archive in the NES directory) or corrupted archives. Remember RomVault's core non-interference philosophy: **it will never automatically alter or delete your files.** It simply audits, logs, and flags anomalies. For full details, see the **[[Deep Audit & Skeletons in the Closet]]** page.

* **Scenario B: ES-DE is completely empty** *(Or you are adding a brand new system)*
  Before RomVault can manage a new platform, ES-DE needs to generate its foundational folder structures and XML files.
  1. **ES-DE:** Manually copy a small batch of test ROMs (4 or 5) into the respective system folder.
  2. **ES-DE:** Launch the frontend, ensure the ROMs are working, and run the scraper to generate the required `gamelist.xml`.
  3. **RomVault:** Once the XML exists, run `[Option 2-1]` and `[Option 4-2]` as described in Scenario A.

---

### 🚦 Phase 2: The Daily Routine (Adding New ROMs)
*(Prerequisite: The target system in ES-DE must already be initialized, meaning it has a `gamelist.xml` and at least one working ROM. If not, please refer to **Phase 1: Scenario B** above).*

This is the standard loop for processing newly downloaded, unverified ROMs. Place all your new files into your `VAR_INCOMING_DIR` (Staging workspace), then follow this sequence:

1. **RomVault:** Run `[Option 2-1] - Incremental Database Sync` to ensure your DB is perfectly aligned with any recent changes made directly in ES-DE.
2. **RomVault:** Run `[Option 4-2] - Deep Audit` to validate any recently added files and refresh the checksums.
3. **RomVault:** Run `[Option 4-3] - Triage` to process and evaluate the new ROMs in your Staging folder.
4. **Manual Check:** Review the Staging tiers. Move all the perfect matches (`T1`) and any manually verified/accepted files (`T2` and `T3`) into your main ES-DE ROM directory.
5. **ES-DE:** Launch the frontend and scrape the newly added ROMs to download their media and metadata.
6. **RomVault:** Run `[Option 2-1] - Incremental Database Sync` one last time to update the database with the newly scraped information.

---

### ☁️ Phase 3: Cloud & Google Sheets Sync (Optional)
*(Requires Google Cloud integration; see the **[[Google API & Cloud Sync]]** page for setup).*

1. **RomVault:** Run `[Option 3] - Sync Google Sheet` - to export your ROM database into a clean, readable Google Sheet for easy browsing outside the local environment.