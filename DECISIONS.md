# Decisions

One line per decision: date — decision — why — who decided. Lines are never rewritten; a
reversal is a new line citing the date it changes.

2026-09-30 — Port the notebooks to a Python package, keeping their expression order and random-number consumption — the port must agree with the archived notebooks exactly — Jones Jr.
2026-09-30 — Freeze `archive/` by SHA-256; fixes go in `src/` with the difference written down — the archive is the evidence of what produced the paper — Jones Jr.
2026-09-30 — Commit `data/raw/` and the final tables, figures and reproduction report — every input is small and public, and readers see outputs without running anything — Jones Jr.
2026-09-30 — Sessions open pull requests and Jones Jr. merges — one reviewer for every change to the published code — Jones Jr.
2026-10-01 — Correct Tables 12, 14 and 15 from the paper's equations: a mixed 8,760-hour year, an energy-weighted blend, reserve capacity not charged, and Eq. 12 as a relative reduction — Table 12's LCOE column does not follow from its printed inputs, and the code behind Tables 14 and 15 was lost, so the published values cannot be reproduced — Jones Jr.
2026-10-01 — Publish the correction in the README, not as a journal erratum; the published values keep their DIFFERS and CODE NOT FOUND status — the conclusions are unaffected, only specific findings change — Jones Jr.
2026-10-01 — Release v1.0.0 on Zenodo through the GitHub webhook — a citable, frozen version of the code behind the paper — Jones Jr.
