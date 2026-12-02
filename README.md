# DriverOS AI

Snapp hackathon project (Dec 2026): an AI co-pilot that predicts which drivers are about to churn (14 days without a completed trip) and recommends the cheapest retention action, with one business rule: **an incentive must never cost more than the driver's monthly commission to Snapp.**

> ⚠️ This repo contains real driver sample data (`data.json`, `data/DriverOS_Full_Dataset.xlsx`). Keep it **private**.

## Files

| File | What it is |
|---|---|
| `driveros-ai.html` | The operations dashboard (English UI). Loads `data.json` from the same folder. |
| `data.json` | 1,000-driver dataset the dashboard reads, built from the Excel file. |
| `data/DriverOS_Full_Dataset.xlsx` | Full source dataset (1,000 drivers, 9 sheets). |
| `pitch/driveros-pitch.html` | Pitch deck, English (scroll-driven, Three.js + GSAP, sound toggle). |
| `pitch/driveros-pitch-fa.html` | Pitch deck, Persian / RTL (Vazirmatn font). |
| `pitch/driveros-pitch-v1.html` | First version of the English pitch, kept as a backup. |

All numbers in the pitch trace back to the Excel file, scaled ×3,000 (1,000-driver sample → 3M active drivers). Offer costs and lift figures are labelled assumptions.

## How to open

- **Pitch decks:** double-click the HTML file, it opens in any browser (needs internet for fonts and the 3D/animation libraries).
- **Dashboard:** it fetches `data.json`, which browsers block from `file://`. Run a tiny local server in this folder, then open the link:

  ```bash
  python3 -m http.server 8000
  # open http://localhost:8000/driveros-ai.html
  ```

  Saving decisions works only in the hosted claude.ai version (it uses the artifact's shared database); locally the dashboard is read-only for that part.

## Live versions (claude.ai)

- Dashboard: https://claude.ai/artifact/6UnGan3XqmqucH3QafCizW
- Pitch (EN): https://claude.ai/artifact/79AbxVxiQxiJsKU4neu4kW
- Pitch (FA): https://claude.ai/artifact/FWawvxvC79GfLyG5n1r8nU

Team: Fariba (product / presentation), Ali (dev), Reyhaneh & Arshia (data, customer service).
