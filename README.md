# Vendor Performance Scorecard & Satisfaction Monitor (Single-File App)

A self-contained, zero-dependency procurement web application packaged in a single HTML file. It calculates category-weighted vendor performance scores, tracks the Vendor Satisfaction Index (IKR), and monitors division-level corrective follow-ups.

**[Try Live Demo (Dummy Dataset)](https://ahmdkidz.github.io/dashboard-penyedia/)**

![Vendor Performance Scorecard Demo](./docs/brag-preview.gif)

> **Privacy and Data Mode:** Every company name, contract ID, and contract value in this repository is simulated dummy data. Because the entire app runs inside one static HTML file with no external libraries or backend requests, it works directly in any browser or on GitHub Pages. *(In-app labels are written in Indonesian for procurement operations teams.)*

---

## Core Modules

| View | What It Tracks |
| :--- | :--- |
| **Summary & IKR Index (`Ringkasan`)** | Ten headline counters (total vendors, Corporate vs. Contractor split, contract counts, opinion survey completion, and evaluation coverage), weighted Satisfaction Index calculation (`IKR = Sum(Score x Weight) / Sum(Weight)` across grades A to D), and interactive performance and opinion distribution bars. |
| **Corporate & Contractor Contracts (`BU` / `PR`)** | Separate views for Corporate Vendors (`Badan Usaha`) and Contractors/Individuals (`Perorangan / Mandor`). Each row opens a category-specific weight matrix across 5 supplier classifications (`Supplier`, `Kontraktor / Subkontraktor`, `Alat`, `Jasa Konsultansi`, `Jasa Lainnya`) and 7 evaluation parameters, plus a 5-aspect Likert feedback breakdown tab. |
| **Division Follow-Up Monitor (`Per Divisi`)** | Filters survey scores and corrective-action tracking (`Temuan`, `Akar Masalah`, `Rencana Perbaikan`, `Penanggung Jawab`, `Target`, and `Open` / `Dalam progres` / `Closed` status) by user division. |

---

## Technical Details

- **Single-File Deployment:** CSS, responsive layout, scoring logic, SVG/CSS distribution charts, and state management live inside one `index.html` file with zero npm build steps or runtime dependencies.
- **Dynamic Category Weights:** Automatically applies the matching percentage weighting across 7 parameters (`Mutu`, `Waktu & Pemenuhan`, `HSSE`, `Kapabilitas & Sumber Daya`, `Metode & Teknis`, `Layanan & Responsivitas`, `Administrasi & Kepatuhan`) based on vendor classification.
- **Theme Support:** Respects OS light and dark color schemes automatically via CSS custom properties (`prefers-color-scheme: dark`).

---

## Running Locally

Open `index.html` directly in any modern browser, or serve it with any static file server:

```bash
npx serve .
```
