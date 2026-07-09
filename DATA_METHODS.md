# Data assembly & provenance

This document records exactly how the pediatric ENT fee-schedule data in
`Data/Reimbursement_CPT_Codes/` was assembled, because — unlike the companion
rhinology project, which shipped pre-processed per-locality files for every year
— the pediatric datasheet supplied by the study team contained only the 2000 and
2025 Physician Fee Schedule (PFS) extracts. The intervening years were rebuilt
from primary CMS sources and validated against known-good references.

## The 25 CPT codes

`21320, 21501, 31500, 31525, 31541, 31601, 31613, 31615, 31622, 31630, 41010,
42820, 42821, 42825, 42826, 42830, 42831, 42960, 43215, 69421, 69424, 69436,
69610, 69620, 69631` — grouped into 12 procedure groups in
`Supplementary_Tables/ST1/ST1.csv`. The grouping was reverse-engineered from the
study datasheet's "Comparison 00-25" sheet: every group's mean facility price
(2000 and 2025) and mean work RVU reproduce the datasheet's per-procedure values
exactly.

## Facility Price reconstruction

The CMS-published facility price for a code in a locality is:

```
Facility Price = ConversionFactor
               × ( WorkRVU × GPCI_work
                 + FacilityPE_RVU × GPCI_pe
                 + MP_RVU × GPCI_mp )
```

This identity was confirmed against the datasheet to the cent. Each year's
per-locality file is therefore rebuilt from two public CMS inputs:

- **PPRRVU** (national RVUs, status, conversion factor) and **GPCI** (per-locality
  geographic indices), both from the CMS **PFS Relative Value Files** annual
  bundles (`RVU00`–`RVU25`).

### Per-year sources

| Years | Source | Notes |
|-------|--------|-------|
| 2000, 2025 | Study datasheet (`2025 Inflation Adjusted.xlsx`) | Used verbatim; these are the exact anchors the paper reports. |
| 2003–2024 | CMS RVU annual bundles (final/`D` release where available, else `A`/`C`) | Reconstructed per-locality via the identity above. |
| 2001, 2002 | Interpolated | CMS bundles for these two years are no longer downloadable. |

### Validation

Each reconstructed year was checked against an independent per-locality facility
price reference (the companion rhinology dataset, whose rhinology CPT codes live
in the same PPRRVU/GPCI bundles):

- 2025 reconstruction vs. the datasheet: **max error 0.02%**.
- 2003–2006, 2009–2024 vs. reference: **max error < 0.6%** (mostly < 0.2%).
- 2010 transition year vs. reference: **0.02%** using the *transitioned* facility
  PE RVU (the amount CMS actually paid during the 2007–2013 PE transitions); the
  *fully-implemented* PE column gives ~4% error and is not used.

### Known caveats

- **2007 and 2008** are early PE-transition years. Neither the transitioned nor
  the fully-implemented PE column reproduces the reference to < 1% (transitioned
  overshoots ~6–8%, fully-implemented ~2–4%), indicating the reference itself
  used a different quarterly release for these two years. We use the
  transitioned PE (the actual Medicare-paid amount) for internal consistency;
  the ~2–6% absolute difference for 2007–2008 does not affect any trend or
  conclusion (percent-change is measured from the 2000 baseline).
- **2001–2002** are linear interpolations of RVUs between 2000 and 2003 applied
  to the 2000 locality/GPCI structure with the published conversion factors
  (2001 = 38.2581, 2002 = 36.1992). Work RVUs for these codes were essentially
  unchanged across 2000–2003, so the interpolation error is small.

## Volume & reimbursement (F3/F4)

`Data/Medicare_Part_B_NSD/` (2000–2024) are the CMS Part B Fee-For-Service
National Summary Data files, unchanged from the companion project (they contain
all HCPCS codes). The notebooks filter to the 25 pediatric codes. Note that CMS
suppresses codes with very low beneficiary counts, so some low-volume groups
begin partway through the series.

## Headline numbers reproduced

- Mean inflation-adjusted facility reimbursement: **\$443.60 (2000) → \$252.50
  (2025)**.
- Mean work RVU: **3.35 (2000) → 3.55 (2025)**.
- All 12 procedure groups: inflation-adjusted decline with p < 0.001
  (`Supplementary_Tables/ST2/ST2.csv`).

These match the submitted abstract exactly.
