# Rudra Chakraborty

**B.E. CSE (AI & ML) undergraduate building computer vision, edge systems, routing engines, and full-stack software.**

Bengaluru, India | RNS Institute of Technology (`Sep 2025 – Jul 2029`) | **CGPA: 9.58**  
[Email](mailto:rudra07isworking@gmail.com) | [LinkedIn](https://linkedin.com/in/rudra-chakraborty-b265a9384) | [GitHub](https://github.com/rudraworkswcode)

---

## About

Undergraduate reading for a B.E. in Computer Science & Engineering (Artificial Intelligence & Machine Learning) at RNS Institute of Technology, Bengaluru (`Sep 2025 – Jul 2029`, CGPA: **9.58**). Currently a Software Development Intern at **Arhitha Agrobot Private Limited**, working on edge computer vision pipelines and Raspberry Pi–ESP32 hardware integration.

---

## Experience

### Arhitha Agrobot Private Limited, Bengaluru
**Software Development Intern** | `Aug 2026 – Present`

- Engineered a multi-stream waste detection pipeline (`YOLO11n`, `640×640`, best at epoch 57, early-stopped at 72; exported to `10.1 MB` ONNX opset 12) consolidating **4,256** image–label pairs across 8 categories into 3 classes (`Dry`: 2,199, `Wet`: 847, `Recycle`: 1,210), split 80/10/10 (`3,404` train / `425` val / `427` test) and scaled to **9,006** training images via pre-split offline Albumentations. Achieved **`0.988 mAP50`**, **`0.804 mAP50-95`**, **`0.978` recall**, and **`0.968` precision** (`1.000` recall on `Wet`; `3.4 ms` Tesla T4 inference) on the 425-image validation split.
- Outperformed an unaugmented 25-epoch `YOLO11n` baseline (`0.915 mAP50`, `0.700 mAP50-95` on 851 val images under differing split, batch, and optimiser settings). Audited zero-shot auto-annotation on `2,527` external images (`61.8%` overall prefix match; `75.1%` across `2,079` labelled outputs; `448` unlabelled).
- Integrated bench hardware pairing a Raspberry Pi vision host with an ESP32 microcontroller driving sorting motors and a 5-phase lighting system.
- Prepared a `471`-image annotated baseline dataset and dual-camera perception specification (`YOLO11`/`YOLO26` detection and segmentation variants) for a harvesting robot ahead of edge compilation and field trials.

---

## Flagship Projects

| Project | Domain & Stack | Outcome / Verification | Repository |
| :--- | :--- | :--- | :--- |
| **CURA** | Clinical safety & elder-care (`FastAPI`, `React`, `Gemini Vision`, `IsolationForest`, `Telegram Bot API`) | **Top 50 / 250 teams** (GAT 24-hr Hackathon, Dec 2026); 33/33 `pytest`, 19/23 live Playwright E2E | [CURA](https://github.com/rudraworkswcode/CURA) |
| **where to PARTH** | Local urban routing & map-matching (`OSRM MLD`, `Docker Compose`, `FastAPI`, `React`, `Leaflet`, `NumPy`) | **1st Place / 75 teams** (Lakshya 2026, Nov 2026); 12/12 build-log tests | [wheretoPARTH](https://github.com/rudraworkswcode/wheretoPARTH) |
| **Fetal Brain Landmark Detection** | Medical ultrasound vision (`YOLO11n`, Google Colab notebook) | **`0.901 mAP50` / `0.472 mAP50-95`** best run across 3,148 paired frames | *No public link* |
| **Hybrid Quantum-Classical Maternal Health Classification** | Quantum ML benchmark (`Qiskit Aer`, `QSVC`, `Scikit-learn`; Advisor: Dr. Chaitra) | **3rd Place / 30 undergraduate teams** (70 total; NQSS 2026, Apr 2026) | *No public repo* |

### CURA — Clinical Safety & Elder-Care Platform (`Dec 2026`)
[github.com/rudraworkswcode/CURA](https://github.com/rudraworkswcode/CURA) | **Top 50 / 250 teams**, Global Academy of Technology 24-hour hackathon

- Safety-gated backend (`autonomous_swap_recommended = False`) indexing **115 Indian medicines** (`20` Jan Aushadhi generics, `6` NTI drugs) and **518 drug–excipient mappings** (`62` unique excipients) from static local `OpenFDA/DailyMed-mapped` JSON.
- Implements 4-stage resolution (`SequenceMatcher >= 0.78`), cumulative T2D sugar (`> 250 mg/day`) and hypertension sodium (`> 50 mg/day`; critical at `>= 1.3×`) guardrails, NTI shift detection, `DELETE` alert recalculation, and AST-verified zero-LLM sliding-scale dosing rules.
- Structured JSON OCR via `gemini-3.5-flash-lite` (fallback: `3.5-flash` / `3.6-flash`) paired with dual-gated `IsolationForest(contamination=0.2, random_state=42)` over a trailing 12-reading 3D BP/glucose slice requiring `np.polyfit` slope drift (`>= 1.5 mmHg/day` SBP with latest `>= 140`, or `>= 3.0 mg/dL/day` glucose with latest `>= 130`) before Telegram doctor escalation.
- Verified with **33/33 backend `pytest` tests** and **19/23 live Playwright E2E tests** (`4` `test.fixme` gaps). Delivered with a bedside nurse Android client (`.apk` via GitHub Releases v1.0.0), web pages, FastAPI endpoints, multipart OCR uploads (`90 s` timeout), and Telegram escalation workflows.

### where to PARTH — Locally Hosted Urban Routing & Map-Matching Engine (`Nov 2026`)
[github.com/rudraworkswcode/wheretoPARTH](https://github.com/rudraworkswcode/wheretoPARTH) | **1st Place / 75 teams**, Lakshya 2026 (24-hour national hackathon, SJBIT)

- Stateless, locally hosted two-tier Docker Compose stack on Ubuntu WSL 2: `parth-osrm` (OSRM Multi-Level Dijkstra, `/opt/car.lua`, `v5.27.1` prep scripts `osrm-extract`/`osrm-partition`/`osrm-customize`) over the **537 MB `southern-zone-latest.osm.pbf`** South India Geofabrik extract, plus multi-stage `node:20-alpine` / `python:3.11-slim` FastAPI serving React 18.3, Vite 6.0, and Leaflet 1.9.4 assets on port `8080`.
- Offline simulation calibrated to observed variance from analysed GNSS records (`generate_navic_noise()`: `10^-8 deg^2` Gaussian variance, ~11.1 m latitude std / ~15.5 m horizontal radius, `2%` intermediate dropouts, `N(0, 5.0°)` bearing jitter) paired with overlapping batched OSRM `/match` queries (`40`-point windows, `5`-point overlap, `gaps=split`, `±25°` bearing tolerance, `0.65` confidence gate).
- Hand-implemented NumPy 4D constant-velocity Kalman fallback (`[x, y, vx, vy]`, `R = diag(12^2, 12^2)`, `q = 0.5`), heuristic turn-modifier lane guidance (`steps=true`), and **12/12 unit and mocked integration tests** passing in build logs.

### Fetal Brain Anatomical Landmark Detection (`YOLO11n`) (`Feb 2026`)
*Notebook-only in Google Colab — no public link*

- Curated **3,148** paired ultrasound frames (`2,517` train / `631` val, `38.8%` backgrounds overall; `seed=42` pre-augmentation split): `FETAL_HEAD_DIVERSE` (`999`, Zenodo 8265464), `TRANS_VENTRICULAR` (`584`), and `TRANS_THALAMIC` (`1,565`, `50.3%` val backgrounds).
- Validation results (`640×640`, 100 epochs, `batch=16`, `AdamW(lr=0.001429)`, `5.5 MB` `.pt`, Tesla T4):
  - **Run 1:** `0.901 mAP50` / `0.472 mAP50-95` (`P 0.897`, `R 0.857`; `csp 0.939`, `lv 0.863`; `2.6 ms`)
  - **Run 2:** `0.866 mAP50` / `0.424 mAP50-95` (`4.7 ms`)
  - **Run 3:** `0.720 mAP50` / `0.332 mAP50-95` (`lv 0.569 mAP50` / `0.203 mAP50-95`; `2.6 ms`)
- Stability probe (`conf=0.25`): sequential fine-tuning dropped `csp` confidence `0.807` → `0.686` and drifted `lv` box width `+14.8 px` (`67.0` → `81.8 px`).

### Hybrid Quantum-Classical Maternal Health Classification (`Mar – Apr 2026`)
*Advisor: Dr. Chaitra — no public repository* | **3rd Place / 30 undergraduate teams (70 teams total)**, NQSS 2026, VTU Belagavi

- 3-class `QSVC` benchmark across deduplicated subsets (`N = 452, 200, 150`) using Qiskit `FidelityQuantumKernel` (`ComputeUncompute`, `SamplerV2` on local `AerSimulator`) and **5 repeated stratified 80/20 splits** without `COBYLA` alignment.
- **`N = 150`** (`PCA(4)`, `MinMaxScaler(0, π)`, 4-qubit circular `zz_feature_map`, `reps=3`, `C=10.0`): **`0.4333` Accuracy / `0.3826` Macro F1** vs. RBF `SVC` (`0.4012` / `0.3323`) and `RFC` (`0.3800` / `0.3240`).
- **`N = 200`** (4-qubit circular, `reps=2`, `C=100.0`): `QSVC` `0.3563` / `0.3223` vs. RBF `SVC` `0.3950` / `0.3226` and `RFC` `0.4000` / `0.3012`.
- **`N = 452`** (preliminary 2-qubit linear, `reps=2`, `C=1.0`): `QSVC` `0.5165` / `0.2771` vs. RBF `SVC` `0.6120` / `0.4678` and `RFC` `0.5956` / `0.4923`.

---

## Technical Skills

**Languages**  
![Python](https://img.shields.io/badge/Python-1F2937?style=flat-square)
![C](https://img.shields.io/badge/C-1F2937?style=flat-square)
![C++](https://img.shields.io/badge/C++-1F2937?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-1F2937?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-1F2937?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-1F2937?style=flat-square)
![HTML5](https://img.shields.io/badge/HTML5-1F2937?style=flat-square)
![CSS3](https://img.shields.io/badge/CSS3-1F2937?style=flat-square)

**AI/ML & Vision**  
![PyTorch](https://img.shields.io/badge/PyTorch-1F2937?style=flat-square)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1F2937?style=flat-square)
![Ultralytics YOLO11](https://img.shields.io/badge/Ultralytics_YOLO_(YOLO11)-1F2937?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-1F2937?style=flat-square)
![Albumentations](https://img.shields.io/badge/Albumentations-1F2937?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1F2937?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-1F2937?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-1F2937?style=flat-square)
![Qiskit Aer & QSVC](https://img.shields.io/badge/Qiskit_(Qiskit_Aer,_QSVC)-1F2937?style=flat-square)
![Gemini Vision API](https://img.shields.io/badge/Gemini_Vision_API-1F2937?style=flat-square)

**Edge & Systems**  
![Docker](https://img.shields.io/badge/Docker-1F2937?style=flat-square)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-1F2937?style=flat-square)
![Linux / Ubuntu WSL 2](https://img.shields.io/badge/Linux_/_Ubuntu_WSL_2-1F2937?style=flat-square)
![OSRM MLD](https://img.shields.io/badge/OSRM_(MLD)-1F2937?style=flat-square)
![Kalman Filtering](https://img.shields.io/badge/Kalman_Filtering-1F2937?style=flat-square)
![ESP32](https://img.shields.io/badge/ESP32-1F2937?style=flat-square)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-1F2937?style=flat-square)
![Serial/UART pyserial](https://img.shields.io/badge/Serial/UART_(pyserial)-1F2937?style=flat-square)
![Git](https://img.shields.io/badge/Git-1F2937?style=flat-square)

**Full-Stack & Cloud**  
![FastAPI](https://img.shields.io/badge/FastAPI-1F2937?style=flat-square)
![React](https://img.shields.io/badge/React-1F2937?style=flat-square)
![Vite](https://img.shields.io/badge/Vite-1F2937?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-1F2937?style=flat-square)
![Leaflet](https://img.shields.io/badge/Leaflet-1F2937?style=flat-square)
![Supabase PostgreSQL](https://img.shields.io/badge/Supabase_(PostgreSQL)-1F2937?style=flat-square)
![PostGIS](https://img.shields.io/badge/PostGIS-1F2937?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright-1F2937?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-1F2937?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-1F2937?style=flat-square)
![Render](https://img.shields.io/badge/Render-1F2937?style=flat-square)
![Telegram Bot API](https://img.shields.io/badge/Telegram_Bot_API-1F2937?style=flat-square)

---

## Honours & Leadership

- **1st Place / 75 Teams** — Lakshya 2026 National Hackathon, SJBIT (`where to PARTH`), Nov 2026
- **1st Place / 50 Teams** — TechQuest 2.0 AI&ML Departmental Hackathon ([OHMies](https://github.com/rudraworkswcode/OHMIES): React, Tailwind CSS, FastAPI, Supabase energy tracker), Nov 2026
- **2nd Place / 70 Teams** — TechQuest Departmental Hackathon (symptom-to-condition recommendation tool), May 2026
- **3rd Place / 30 Undergraduate Teams (70 Total)** — National Quantum Students' Summit (NQSS) 2026, VTU Belagavi, Apr 2026
- **Top 50 / 250 Teams** — Global Academy of Technology 24-Hour Hackathon (`CURA`), Dec 2026
- **Best Project** — RNSIT First-Year Institutional Open House (`geoVend`: ESP32, NEO-M8N GPS, MQTT, YOLO, PostGIS Point-in-Polygon), Jun 2026

**Leadership:** Head of Outreach, RNSIT Model United Nations Society (MUNSoc) | Innovation Ambassador, Ministry of Education's Innovation Cell.

---

## Contact

- **Email:** [rudra07isworking@gmail.com](mailto:rudra07isworking@gmail.com)
- **LinkedIn:** [linkedin.com/in/rudra-chakraborty-b265a9384](https://linkedin.com/in/rudra-chakraborty-b265a9384)
- **GitHub:** [github.com/rudraworkswcode](https://github.com/rudraworkswcode)
