# Olympic Multi-Medal Athletes — Interactive Sankey Visualization

An interactive, browser-based data visualization tool exploring **multi-medal athlete performance** at the Summer Olympics (2012–2020), built with [D3.js](https://d3js.org/) and [d3-sankey](https://github.com/d3/d3-sankey). Users upload the Olympic medal dataset and generate a Sankey diagram showing the flow of medals from **Olympic Year → Athlete**, filterable by year and minimum medal count.

This repository accompanies the coursework project *"Sports Data Analysis (Olympics)"* for **7CCSMSDV — Introduction to Data Visualisation**, King's College London.

![status](https://img.shields.io/badge/status-coursework%20project-blue)
![tech](https://img.shields.io/badge/built%20with-D3.js-orange)
![license](https://img.shields.io/badge/license-MIT-green)

---

## 📊 Project Overview

The project analyses Summer Olympics performance trends from 2012–2020 across three research questions:

| # | Research Question | Chart Type |
|---|---|---|
| **Q1** | How have national teams' medal counts trended over the last decade? | Line chart (top 10 countries) |
| **Q2** | Which sports have become more or less globally competitive, measured by distinct medal-winning countries? | Horizontal bar chart (Δ in distinct countries) |
| **Q3** | How has the incidence of multi-medal athletes evolved, and which sports produce the most repeat medalists? | **Interactive Sankey diagram** (this repo) |

This repository contains the **interactive artifact for Q3** — a self-contained HTML/D3.js tool that lets a user upload the dataset and dynamically generate the Year → Athlete Sankey diagram. The full write-up, methodology, and all three static charts are documented in [`docs/report.pdf`](docs/report.pdf).

---

## 🖥️ Demo

A walkthrough of the tool in action is available at [`media/demo.mp4`](media/demo.mp4).

---

## 🚀 Getting Started

No build step or server required — this is a static, single-file HTML application.

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/olympic-multi-medal-viz.git
   cd olympic-multi-medal-viz
   ```
2. Open `index.html` directly in a modern browser (Chrome, Firefox, Edge, Safari).
3. Click **Upload CSV File** and select [`data/olympics_dataset.csv`](data/olympics_dataset.csv) — or paste the example data provided in the "Use This Data" box for a quick preview.
4. Select the **Olympic year(s)** you want to visualize (2012, 2016, 2020) and a **minimum medals** threshold.
5. Click **Generate Visualization** to render the Sankey diagram.

> 💡 Tip: hover over any node or flow to see exact medal counts in the tooltip.

### Required CSV schema

The tool expects (at minimum) the following columns:

| Column | Description |
|---|---|
| `Name` | Athlete's full name |
| `Year` | Olympic edition (e.g. `2012`) |
| `Medal_Count` | Total medals won by that athlete in that edition |

The full dataset (`data/olympics_dataset.csv`) is a superset of this schema — see [Dataset](#-dataset) below.

---

## 📁 Repository Structure

```
olympic-multi-medal-viz/
├── index.html          # Interactive D3.js Sankey diagram (main deliverable)
├── data/
│   └── olympics_dataset.csv   # Olympic athlete/medal dataset (with derived Medal_Count column)
├── docs/
│   └── report.pdf       # Full project report: research questions, design rationale, all figures
├── media/
│   └── demo.mp4          # Screen recording demo of the tool
├── .gitattributes
├── .gitignore
├── LICENSE
└── README.md
```

---

## 📦 Dataset

`data/olympics_dataset.csv` is the official Olympic athlete-events dataset, extended with a derived `Medal_Count` column (total medals per athlete per edition). Key fields:

- `player_id`, `Name`, `Sex`, `Team`, `NOC`, `Year`, `Season`, `City`, `Sport`, `Event`, `Medal`, `Medal_Count`

> ⚠️ This file is ~27 MB. If you fork this repo and want to keep it lightweight, consider tracking it with [Git LFS](https://git-lfs.com/) (a `.gitattributes` rule is already included — see below).

---

## 🧰 Tech Stack

- [D3.js v7](https://d3js.org/) — data-driven visualization
- [d3-sankey](https://github.com/d3/d3-sankey) — Sankey diagram layout algorithm
- Vanilla HTML/CSS/JS — no build tooling or dependencies to install

---

## 📄 Full Report

The complete academic report — including the analytics methodology for all three research questions, design rationale, and static figures (line chart, bar chart, and Sankey diagram) — is available in [`docs/report.pdf`](docs/report.pdf).

---

## 🗃️ Large File Handling (Git LFS)

This repo includes a dataset (~27 MB) and a demo video (~90 MB). Both are tracked via [Git LFS](https://git-lfs.com/) (see `.gitattributes`) to keep the core repository lightweight and avoid GitHub's file-size limits.

To clone with LFS assets:

```bash
git lfs install
git clone https://github.com/<your-username>/olympic-multi-medal-viz.git
```

If you don't need the raw data or demo video, you can clone without pulling LFS content:

```bash
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/<your-username>/olympic-multi-medal-viz.git
```

---

## 👤 Author

**Rudra Rane**
MSc Student, Department of Informatics, King's College London
`k24032699@kcl.ac.uk`

Coursework: 7CCSMSDV — Introduction to Data Visualisation
Supervisor: Professor Rita Borgo

---

## 📜 License

This project is licensed under the [MIT License](LICENSE) for the code (`index.html`). The Olympic dataset is redistributed for academic/coursework purposes; please verify licensing terms if reusing it outside this context.
