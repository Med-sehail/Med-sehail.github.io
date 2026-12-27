# Mohamed Amine Sehail — Engineering ePortfolio

Live site: [https://med-sehail.github.io](https://med-sehail.github.io)

Personal engineering ePortfolio and M1 S7 Personal Professional Project (PPP) built for **Toulouse INP-ENSEEIHT** (Department of Digital Sciences — *HPC & Big Data* track).

## Included Portfolio Deliverables
- `index.html` — Responsive single-page ePortfolio implementing all 6 ENSEEIHT tabs with interactive sub-tabs (STAR case studies, 3A M2 strategy, 17-week mobility scenarios, RSE roadmap, and complete PPP Dossier).
- `resume-eng.pdf` / `resume-fr.pdf` — 1-page ATS-friendly LaTeX resumes (sources in `../../cv/`).
- `cover-letter-eng.pdf` / `cover-letter-fr.pdf` — Tailored Summer 2027 sample cover letters (French AFNOR NF Z11-001 VOUS–JE–NOUS & English; sources in `../../cv/`).
- `ppp-presentation.pdf` — 8-slide widescreen English PPP presentation (source in `../../ppp/build_ppp_slides.py`).
- `s6-internship-report.pdf` — 1-page English S6 discovery internship report on BLM Promotions (source in `../../ppp/s6-internship-report.tex`).
- `profile.jpg` — Studio headshot portrait.

## Rebuilding & Syncing PDFs
- Resumes & Cover Letters: `cd ../../cv && make`
- PPP Slides & S6 Report: `cd ../../ppp && make`
