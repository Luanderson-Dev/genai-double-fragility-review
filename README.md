# Beyond Vibe Coding: GenAI's Double Fragility & Socratic-Security Architecture

[![Preprint DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24664705-blue)](https://doi.org/10.5281/zenodo.24664705)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--8236--6054-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0000-8236-6054)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

> **Replication package and preprint** accompanying the paper:  
> ***Beyond Vibe Coding: An Integrative Review of GenAI's Double Fragility and a Socratic-Security Architecture for Computing Education***  
> **Author:** Luanderson Pimenta Mendes (Department of Computer Engineering, Universidade de Franca — UNIFRAN, Brazil)

---

## TL;DR

Generative AI accelerates code production, yet empirical studies (2024–2026) reveal a **double fragility**: declining code comprehension (-17 pp), reduced independent persistence, and systemic OWASP Top 10 vulnerabilities (45% of LLM-generated samples).  
This work synthesizes **13 primary academic and industry studies** following PRISMA 2020 and proposes a **three-layer educational architecture** (RS1–RS6) that uniquely closes the loop between **adaptive Socratic AI tutoring** and **automated SAST/DAST security validation (CWE/CVSS)**, alongside an eight-week RCT validation protocol (n = 90).

📄 **Read the full paper:** [`paper/preprint.pdf`](paper/preprint.pdf) or on [Zenodo (DOI: 10.5281/zenodo.24664705)](https://doi.org/10.5281/zenodo.24664705).

---

## Repository Structure

```text
genai-double-fragility-review/
├── README.md                  # Project overview, PRISMA summary, and citation metadata
├── LICENSE                    # Creative Commons Attribution 4.0 International (CC BY 4.0)
├── paper/
│   ├── main.tex               # IEEEtran LaTeX manuscript source
│   ├── references.bib         # BibTeX references
│   └── preprint.pdf           # Compiled IEEE-format preprint (add after compiling in Overleaf)
├── data/
│   └── extracted_studies.csv  # Standardized 10-column extraction dataset (n = 13 primary studies)
└── protocol/
    └── search_strings.md      # Full Boolean search strings and database-specific adaptations
```

---

## Review Protocol & PRISMA 2020 Summary

* **Methodology:** Integrative Review (Whittemore & Knafl, 2005) + Thematic Synthesis (Cruzes & Dybå, 2011) + PRISMA 2020 (Page et al., 2021).
* **Temporal Window:** January 2024 – April 2026.
* **Sources:** IEEE Xplore, ACM Digital Library, Scopus, arXiv (`cs.SE`, `cs.CY`, `cs.LG`), Google Scholar, and primary industry telemetry (Stack Overflow, Veracode, GitHub, METR, Anthropic, Gartner).
* **Selection Funnel:**
  1. **Identification:** `420` records (`412` academic + `8` gray literature)
  2. **Screening:** `367` unique records (`53` duplicates removed; `312` excluded by title/abstract)
  3. **Eligibility:** `55` full-text documents assessed (`42` excluded by scope, language, or non-primary data)
  4. **Included:** **`13` primary studies** (`5` Axis 1 — Adoption & Productivity; `5` Axis 2 — Cognitive & Security Risks; `3` Axis 3 — Socratic Pedagogy & Platforms; *Becker et al. bridges Axes 1 & 2*)

---

## Core Architectural Contributions (RS1–RS6)

| Layer / Engine | Requirement | Function |
| :--- | :---: | :--- |
| **Adaptive Tracks Engine** | `RS1`, `RS2` | Finite-state behavioral classification (*passive*, *exploratory*, *autonomous*) modulating Socratic guardrails and hint explicitness. |
| **Multidimensional Evaluator** | `RS3`, `RS6` | Parallel scoring of code comprehension (with bug injection), prompt quality, and critical thinking. |
| **Security Validation Engine** | `RS4` | Automated SAST + DAST pipeline (e.g., Bandit, SpotBugs/FindSecBugs, OWASP ZAP, Snyk) routing CWE/CVSS findings to the Socratic agent. |
| **Persistence & Traceability** | `RS5` | Versioned code artifacts, dialogue logs, and iterative learner profile telemetry. |

---

## How to Cite

```bibtex
@misc{mendes2026beyond,
  author       = {Mendes, Luanderson Pimenta},
  title        = {Beyond Vibe Coding: An Integrative Review of GenAI's Double Fragility and a Socratic-Security Architecture for Computing Education},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24664705},
  url          = {https://doi.org/10.5281/zenodo.24664705}
}
```

---

## License & Contact

This replication package and dataset are licensed under [CC BY 4.0](LICENSE).  
**Contact:** `contato@luanderson.dev.br` | **ORCID:** [0009-0000-8236-6054](https://orcid.org/0009-0000-8236-6054)
