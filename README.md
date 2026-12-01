# 06 | HTRC vs. FSRDC Non-Consumptive Data Governance Benchmark

## Research Question
How do foundational legal mandates—judicial Fair Use (*Authors Guild v. HathiTrust*) versus statutory federal confidentiality (Title 13 / Title 26)—produce divergent organizational architectures, researcher access friction, and algorithmic reconstruction risks across restricted-data infrastructures?

## Scope & Institutional Collaboration
Developed as a UIUC Gies College of Business BADM 590 comparative governance study in collaboration with **Glen Layne-Worthey** (Associate Director, [HathiTrust Research Center](https://www.hathitrust.org/htrc)) and aligned with the [NIST Privacy Framework v1.0](https://www.nist.gov/privacy-framework):
- **HTRC Technical Stack:** Data Capsules, Extracted Features (EF JSON page-level token distributions), and TORCHLITE workset analytics.
- **FSRDC Technical Stack:** Physical/virtual [Federal Statistical Research Data Center](https://www.census.gov/about/adrm/fsrdc.html) enclaves, Special Sworn Status (SSS) vetting, and formal disclosure avoidance review.
- **Empirical Companion Work:** Quantitative stress-testing and algorithmic reconstruction analysis of HTRC Extracted Features to measure practical non-consumptive boundaries.

## Visualization

### Comparative Architecture Across 10 NIST Privacy Framework v1.0 Control Dimensions
![HTRC vs FSRDC Governance Architecture](charts/01_nist_governance_architecture.png)

## 10-Dimension NIST Privacy Framework v1.0 Audit Matrix

| # | NIST Privacy Dimension | HTRC (Fair Use / Non-Consumptive) | FSRDC (Statutory Confidentiality) |
| :-: | :--- | :--- | :--- |
| 1 | Inventory & Mapping | Bibliographic catalog + EF feature schemas | Agency microdata crosswalks & restricted metadata |
| 2 | Business Environment | Distributed academic library consortium | Federal statistical system (Census, IRS, NCHS) |
| 3 | Risk Assessment | Copyrighted text-reconstruction & market-substitution risk | Individual / establishment re-identification risk |
| 4 | Governance Policies | *Authors Guild v. HathiTrust* Fair Use terms | Title 13 / Title 26 criminal-penalty statutes |
| 5 | Risk Management Strategy | Non-consumptive abstraction (EF + Data Capsules) | Physical/virtual isolation + formal privacy budgets |
| 6 | Data Processing Management | Pre-computed JSON token features + worksets | Controlled enclave compute with zero internet access |
| 7 | Disassociated Processing | Page-level bag-of-words decoupling from raw prose | De-identified PIK linkage inside secure enclave |
| 8 | Access Control | Open EF download + institutional Capsule vetting | Special Sworn Status (SSS) background clearance |
| 9 | Awareness & Training | Researcher non-consumptive policy attestations | Mandatory annual Census confidentiality training |
| 10 | Output Disclosure Review | Automated/manual capsule result export checks | Strict Disclosure Review Board (DRB) cell suppression |
