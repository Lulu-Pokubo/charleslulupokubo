# Charles Lulu-Pokubo — Portfolio

Static GitHub Pages site for Charles Lulu-Pokubo, Project Coordinator and Business Analyst (PMP, CAPM), based in Saskatoon, SK.

This is a one-page site built on the [Massively](https://html5up.net/massively) template by HTML5 UP (CCA 3.0 — see `LICENSE.txt` and `README.txt`). There is no build step. Upload the contents of this folder to the `charleslulu.github.io` repository (files at the repo root, not inside a subfolder).

## What's on the site

- Hero, about section (from the CV), project cards, and a contact footer
- Photo: `images/charles-profile.jpg`
- CV: `files/Charles-Lulu-Pokubo-CV.pdf`
- Charles's own projects:
  - **SQL Sales** (featured; no write-up link yet)
  - **Bike Gear Solutions Dashboard** (9 August 2025) — OneDrive link
  - **AdventureWorks Power BI Dashboard** (17 July 2025) — Adobe link
- Projects named on the CV:
  - **CoffeeCo — Sales Performance Optimization** (35% sales visibility, 40% reporting turnaround)
  - **Aurora Bank — Process & Controls Enhancement**
  - **IntelliMed — ERP Transformation** (BRD, gap analysis, RTM, business case)
- Additional case-study cards that still need Charles to confirm role and figures (each has an HTML comment `Verify with Charles: confirm role and figures`):
  - NovaMart — Customer and Product Insight Optimization
  - EcoGrow — Business Analysis Engagement, MVP to Future-State Investment Case
  - Synergy Enterprises — Enterprise HR Transformation
  - ZediMart — Customer Intelligence & Executive Decision Support
- Contact: Saskatoon, SK; phone `(306) 880-4596`; email `charleslulupobosky@gmail.com`; LinkedIn `linkedin.com/in/charles-lulu-pokubo`


## Project detail pages

Each project card links to its own page (plain HTML, no build step). Styling is in `assets/css/detail.css`. Each detail page also has a **Download case study (PDF)** button that opens a case-study document in `files/case-studies/`.

| Page | Source of content |
| --- | --- |
| `sql-sales.html` | Charles's own project; placeholders marked `EDIT ME` |
| `bike-gear-solutions-dashboard.html` | Charles's own project; "View full report" opens the OneDrive link; placeholders marked `EDIT ME` |
| `adventureworks-power-bi-dashboard.html` | Charles's own project; "View full report" opens the Adobe link; placeholders marked `EDIT ME` |
| `coffeeco.html`, `aurora-bank.html`, `intellimed.html` | CV first, with fuller project-level facts added; marked `Verify with Charles` |
| `novamart.html`, `ecogrow.html`, `synergy-enterprises.html`, `zedimart.html` | Project-level facts; marked `Verify with Charles: confirm role and figures` |

Search the HTML for `EDIT ME` and `Verify with Charles` to find every spot that needs his input. Each page ends with an Artefacts section where links to his own files can go.

## What you may still want to add

Search `index.html` for `EDIT ME` and `Verify with Charles`.

1. **SQL Sales** — add a fuller description, tools/methods, results, a dashboard screenshot if available, and a project link. `images/car1.webp` through `images/car6.webp` came with the original site.
2. **Bike Gear Solutions** and **AdventureWorks** — add tools/methods and results from the actual work when you have them. AdventureWorks uses `images/Power Bi pic.png` as the cover; `images/adworks.webp` is still in `images/` if you prefer it.
3. **Shared case-study cards** — confirm role and figures, then swap placeholder covers and add write-up links when you have them.
4. **GitHub** — icon markup is commented out in the nav and footer. Uncomment and add a URL if you want it shown.

## Local preview

From this folder:

    python3 -m http.server 8080

Then open http://localhost:8080/
