# Resume Studio Pro — PhotOm Designs

![Version](https://img.shields.io/badge/release-v2.0-1d4ed8?style=for-the-badge)
![Architecture](https://img.shields.io/badge/architecture-Single--File%20HTML5-0f766e?style=for-the-badge)
![ATS Ready](https://img.shields.io/badge/ATS-12%20Optimized%20Themes-15803d?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/dependencies-Zero%20Build%20Tools-334155?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-475569?style=for-the-badge)

**Resume Studio Pro** (`resume-studio_ats.html`) is a single-page, zero-dependency **ATS-friendly Resume & CV Builder** crafted by **PhotOm Designs**. Engineered as the v2.0 evolution of [CV-Resume Maker (v1.0)](https://github.com/om0770/CV-Resume_maker_by_Om-Photom_Designs-), this release expands the builder into a complete multi-view resume studio featuring **12 ATS-ready A4 templates**, an interactive ATS checklist drawer, AI drafting & file analysis tools, an analytics dashboard, dark mode, and a security/MFA workspace—all inside one portable HTML file.

[Live Demo](https://om0770.github.io/<YOUR-NEW-REPO-NAME>/resume-studio_ats.html) · [Report a Bug](https://github.com/om0770/<YOUR-NEW-REPO-NAME>/issues) · [Request a Feature](https://github.com/om0770/<YOUR-NEW-REPO-NAME>/issues) · [Previous Release (v1.0)](https://github.com/om0770/CV-Resume_maker_by_Om-Photom_Designs-)

---

## 📸 Preview

> *Add your screenshots in an `assets/` folder and update the paths below.*

| Split-Pane Builder (Light) | Dark Mode Studio | Mobile Edit / Preview Switch |
| :---: | :---: | :---: |
| ![Builder Light](assets/preview-light.png) | ![Builder Dark](assets/preview-dark.png) | ![Mobile View](assets/preview-mobile.png) |

---

## ✨ Key Features

### 📝 Split-Pane Resume Builder
- **Multi-View Workspace:** Collapsible 3-line navigation menu switching smoothly between **Builder**, **Dashboard**, and **Security** views, paired with a sticky utility subbar and dedicated **Export CV** action.
- **Guided Stepper Editor:** Clean step-by-step form flow with completion states, repeatable entry cards, country-code phone selectors, inline formatting popovers, and smart autocomplete menus.
- **Live Scaled A4 Canvas:** Real-time preview locked to true A4 proportions (`794px × 1123px` / `210mm × 297mm`) with desktop full-preview expansion and a pinned mobile **Edit Form / Preview CV** toggle.
- **Interactive Canvas Photo Cropper:** Built-in drag-and-position image cropper modal, plus an instant **ATS No-Photo** toggle for strict text-only job applications.
- **Print-True Dark Mode:** Full Light and Dark UI themes while keeping the A4 resume sheet crisp white (`#ffffff`) for accurate PDF/print visualization.

### 🎯 ATS Readiness & Print Engine
- **ATS Score Meter & Checklist Drawer:** Expandable diagnostic drawer inside the preview toolbar to verify structure and ATS compatibility before exporting.
- **Cross-Browser A4 PDF Export:** Dedicated `@media print` rules (`@page { size: A4 portrait; margin: 0; }`) with exact color preservation (`print-color-adjust: exact`) and automatic pagination break guards (`break-inside: avoid`, `break-after: avoid`) so section headings and experience cards never split awkwardly across pages.

### 🤖 AI Assist, File Analyzer & Live Search
- **AI Draft Suggestions:** Contextual draft suggestion panels directly inside editor sections for quick, role-aligned writing.
- **AI File Analyzer:** Interactive drag-and-drop modal for analyzing uploaded documents and surfacing structured feedback.
- **Live Search Panel:** Built-in quick-query presets and cited clickable source links.

### 📊 Analytics Dashboard & 🔐 Security Workspace
- **Analytics Dashboard:** Track resume insights with a 4-column KPI overview, interactive SVG/bar/donut charts, and searchable data tables.
- **Security & MFA Panel:** Multi-factor authentication interface featuring a live TOTP authenticator code simulator with countdown bar, recovery codes grid, cloud-sync controls, and clear privacy disclaimers.

---

## 🎨 12 Included ATS-Friendly Themes

| # | Theme Name | Class ID | Style & Best Use Case |
| :-: | :--- | :--- | :--- |
| 1 | **Ivy League Ledger** | `theme-harvard` | Classic centered serif (`Source Serif 4`) with double-ruled header — executive & academic roles |
| 2 | **Vanguard Executive** | `theme-vanguard` | Crisp corporate hierarchy with bold top navy accent border — management & consulting |
| 3 | **Atelier Editorial** | `theme-atelier` | Refined `Playfair Display` typography with warm accents — editorial, design & brand roles |
| 4 | **Monolith Swiss Grid** | `theme-monolith` | Structured Swiss typographic grid with bold left-aligned section labels — architecture & product |
| 5 | **Meridian Teal** | `theme-meridian` | Clean modern layout with a subtle teal-tinted header card — healthcare, SaaS & operations |
| 6 | **Systems Engineer** | `theme-terminal` | Technical layout pairing `DM Sans` body text with `JetBrains Mono` headings & tabular dates — engineering |
| 7 | **Cobalt Executive Split** | `theme-cobalt-split` | Hybrid-ATS two-column layout with a high-contrast dark slate sidebar — tech & leadership |
| 8 | **Sage Studio Split** | `theme-sage-split` | Ink-saving hybrid-ATS split layout with a soft sage sidebar — print-friendly modern CVs |
| 9 | **Obsidian Header Band** | `theme-horizon-band` | Bold full-width dark header banner paired with a clean single-column body — high visual impact |
| 10 | **Compact One-Page Pro** | `theme-compact-pro` | High-density typography with shaded section headers — fitting extensive experience onto 1 page |
| 11 | **Oxford Legal & Finance** | `theme-oxford-serif` | Formal `Merriweather` serif design with centered rule-framed headings — law, banking & finance |
| 12 | **Nordic Air Minimal** | `theme-nordic-air` | Ultra-clean minimalist layout with generous whitespace and hairline dividers — all industries |

---

## 🔄 Upgrade Summary: v1.0 → v2.0

| Capability | Release v1.0 | Release v2.0 (`resume-studio_ats.html`) |
| :--- | :--- | :--- |
| **Workspace** | Single-view builder | 3-view studio (**Builder**, **Dashboard**, **Security**) + sticky subbar |
| **Themes** | Starter layouts | **12 dedicated ATS & Hybrid-ATS A4 themes** |
| **ATS Checks** | Manual review | Interactive **ATS Score Meter**, checklist drawer & **No-Photo** toggle |
| **Appearance** | Light UI | **Light / Dark Mode** UI with print-accurate white A4 paper |
| **AI & Research** | Basic entry | **AI Drafts**, drag-and-drop **File Analyzer**, and **Live Search** |
| **Media & Print** | Standard print | Interactive **Canvas Photo Cropper** + cross-browser **A4 Print Engine** |
| **Mobile UX** | Basic responsive layout | Dedicated **Edit Form / Preview CV** switch & touch-optimized controls |

---

## 📂 Repository Structure

```text
<YOUR-NEW-REPO-NAME>/
├── resume-studio_ats.html   # Complete self-contained application (HTML5 + CSS3 + JS)
├── assets/                  # Optional screenshots for README documentation
└── README.md                # Project documentation
```

---

## 🚀 Getting Started

### Option 1: Run Locally (Zero Setup)
1. Clone this repository:
   ```bash
   git clone [https://github.com/om0770/](https://github.com/om0770/)<YOUR-NEW-REPO-NAME>.git
   cd <YOUR-NEW-REPO-NAME>
   ```
2. Open `resume-studio_ats.html` directly in Chrome, Edge, Firefox, or Safari.
3. No Node.js, npm, build steps, or local server required.

### Option 2: Host Free with GitHub Pages
1. Push `resume-studio_ats.html` (or rename a copy to `index.html`) to your `main` branch.
2. Go to **Repository Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. Your live app will be available at `https://om0770.github.io/<YOUR-NEW-REPO-NAME>/`.

---

## 🖨️ Best Practices for Pixel-Perfect PDF Export

When clicking **Export CV** (or pressing `Ctrl + P` / `Cmd + P`):
- **Destination:** Save as PDF
- **Paper Size:** `A4` (`210mm × 297mm`)
- **Margins:** `None`
- **Scale:** `Default` (`100%`)
- **Options:** Enable **Background graphics** (essential for sidebar and header-band themes) and disable **Headers and footers**.

---

## 🧰 Tech Stack & Typography

- **Core:** Single-file Vanilla HTML5, CSS3 (Custom Properties, Grid, Flexbox, `@media print`), and JavaScript.
- **Fonts (Google Fonts):** `Plus Jakarta Sans`, `DM Sans`, `JetBrains Mono`, `Source Serif 4`, `Playfair Display`, and `Merriweather`.
- **Accessibility:** Keyboard `focus-visible` outlines, ARIA menu/state attributes, semantic headings, and `prefers-reduced-motion` support.

---

## 🤝 Contributing

Contributions, theme ideas, and bug reports are welcome:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/new-theme`).
3. Commit your changes (`git commit -m "Add new ATS theme"`).
4. Push to the branch (`git push origin feature/new-theme`) and open a Pull Request.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

## 👨‍💻 Author & Brand

Created by **Om Prakash — PhotOm Designs**  
- 🔗 Portfolio & Links: [linko.page/prakash](https://linko.page/prakash)  
- 💻 GitHub: [@om0770](https://github.com/om0770)  
