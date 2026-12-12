# EU Regulatory Mapping & Security Assurance – NordPay Solutions

> **Fictional case study.** This document is an educational, indicative crosswalk, not legal advice, a regulatory audit or proof of compliance. No actual evidence has been collected. Regulatory scope decisions are provisional.

| Document information | Details |
|---|---|
| Author | Valery Mitov |
| Version | 1.0 – Draft / unapproved |
| Date | December 2026 |
| Scenario baseline | 12 December 2026 |
| Reference standard | ISO/IEC 27001:2022, including Amd 1:2024 |
| Regulatory references | EU-level instruments; links in Section 7 |

## 1. Executive summary

NordPay Solutions is a fictional EU payment gateway start-up with 45 employees, a Sofia office, remote staff, AWS infrastructure and corporate SaaS. It processes merchant data, cardholder-related transaction metadata and employee data. The assessment covers the platform and supporting corporate IT, not the internal operations of card networks or customer systems. Supplier dependencies remain relevant.

The existing assessment covers 24 of 93 Annex A controls and a high-level review of clauses 4–10. Five controls are rated Implemented, thirteen Partial and six Not implemented; all ratings are scenario assumptions. The portfolio contains 15 risk scenarios, 26 planned corrective actions and 31 expected evidence packages. None of those packages has been validated.

This crosswalk prioritizes incident handling, identity protection, vulnerability management, detection, recovery and supplier assurance. It reuses existing findings rather than creating duplicate remediation tasks. ISO control implementation is not equivalent to regulatory compliance.

## 2. Applicability screening

| Framework | Preliminary status | Rationale and decision gate |
|---|---|---|
| ISO/IEC 27001:2022 [1] | Selected assurance baseline | Voluntary standard chosen for this project; check customer contracts for certification commitments. Full ISMS and control review remain outstanding. |
| GDPR [2] | Applicable in scenario | EU-based processing of employee and other personal data. Establish controller/processor roles per activity, processing purposes, transfers and contractual responsibilities. No overall GDPR compliance conclusion. |
| NIS2 [3], [4] | Undetermined | Confirm Annex I/II entity category, financial size and partner/linked enterprise data, size-independent exceptions or designation, and applicable national implementing law. Forty-five employees alone do not decide scope. A payment gateway is not automatically an Annex I banking entity; identify the actual services. |
| DORA [5] | Conditional | Establish whether NordPay is a payment institution, including an exempted payment institution, another covered financial entity, or an ICT/technical provider. For exempted payment institutions review the simplified ICT framework under Art. 16. ICT supplier obligations and contractual flow-down differ from financial-entity duties; designated critical ICT providers face separate oversight. |
| CRA [6], [7] | Conditional – product scope review | Determine whether NordPay markets software or hardware within CRA scope, such as a merchant plugin or SDK, including qualifying remote processing components. A hosted service is not automatically a product within scope. The scenario does not establish that such products exist. |
| EU Cybersecurity Act (CSA) [8], [9] | Certification relevance to confirm | Art. 56(2) establishes a voluntary certification baseline unless EU or national law requires otherwise. Check scheme scope, applicable legislation and procurement commitments; no universal certification obligation is assumed. The 2025 amendment extends the framework to managed security services. |

**DORA / NIS2 interaction:** DORA Art. 1(2), read with NIS2 Art. 4, provides sector-specific treatment for covered financial entities that are also identified as essential or important under NIS2. Do not duplicate equivalent ICT risk-management and incident reporting obligations; confirm the entity classification and applicable provisions first. GDPR obligations remain separate.

**Change watch:** CRA Art. 14 reporting started on 11 September 2026; its general application date is 11 December 2027, with conformity-assessment-body provisions applying earlier (11 June 2026). The CSA2 and targeted NIS2 amendment legislative proposals published in 2026 are tracked separately from the operative texts [10], [11]. Recheck legislative status before any real engagement.

### Information required to close the scope review (CA-008 / R-014 / REM-008 / EV-008)

| Decision input | Proposed contributor | Expected output |
|---|---|---|
| Payment authorization, exemptions, actual service and funds-flow model | COO / Legal | Licensing and service classification; applicable PSD2/national payment law and DORA regime |
| Annual financials, ownership/group structure, NIS2 sector and designation | COO / Legal | Documented NIS2 scope decision under applicable national legislation |
| Product catalog, distribution model and manufacturer responsibilities | Engineering Lead / Legal | CRA applicability and product reporting assessment |
| Data flows, privacy roles, processor contracts and transfers | DPO / COO | GDPR responsibility and data-processing inventory |
| Customer obligations and certification commitments | COO / Procurement | Contractual control and certification requirements |

The existing REM-008 owner is COO and its planned due date is 30 June 2027. Start the scope review immediately; escalate any confirmed legal duty or reporting exposure rather than waiting for that internal date. Obtain legal review and management acknowledgement. No new tracker IDs or completed decisions are asserted here.

## 3. Indicative control-to-obligation crosswalk

The table links selected security topics to potentially relevant EU requirements. GDPR references apply only as relevant to the specific personal-data processing. NIS2 and DORA references remain conditional on scope (the DORA column uses the general financial-entity regime; adapt for Art. 16 where applicable). Control references show contribution, not a one-to-one equivalence or a complete test of an article. See Section 7 for legislation.

| Mapping ID | Assurance topic | GDPR [2] | NIS2 [3] | DORA [5] | Existing assessment references | Expected validation focus |
|---|---|---|---|---|---|---|
| RM-01 | Governance and risk | Arts. 5(2), 24, 32 | Arts. 20, 21(2)(a) | Arts. 5–6 | CA-001, CA-002, ISMS-05, ISMS-06 | Approved policies, assigned accountability and risk treatment records. |
| RM-02 | Asset inventory and scope | Arts. 30, 32 | Art. 21(2)(i) | Art. 8 | CA-003, ISMS-04 | Inventory reconciliation and documented scope; GDPR processing records require separate coverage. |
| RM-03 | Supplier assurance | Art. 28 (processors), Art. 32 | Art. 21(2)(d), (3) | Arts. 28–30 | CA-005 | Risk-tiered suppliers, contracts and service dependencies; check DORA-specific register, clauses and exit planning if applicable. |
| RM-04 | Incident response and notification | Arts. 33–34 | Arts. 21(2)(b), 23 | Arts. 17–19 | CA-006 | Approved response plan, reporting decision tree and tabletop results. |
| RM-05 | Recovery and continuity | Art. 32(1)(b)–(d) | Art. 21(2)(c) | Arts. 11–12 | CA-007, CA-019 | Business impact analysis, approved recovery objectives and restore tests. |
| RM-06 | Access and authentication | Art. 32 | Art. 21(2)(i), (j) | Art. 9(4)(c), (d) | CA-004, CA-016 | Access approvals, sampled reviews and MFA coverage across systems. |
| RM-07 | Vulnerabilities and change | Art. 32 | Art. 21(2)(e) | Art. 9(4)(e), (f) | CA-018, CA-024 | Scan results, patch exceptions and change approval records. |
| RM-08 | Monitoring and detection | Art. 32 | Art. 21(2)(b), (f) | Art. 10 | CA-020, CA-021 | Central logging, alert ownership, retention and detection tests. |
| RM-09 | Workforce awareness | Arts. 32, 39(1)(b) where DPO duties apply | Arts. 20(2), 21(2)(g) | Art. 13(6) | CA-011 | Training completion, coverage and follow-up. |
| RM-10 | Cryptography and endpoints | Art. 32(1)(a) | Art. 21(2)(h), (i) | Art. 9 | CA-012, CA-015, CA-023 | Encryption, key governance and remote endpoint safeguards. |
| RM-11 | Privacy baseline | Arts. 12–14, 30, 37–39 where applicable | No direct equivalent claimed | No direct equivalent claimed | CA-009 | Privacy records and DPO arrangements; independent validation still needed. |
| RM-12 | Control effectiveness and improvement | Art. 32(1)(d) | Art. 21(2)(f) | Arts. 6, 13, 24–25 | ISMS-09, ISMS-10 | Review records, tests, corrective actions; DORA testing requirements need a separate assessment. |

### 3.1 CRA and CSA: separate, conditional mapping

| Mapping ID | Requirement or assurance question | Related existing controls | Limitation / proposed next step |
|---|---|---|---|
| RM-13 | CRA Art. 13 and Annex I: product cybersecurity and vulnerability handling, if within scope | A.8.8 (CA-018), A.8.32 (CA-024) | Internal scanning and change approvals support assurance but do not establish product conformity. Assess product risk analysis, secure development, vulnerability disclosure, component documentation and support period separately. |
| RM-14 | CRA Art. 14: reporting by in-scope manufacturers | A.5.24 (CA-006), A.8.8 (CA-018) | Extend the response process for product-specific triggers and reporting routes if product scope is confirmed. |
| RM-15 | CSA Art. 56: certification relevance | A.5.31 (CA-008), A.5.19 (CA-005) | Identify relevant schemes and obligations; verify certificates against actual product/service scope. No certificate assumed. |

## 4. Traceability to existing assurance records

The links below are drawn from the existing SoA extract and Evidence Register. Each row represents an existing assessment item, not an additional regulatory finding. A dash means no mapped risk or remediation action in the existing portfolio. Evidence IDs identify planned requests, not received evidence.

| Assessment ID | ISO reference | Risk ID | Action ID | Evidence ID |
|---|---|---|---|---|
| CA-001 | A.5.1 | R-013 | REM-001 | EV-001 |
| CA-002 | A.5.2 | R-013 | REM-002 | EV-002 |
| CA-003 | A.5.9 | R-009 | REM-003 | EV-003 |
| CA-004 | A.5.15 | R-008 | REM-004 | EV-004 |
| CA-005 | A.5.19 | R-005 | REM-005 | EV-005 |
| CA-006 | A.5.24 | R-002 | REM-006 | EV-006 |
| CA-007 | A.5.30 | R-007 | REM-007 | EV-007 |
| CA-008 | A.5.31 | R-014 | REM-008 | EV-008 |
| CA-009 | A.5.34 | — | — | EV-009 |
| CA-011 | A.6.3 | R-006 | REM-009 | EV-011 |
| CA-012 | A.6.7 | R-010 | REM-010 | EV-012 |
| CA-015 | A.8.1 | R-010 | REM-012 | EV-015 |
| CA-016 | A.8.5 | R-001 | REM-013 | EV-016 |
| CA-018 | A.8.8 | R-003 | REM-014 | EV-018 |
| CA-019 | A.8.13 | R-007 | REM-015 | EV-019 |
| CA-020 | A.8.15 | R-004 | REM-016 | EV-020 |
| CA-021 | A.8.16 | R-004 | REM-017 | EV-021 |
| CA-023 | A.8.24 | R-011 | REM-018 | EV-023 |
| CA-024 | A.8.32 | R-012 | REM-019 | EV-024 |
| ISMS-04 | Clause 4 | R-013 | REM-020 | EV-025 |
| ISMS-05 | Clause 5 | R-013 | REM-021 | EV-026 |
| ISMS-06 | Clause 6 | R-013 | REM-022 | EV-027 |
| ISMS-09 | Clause 9 | R-013 | REM-025 | EV-030 |
| ISMS-10 | Clause 10 | R-013 | REM-026 | EV-031 |

**Example:** RM-06 maps authentication risk to CA-016 / A.8.5, R-001, REM-013 and EV-016. The scenario assumes MFA is limited to administrators; R-001 is Critical (20/25). The IT Manager is the proposed action owner and 31 January 2027 is the internal target. Validation requires MFA configuration and coverage evidence across the relevant identity systems, including documented exceptions. This supports a regulatory security review; it does not prove that the full GDPR, NIS2 or DORA requirements are met.

## 5. Incident reporting – decision aid

These are selected general reporting rules, not a substitute for incident classification, applicable national rules, sector-specific exceptions or current regulatory guidance. Clocks start at different events. The response owner should record awareness time, classification time, applicable obligations, recipient, submissions and rationale for decisions.

| Framework | Trigger / reporting party | Initial and follow-up timing (general rule) |
|---|---|---|
| GDPR Arts. 33–34 | Personal data breach; controller notifies authority unless risk to individuals is unlikely; processor informs controller promptly | Controller: without undue delay, within 72 hours of awareness where feasible. High-risk breaches generally also require prompt communication to affected individuals, subject to Art. 34 exceptions. |
| NIS2 Art. 23(4) | Significant incident at an in-scope entity | Early warning within 24h; notification within 72h of awareness; final report within one month of the incident notification. Exceptions and ongoing-incident rules apply. |
| DORA Art. 19 and Delegated Regulation (EU) 2025/301 Art. 5 [12] | Major ICT-related incident at an in-scope financial entity | General initial deadline: 4h from major classification and no more than 24h after awareness, subject to specified exceptions (including later classification). Intermediate: 72h after initial notice; final: one month after latest intermediate report. |
| CRA Art. 14 | In-scope manufacturer aware of actively exploited vulnerability or severe product-security incident | Early warning within 24h and subsequent notification within 72h of awareness; final deadlines differ by trigger. Verify the product-specific process. |

**Operational implication:** REM-006 should incorporate a classification and notification decision tree, escalation contacts, fallback reporting arrangements and a tabletop exercise. EV-006 should include evidence that the appropriate workflow is understood and tested. If an obligation applies before the planned remediation date, escalate and accelerate. GDPR and other applicable reporting duties may coexist.

## 6. Assurance follow-up and limitations

| Existing action | Proposed owner | Internal target | Regulatory assurance focus |
|---|---|---|---|
| REM-008 | COO | 2027-06-30 | Scope and legal register; initiate now. |
| REM-006 | CTO | 2027-03-31 | Incident classification and notification workflow. |
| REM-013 | IT Manager | 2027-01-31 | MFA coverage and exceptions. |
| REM-014 | Cloud Lead | 2027-02-28 | Vulnerability scanning and patch governance. |
| REM-016 | Cloud Lead | 2027-03-31 | Logging and retention safeguards. |
| REM-017 | CTO | 2027-03-31 | Detection and alert handling. |
| REM-005 | COO | 2027-06-30 | Supplier due diligence and applicable contract clauses. |
| REM-015 | DevOps Lead | 2027-03-31 | Restore testing and recovery evidence. |
| REM-007 | CTO | 2027-09-30 | Continuity objectives and recovery exercise. |

All listed actions are Open at baseline. Dates above are internal planning targets, not statutory deadlines. Assurance follow-up should verify the scope decision, request the evidence, review its completeness and effectiveness, and validate closure using the existing tracker. Reassess risk after implementation and obtain the appropriate risk-owner decision. If an additional legal requirement is confirmed, create a new finding or action through change control rather than treating an existing ISO control as sufficient.

### Limitations and review gates

- This is a selected EU-level cybersecurity crosswalk. Bulgarian transposition, competent authorities, national payment licensing requirements, sector-specific technical standards and customer contracts have not been comprehensively assessed.
- DORA-specific ICT registers, resilience testing, reporting classifications and contractual clauses require dedicated review if applicable. CRA product conformity and CSA scheme obligations are not assessed. The GDPR review is limited to security-related topics, not a full data protection review.
- The 69 unassessed Annex A controls have no applicability or compliance conclusion. Additional controls may be necessary. No percentage of regulatory compliance is calculated.
- PSD2/payment licensing and PCI DSS scope remain open questions; PCI DSS is an industry standard, not EU legislation. No card-data environment or regulatory authorization is assumed.
- Proposed owners, scope judgements and dates are fictional. No legal opinion, management approval, actual audit or certification is represented.
- Revisit this document when the business model, processing, products, legislation, suppliers or risk assessment changes.

## 7. References and source documents

### Official sources

1. [ISO/IEC 27001:2022 – ISO](https://www.iso.org/standard/27001); [Amendment 1:2024](https://www.iso.org/standard/88435.html).
2. [Regulation (EU) 2016/679 – GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng).
3. [Directive (EU) 2022/2555 – NIS2](https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng).
4. [Commission Recommendation 2003/361/EC – SME definition](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32003H0361).
5. [Regulation (EU) 2022/2554 – DORA](https://eur-lex.europa.eu/eli/reg/2022/2554/oj/eng). Applies from 17 January 2025 (Art. 64).
6. [Regulation (EU) 2024/2847 – CRA](https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng).
7. [European Commission – CRA reporting obligations](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting).
8. [Regulation (EU) 2019/881 – Cybersecurity Act](https://eur-lex.europa.eu/eli/reg/2019/881/oj/eng).
9. [Regulation (EU) 2025/37 – CSA amendment on managed security services](https://eur-lex.europa.eu/eli/reg/2025/37/oj/eng).
10. [COM(2026) 11 – Cybersecurity Act 2 proposal / legislative history](https://eur-lex.europa.eu/legal-content/EN/HIS/?uri=celex%3A52026PC0011).
11. [COM(2026) 13 – NIS2 amendment proposal / procedure](https://eur-lex.europa.eu/procedure/EN/2026_12).
12. [Commission Delegated Regulation (EU) 2025/301 – DORA incident reporting deadlines](https://eur-lex.europa.eu/eli/reg_del/2025/301/oj/eng).

### Project documents

- [ISO 27001 Gap Assessment v2.0](./iso27001-gap-assessment.md)
- [Risk Register](./risk-register.xlsx)
- [Remediation Tracker](./remediation-tracker.xlsx)
- [Audit Evidence Register](./audit-evidence-register.xlsx)
- [Illustrative Statement of Applicability](./statement-of-applicability.xlsx)

---
*Prepared as an independent security assurance learning project. All company-specific information is simulated.*
