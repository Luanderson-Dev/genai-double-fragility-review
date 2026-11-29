# Search Protocol & Database-Specific Adaptations

This document details the literal Boolean search strings, temporal filters, database-specific syntax adaptations, and eligibility criteria executed in the integrative review:

> *Beyond Vibe Coding: An Integrative Review of GenAI's Double Fragility and a Socratic-Security Architecture for Computing Education*  
> **DOI:** [10.5281/zenodo.24664705](https://doi.org/10.5281/zenodo.24664705)

---

## 1. Temporal Window

All database searches were restricted to publications dated between **January 2024 and April 2026**. Foundational methodological references (Whittemore & Knafl, 2005; Kitchenham & Charters, 2007; Cruzes & Dybå, 2011; Page et al., 2021) were cited strictly to ground the review protocol and excluded from the primary corpus count.

---

## 2. Core Boolean Search Strings

### Axis 1 — Adoption and Productivity Landscape
```text
("generative AI" OR "GenAI" OR "large language model" OR "LLM" OR "AI coding assistant" OR "Copilot")
AND ("software development" OR "software engineering")
AND ("adoption" OR "productivity" OR "developer survey" OR "market")
```

### Axis 2 — Cognitive and Security Risks
```text
("generative AI" OR "LLM" OR "Copilot" OR "ChatGPT")
AND ("code security" OR "vulnerability" OR "cognitive load" OR "over-reliance" OR "shallow learning" OR "trust")
```

### Axis 3 — Active Socratic Pedagogy and Educational Platforms
```text
("generative AI" OR "LLM" OR "intelligent tutoring system")
AND ("programming education" OR "computer science education" OR "software engineering education")
AND ("Socratic" OR "adaptive learning" OR "scaffolding" OR "metacognition")
```

---

## 3. Database-Specific Adaptations

| Source | Field / Syntax Adaptation | Language & Date Filter |
| :--- | :--- | :--- |
| **IEEE Xplore** | Executed in `All Metadata` | Date selector: Jan 2024 – Apr 2026 |
| **ACM Digital Library** | Executed in `Anywhere` | English; Jan 2024 – Apr 2026 |
| **Scopus** | Executed with `TITLE-ABS-KEY(...)` | English/Portuguese; 2024–2026 |
| **arXiv** (`cs.SE`, `cs.CY`, `cs.LG`) | Fragmented into sequential sub-queries due to simplified search syntax, followed by manual consolidation and deduplication | Jan 2024 – Apr 2026 |
| **Google Scholar** | Applied `intitle:` operator to the most distinctive terms of each axis to control result heterogeneity | Jan 2024 – Apr 2026 |
| **Gray Literature** | Targeted retrieval of primary industry research reports (Stack Overflow Developer Survey, Veracode Research Reports, GitHub Octoverse, METR Research, Anthropic Research, Gartner Reports) | Jan 2024 – Apr 2026 |

---

## 4. Inclusion and Exclusion Criteria

### Inclusion Criteria (all must be met)
1. Published between January 2024 and April 2026.
2. Written in English or Portuguese.
3. Document type restricted to peer-reviewed articles, indexed conference proceedings, recognized theses/dissertations, or primary technical reports from established industry organizations.
4. Direct alignment with at least one of the three thematic axes.
5. Full text available for complete reading and verification.

### Exclusion Criteria (any triggers exclusion)
1. Opinion pieces, short editorials, secondary news aggregators, or non-empirical blog posts.
2. Duplicate records across databases.
3. Studies addressing Generative AI outside software development or computing education.
4. Purely promotional institutional materials lacking verifiable primary empirical data.
