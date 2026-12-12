# ISO/IEC 27001:2022 Security Assurance & Gap Assessment

**NordPay Solutions | Fictional EU fintech case study**  
Valery Mitov · December 2026 · Baseline: 12 December 2026

This portfolio illustrates a security assurance workflow for a fictional payment gateway start-up with 45 employees. It connects ISO/IEC 27001 control assessment, risk scoring, remediation tracking, evidence planning, regulatory mapping and management reporting in a single, traceable case study.

> **Scope and assurance disclaimer:** All company details, findings and ratings are simulated. No actual controls were tested, evidence collected or compliance certified.

## Security Assurance Dashboard

![NordPay Solutions Security Assurance Dashboard](./assurance-dashboard.png)

[Open the Excel dashboard](./assurance-dashboard.xlsx) · [Read the gap assessment](./iso27001-gap-assessment.md)

## Assessment at a Glance

| Metric | Baseline result |
|---|---:|
| Annex A controls assessed | 24 / 93 (25.8%) |
| Implemented (scenario assumption) | 5 / 24 (20.8%) |
| Partially implemented | 13 / 24 (54.2%) |
| Not implemented | 6 / 24 (25.0%) |
| Annex A controls requiring improvement | 19 |
| ISMS review items (clauses 4–10) | 7 |
| Open risk scenarios | 15 |
| High or critical risks | 14 (including 4 critical) |
| Outstanding corrective actions | 26 |
| Validated corrective actions | 0 / 26 |
| Validated evidence packages | 0 / 31 |

**Management priorities:** strengthen authentication, establish incident response, introduce vulnerability management, protect logging and implement monitoring. Establish ISMS governance and clarify regulatory applicability alongside technical remediation.

The 69 unassessed Annex A controls are not classified as non-applicable. The implementation percentage refers only to the 24 selected controls and is not an overall compliance score. Target risk levels are forecasts, not observed reductions.

## Project Deliverables

| Document | Purpose |
|---|---|
| [01 · ISO 27001 Gap Assessment](./iso27001-gap-assessment.md) | High-level review of clauses 4–10 and 24 selected Annex A controls; findings, priorities, expected evidence and phased roadmap. |
| [02 · Information Security Risk Register](./risk-register.xlsx) | 15 scenarios with likelihood and impact scoring, risk ownership, treatment proposals and forecast target risk. |
| [03 · Remediation Tracker](./remediation-tracker.xlsx) | 26 actions with proposed owners, deadlines, status, overdue flags and validation gates. |
| [04 · Audit Evidence Register](./audit-evidence-register.xlsx) | 31 expected evidence packages, acceptance criteria, ownership, collection and review workflow. |
| [05 · Statement of Applicability (Extract)](./statement-of-applicability.xlsx) | Draft justification for inclusion of 24 selected controls, implementation status and traceability. |
| [06 · EU Regulatory Mapping](./regulatory-mapping.md) | Indicative applicability screening and control crosswalk for GDPR, NIS2, DORA, CRA and the EU Cybersecurity Act. |
| [07 · Security Assurance Dashboard](./assurance-dashboard.xlsx) | Consolidated KPIs for control coverage, risk exposure, remediation and evidence validation. |

Markdown documents can be read directly on GitHub. Download the Excel workbooks to explore the formulas, filters, status fields and reporting sheets.

## Assurance Workflow and Traceability

`Control assessment → Risk evaluation → Remediation → Evidence review → Management reporting`

Stable identifiers connect the registers so that findings can be traced to proposed treatments, responsible owners and evidence requirements.

### Worked example: secure authentication

| Stage | Reference | Scenario / planned outcome |
|---|---|---|
| Control assessment | CA-016 / A.8.5 | MFA is enabled for administrators only; rating: Partial. |
| Risk evaluation | R-001 | Unauthorized account access; current risk 4 × 5 = 20 (Critical). |
| Corrective action | REM-013 | Enforce MFA across in-scope user accounts; proposed owner: IT Manager; target: 31 January 2027. |
| Evidence request | EV-016 | Identity configuration and MFA coverage export, including approved exceptions. |
| Validation | Pending | Review scope, coverage and exceptions before closure; reassess risk after verified treatment. |

No closure or effectiveness claim is made for this example. The forecast target score for R-001 is 10 (High), not an accepted or verified residual risk.

## Assessment Scope and Methodology

- **Organization:** fictional EU payment gateway; 45 employees, Sofia office and remote workforce.
- **Environment:** AWS-hosted platform, Microsoft 365, GitHub, Jira and managed endpoints.
- **Review scope:** payment platform, supporting infrastructure, corporate IT and remote working. Third-party internal operations and customer-side systems are excluded; dependencies remain relevant.
- **Standard:** ISO/IEC 27001:2022, including Amendment 1:2024; high-level review of ISMS clauses 4–10 and a selected Annex A sample across all four control themes.
- **Risk method:** likelihood × impact, using a project-specific 1–5 scale and defined severity thresholds. Gap priorities are separate qualitative judgments.
- **Follow-up:** proposed risk and action owners, target dates, evidence acceptance criteria and closure gates. Use the detailed tracker for action-level scheduling; the gap assessment roadmap is indicative.

## Regulatory Awareness

The crosswalk considers GDPR, NIS2, DORA, the Cyber Resilience Act (CRA) and the EU Cybersecurity Act (CSA). It distinguishes relevant security measures from legal applicability and reporting triggers. GDPR is relevant within the scenario; NIS2, DORA and CRA require further entity or product scope determinations. CSA certification relevance is considered separately.

See the [regulatory mapping and official references](./regulatory-mapping.md) for the assumptions and decision gates. ISO control implementation alone does not establish regulatory compliance.

## Skills Practised

- Security assurance and ISO 27001 control evaluation
- Risk identification, scoring and treatment planning
- Remediation tracking, escalation and closure validation design
- Audit evidence planning and acceptance criteria
- Regulatory applicability screening and control mapping
- Excel-based KPI reporting, documentation and cross-register traceability

## Limitations and Further Work

- This is a single-entity educational scenario, not an actual audit or certification engagement.
- A complete ISMS assessment, risk treatment process and approved SoA would require a full Annex A comparison and any additional necessary controls.
- No real evidence or management approval exists; implementation ratings and ownership are assumptions. All actions and risks remain open at baseline.
- The regulatory crosswalk is indicative and does not provide legal advice or a complete national-law assessment.
- The dashboard uses a local copy of register data. Refresh its source sheets when registers change; the PNG is a static baseline. No historical trend is claimed.
- Future assurance activities would include collecting evidence, verifying control effectiveness, updating risk scores and reporting changes over successive review cycles.

## Author and Project Context

Valery Mitov — cybersecurity and GRC learning portfolio, developed with AI assistance for documentation, workbook preparation and consistency checking. The project is intended for learning and discussion of security assurance methods, not as evidence of professional audit experience.

Feedback is welcome.
