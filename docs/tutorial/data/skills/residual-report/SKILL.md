---
name: residual-report
description: "Writes a P-wave travel-time residual report under the tutorial observatory's rules (reference model KRSO-1D v2, pick rules PQ-1..PQ-7, report format RR-2). Use for residuals, travel times, picks, Pn, Pg, Moho, residual report."
allowed-tools: "python_exec file_read file_write search_docs shell_exec"
metadata:
  x-r4-keywords: "residual, residuals, travel time, pick, picks, Pn, Pg, Moho, residual report, KRSO, 残差, 走時, モホ"
---

# Residual report

Write travel-time residual reports for the Kinki Regional Seismic Observatory
(an invented observatory; tutorial material in
`docs/tutorial/data/knowledge-pack`).

## Procedure

1. Before computing, search the project documents for "KRSO-1D v2", "PQ-3",
   and "RR-2". Never rely on memory for model values or thresholds; quote the
   source document.
2. Use the reference model required by RM-1, name it, and never mix models
   within one residual report.
3. Compute residuals as observed − predicted with the tutorial's eikonal
   solver (`docs/tutorial/tasks/eikonal`). Keep only the first P arrival per
   station (PQ-1), reject |residual| > 2.5 s (PQ-3), and check Pn labels
   against 140 km (PQ-5). Report how many picks were rejected and why.
4. Require at least 8 accepted stations. If there are fewer, mark the report
   *provisional* (PQ-7).
5. Name and cite the pick source. For downloaded ISC data, cite
   "International Seismological Centre (2026), On-line Bulletin,
   https://doi.org/10.31905/D808B830". For the offline fallback, state that
   the picks are SYNTHETIC.

## Output

Write the RR-2 report with these sections in this order:

1. **Header:** event (origin time UTC, latitude, longitude, depth), pick source
   (catalogue name and citation), reference model name and version. When PQ-7
   applies, mark the report *provisional* here.
2. **Table:** one row per station with station code, epicentral distance (km),
   phase, observed travel time (s), predicted travel time (s), residual
   (s, observed − predicted), and accepted / rejected status with the PQ rule.
3. **Summary:** number of accepted stations, number of rejected picks and their
   PQ rules, mean residual, RMS residual, and the mean residual of Pg and Pn
   separately.
4. **Figure:** travel time against epicentral distance, with observed picks as
   points and the model prediction as a line.
5. **Reproducibility line:** solver, grid spacing, the command that re-creates
   the report, and the station whose residual you recomputed by hand.
