# USA Mathematical Talent Search (USAMTS) Solutions (Years 37–38)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)

> **Complete Proof-Writing Archive (2025–2026):** All written solutions submitted across five rounds of the USA Mathematical Talent Search (Year 37 Rounds 1–3 and Year 38 Rounds 1–2), spanning algebra, combinatorics, Euclidean geometry, number theory, and discrete probability.

## Overview & Motivation

The [USA Mathematical Talent Search (USAMTS)](https://www.usamts.org/) is a free, proof-based mathematics competition for U.S. middle and high school students hosted by the Art of Problem Solving Initiative, giving participants roughly one month per round to construct and write rigorous proofs.

This repository collects **all of my solution PDFs** from Years 37 and 38. Official AoPS problem sheets have been removed out of respect for copyright (each round links to the official [USAMTS Problem Archive](https://www.usamts.org/Problems/U_Problems.php)), and personal USAMTS account identifiers (username and ID#) have been stripped from every page.

## Solutions Index

| Season | Round | Problems Included | Format | Solution PDF |
|---|---|---|---|---|
| **Year 37** (2025–2026) | Round 1 | Problems 1–5 | Typeset PDF (6 pp.) | [`solutions/usamts-year37-round1-solutions.pdf`](solutions/usamts-year37-round1-solutions.pdf) |
| **Year 37** (2025–2026) | Round 2 | Problems 1–5 | Typeset PDF (9 pp.) | [`solutions/usamts-year37-round2-solutions.pdf`](solutions/usamts-year37-round2-solutions.pdf) |
| **Year 37** (2025–2026) | Round 3 | Problems 1–5 | Typeset PDF (12 pp.) | [`solutions/usamts-year37-round3-solutions.pdf`](solutions/usamts-year37-round3-solutions.pdf) |
| **Year 38** (2026–2027) | Round 1 | Problems 1–5 | LaTeX / Typeset PDF (8 pp.) | [`solutions/usamts-year38-round1-solutions.pdf`](solutions/usamts-year38-round1-solutions.pdf) |
| **Year 38** (2026–2027) | Round 2 | Problems 1–5 | Handwritten / Scan PDF (9 pp.) | [`solutions/usamts-year38-round2-solutions.pdf`](solutions/usamts-year38-round2-solutions.pdf) |

## Representative Highlights (3-Minute Reading Guide)

If you have 3 minutes to sample the proof style across domains, start with **`solutions/usamts-year38-round1-solutions.pdf`**:
- **Problem 3/1/38 (Probability, pp. 4–5):** Solves a renewal recurrence by induction to derive the geometric jump distribution $q_n = p(1 - p)^{n-1}$, then couples the process to coin flips to obtain $E[N] = 1 + (n - 1)p$.
- **Problem 4/1/38 (Geometry, pp. 6–7):** Reflects the common point across the semicircle center to turn tangency radii into midsegments, then uses distance-sum monotonicity to prove $a + b = r$.
- **Problem 5/1/38 (Combinatorics, p. 8):** Reduces circular arc-sum avoidance via prefix sums to counting $(n-1)$-element independent sets on a $2n$-vertex path graph, yielding $\binom{n+2}{3}$.

```text
.
├── README.md
├── LICENSE
└── solutions/
    ├── usamts-year37-round1-solutions.pdf
    ├── usamts-year37-round2-solutions.pdf
    ├── usamts-year37-round3-solutions.pdf
    ├── usamts-year38-round1-solutions.pdf
    └── usamts-year38-round2-solutions.pdf
```

## Context & Contribution

All solutions were solved and written independently by **Iris Liu** during the 2025–2026 and 2026–2027 USAMTS seasons.

## Scope & Limitations

- **Competition Problem-Solving Archive:** These are written proofs to posed competition problems rather than original research theorems.
- **Unedited Submissions:** Solutions are archived as submitted (with only problem sheets and personal account identifiers removed) and have not been rewritten against official AoPS rubrics; official alternative proofs are hosted on [usamts.org](https://www.usamts.org/Problems/U_Problems.php).
- **Formatting Progression:** Earlier rounds (Year 37) were typeset in Word; Year 38 Round 1 was typeset in LaTeX, and Year 38 Round 2 was written cleanly by hand on tablet.

## License

My written solutions are released under [CC-BY-4.0](LICENSE). All original USAMTS problem statements remain the copyright of Art of Problem Solving Initiative, Inc.
