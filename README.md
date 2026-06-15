# 🌊 PocketTide

> **An interactive dashboard for GLP-1R structures.**

![type](https://img.shields.io/badge/type-single--file%20HTML-E34F26?logo=html5&logoColor=white) ![target](https://img.shields.io/badge/target-GLP--1R-467FF7) ![data](https://img.shields.io/badge/data-PDB%20structures-00897B) ![build step](https://img.shields.io/badge/build%20step-none-9b51e0) ![author](https://img.shields.io/badge/author-Marc%20C.%20Deller%2C%20D.Phil.-1C244B)

<table>
<tr>
<td>🌐 <b>Website</b></td><td><a href="https://marcdeller.com" target="_blank" rel="noopener noreferrer">marcdeller.com</a></td>
<td>✉️ <b>Contact</b></td><td><a href="mailto:marc@marcdeller.com">marc@marcdeller.com</a></td>
<td>🐙 <b>GitHub</b></td><td><a href="https://github.com/bellcheddar/PocketTide" target="_blank" rel="noopener noreferrer">bellcheddar/PocketTide</a></td>
</tr>
</table>

---

PocketTide is a browser-based dashboard for exploring structures of the glucagon-like peptide-1 receptor (GLP-1R), one of the most important and intensively pursued targets in metabolic disease. It brings the growing body of GLP-1R structural data into a single, navigable view so that structures, their key features, and their differences can be surveyed at a glance.

Why it matters: GLP-1R sits at the centre of the incretin-mimetic revolution in diabetes and obesity therapeutics, and its structural landscape (peptide-bound, small-molecule-bound, G-protein-coupled, in multiple conformational states) is expanding rapidly. Keeping that picture organised is hard when the relevant structures are scattered across the PDB. PocketTide is useful for structure-based drug design teams who need to triage GLP-1R structures quickly, compare binding modes and receptor states, and orient a project against the available structural evidence, all from a single self-contained HTML file with no install and no build step.

---

## ✨ What it does

| Capability | Description |
|---|---|
| 🗂️ **Structure browser** | Survey GLP-1R structures in one organised dashboard view |
| 🔬 **Feature summary** | Surface key attributes per structure (method, ligand, receptor state) |
| ⚖️ **Comparison** | Place structures side by side to compare binding modes and conformations |
| 🎯 **Target focus** | Purpose-built around GLP-1R rather than a generic structure viewer |

> ℹ️ This README describes PocketTide at the capability level. For the exact panels and data fields in your build, open the app and explore the live interface.

---

## 🚀 Running locally

PocketTide is delivered as a single self-contained HTML file. The simplest way to use it is to open the file directly in a modern browser:

```bash
open PocketTide.html        # macOS
start PocketTide.html       # Windows
xdg-open PocketTide.html    # Linux
```

If the dashboard pulls structural data from external APIs (e.g. RCSB PDB), browser file-origin restrictions may block those requests when opened as a `file://` URL. In that case, serve it from a lightweight local HTTP server:

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .
```

Then navigate to `http://localhost:8080/PocketTide.html`.

---

## 🔧 Tech stack

| Layer | Technology |
|---|---|
| UI | Vanilla HTML + CSS, no frameworks |
| Logic | Vanilla JavaScript (ES6+) |
| Distribution | Single self-contained HTML file, no build step |
| Data | GLP-1R structures (PDB) |

---

## 🧭 Context

PocketTide is part of a wider portfolio of structure-focused tools and dashboards. It pairs naturally with structure-based drug design work on GLP-1R and related class B GPCR targets.

---

## 📄 Licence

See repository for licence terms.

---

## 👤 Author

**Marc C. Deller, D.Phil.**  
Structural biologist & drug discovery scientist  

<table>
<tr>
<td>🌐</td><td><a href="https://marcdeller.com" target="_blank" rel="noopener noreferrer">marcdeller.com</a></td>
<td>✉️</td><td><a href="mailto:marc@marcdeller.com">marc@marcdeller.com</a></td>
<td>🐙</td><td><a href="https://github.com/bellcheddar/PocketTide" target="_blank" rel="noopener noreferrer">github.com/bellcheddar/PocketTide</a></td>
</tr>
</table>
