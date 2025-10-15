# 📊 Vanguard NAV Audit — Quantitative Replication & Tracking Analysis  

[![Python](https://img.shields.io/badge/Built%20with-Python%203.12-blue?logo=python)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Powered%20by-Pandas%20%26%20NumPy-yellow?logo=pandas)](https://pandas.pydata.org/)
[![Data Source](https://img.shields.io/badge/Data-Vanguard%20VOO%20Holdings%20%26%20S%26P500-green)](https://investor.vanguard.com/etf/profile/VOO)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

---
## ⚖️ License & Attribution  

© 2025 Tanmay Rajendra Sarfare. All rights reserved.  
This project and its contents (code, documentation, and visuals) are the intellectual property of the author.  
Unauthorized reproduction, redistribution, or commercial use of any part of this repository is strictly prohibited without prior written permission.  

For academic or professional reference, please cite this repository as:  
**Sarfare, Tanmay R. (2025). Vanguard S&P 500 ETF — Quantitative NAV Audit and Financial Accuracy Analysis. GitHub.**  
[https://github.com/TanmaySarfare/vanguard_nav_audit](https://github.com/TanmaySarfare/vanguard_nav_audit)

---

### 🧭 Overview  
This project validates how closely a **replicated NAV** tracks the **Vanguard S&P 500 ETF (VOO)** using actual fund holdings, market data, and sector composition.  
It blends **quantitative finance** and **accounting-style audit methods** to measure replication accuracy, tracking error, and sector alignment.  

---

## 🧩 Project Structure  

| Folder / File | Description |
|----------------|-------------|
| **data/** | Contains raw inputs — VOO holdings, sector weights, and price history. |
| **notebooks/** | Main research and analysis notebooks. |
| &nbsp;&nbsp;• `01_NAV_Tracking_Audit.ipynb` | Computes tracking error, information ratio, and active return statistics. |
| &nbsp;&nbsp;• `02_Sector_Attribution_and_Exposure.ipynb` | Compares replica vs. VOO sector exposures using benchmark CSVs and live data. |
| **output/** | Auto-generated reports and plots (excluded from git). |
| **requirements.txt** | Python dependencies for reproducibility. |
| **.gitignore** | Ignores cache, checkpoints, and generated artifacts. |

---

## ⚙️ Setup  

```bash
# 1️⃣ Clone the repository
git clone https://github.com/<your-username>/vanguard_nav_audit.git
cd vanguard_nav_audit

# 2️⃣ Install dependencies
pip install -r requirements.txt

# 3️⃣ Launch notebooks
jupyter lab
