<div align=center>
<img width="1059" height="115" alt="romvault logo" src="https://github.com/user-attachments/assets/ae3cd18f-f747-47c8-884d-7f9dcd6ddb8d" />

**A modular command-line tool for managing, organizing, and tracking ROM collections.**

[![GPL-3.0 License](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![GitHub Workflow Status](https://img.shields.io/badge/status-active-success.svg)]()
[![WSL Compatible](https://img.shields.io/badge/WSL-ready-orange.svg)]()

</div>

# ⚖️ Customizing Triage Weights (Heuristics)

<p align="justify">
### 📌 Premise: Cartridge-Based Systems and Tags
Currently, RomVault is highly optimized for **cartridge-based systems**. In the emulation ecosystem, the standard expectation for these platforms is a compressed archive (`.zip` or `.7z`) containing a single binary ROM file. RomVault automatically identifies valid files using an internal dictionary (`DICT_EXPECTED_EXTENSIONS`) based on the standard extensions recognized by RetroArch and ES-DE (e.g., `.nes`, `.sfc`, `.md`, etc.).

In standard digital preservation and cataloging (such as No-Intro or TOSEC formats), ROM filenames include specific tags inside parentheses or brackets. These tags indicate crucial metadata about the dump, such as:
* **Region/Language:** `(USA)`, `(Europe)`, `(Japan)`
* **Revisions:** `(Rev 1)`, `(v1.2)`
* **Status:** `(Hack)`, `(Beta)`, `(Proto)`
</p>

### 🧠 How the Heuristic Engine Works

<p align="justify">
During the Staging triage, RomVault uses these tags to calculate a **Heuristic Score** for each ROM. This score is used exclusively for Tiers 2, 3, and 4 to determine if a newly added ROM is a *potential upgrade* compared to a ROM you already have in your existing collection.
</p">
<p align="justify">
**Important:** RomVault will *never* automatically overwrite or delete your existing ROMs. The score simply helps organize the Staging folders, putting you one step in the right direction. The final decision to accept a potential upgrade and move the file is always left to your manual inspection.
</p>

### 🛠️ Modifying the Weights
<p align="justify">
Out of the box, RomVault is configured to give the highest priority to Italian and European ROMs. However, you can easily customize this behavior to prioritize USA, English, or any other regional tags you prefer.
</p>
Open the `romvault.py` file with a text editor. Near the top of the script (just after the global variables), you will find the `DICT_SCORING_RULES` array:
</p>

```python
# TRIAGE HEURISTIC SCORING CONFIGURATION
# | You can modify the weights or add new rules. The engine
# | will evaluate the regexes against the lowercase name.
# | IMPORTANT: Back up the file before experimenting.
DICT_SCORING_RULES = [
    # Absolute penalties for discards, hacks, and bad dumps
    {
        "pattern": (
            r'\[h.*?\]|\(hack\)|\[t-.*\]|\(beta\)|'
            r'\(proto\)|\(sample\)|\[b.*?\]'
        ),
        "weight": -2000},
    
    # Regions and languages - Priority 1 <- YOU ARE ENCOURAGED TO SET YOURS
    {
        "pattern": r'\([^)]*\b(europe|italy|ita|it)\b[^)]*\)',
        "weight": 300,
    },
    
    # Regions - Priority 2 <- Different region than yours, though still relevant.
    {
        "pattern": r'\([^)]*\b(usa|world)\b[^)]*\)',
        "weight": 200,
    },
    
    # Regions - Priority 3 <- Regions you may want if you have nothing better.
    {
        "pattern": r'\([^)]*\b(japan|korea|asia)\b[^)]*\)',
        "weight": 50,
    },
    
    # Revision bonus: prioritizing the most up-to-date versions within the same region.
    {
        "pattern": r'rev|v1\.|bug fix',
        "weight": 20,
    },
]

# --- DON'T MODIFY BEYOND THIS POINT ---
```

**How to customize:**
<p align="justify">
If you want to prioritize USA releases over European ones, simply edit the regex strings or swap the `weight` values. For example, you can change the Priority 1 pattern to `r'\([^)]*\b(usa\vert{}world\vert{}en)\b[^)]*\)'` and move `europe` to Priority 2.
</p>

---

### ⚠️ A Word of Caution: Backup Before You Tweak!
<p align="justify">
You are highly encouraged to experiment with these values, add new regex rules, and tailor the heuristic engine to your exact needs. However, since you are directly editing the core Python script, **always make a backup copy of `romvault.py` before making any changes**. If a syntax error or a broken regex causes the script to crash, you can simply restore your backup and start fresh.
</p>


> 🚀 **Roadmap Sneak Peek (v2.0):** 
> <p align="justify">We are well aware that editing the core script is not ideal. In a future major update, we plan to extract this entire heuristic weighting system into an external configuration file (e.g., a `.json` or `.map` file). This will make tweaking the rules completely safe and fully detached from the main Python logic. Stay tuned!</p>

---

<p align="justify">
With this, you have all the information needed to tailor your RomVault setup. We can now move on to a comprehensive overview of [[The RomVault Workflow]].
</p>