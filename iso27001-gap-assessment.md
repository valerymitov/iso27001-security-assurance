# ISO/IEC 27001:2022 Gap Assessment – NordPay Solutions (Fictional Case Study)

> **Disclaimer:** NordPay Solutions is a fictional company created for educational and portfolio purposes. All facts, findings and scores are invented. This is a simplified example, not a certification audit.

| | |
|---|---|
| **Author** | Valery Mitov |
| **Standard** | ISO/IEC 27001:2022, including Amd 1:2024 (selected Annex A controls) |
| **Assessment type** | Desk-based gap assessment (documents + interviews, simulated) |
| **Date** | December 2026 |
| **Version** | 2.0 |

---

## 1. Company Profile (Fictional)

| Item | Description |
|---|---|
| **Company** | NordPay Solutions, a payment-processing start-up |
| **Employees** | 45 (30 in Sofia office, 15 working remotely) |
| **Services** | Online payment gateway for small e-commerce merchants in the EU |
| **IT environment** | Cloud-hosted (AWS), Microsoft 365, GitHub, Jira, laptops (Windows/macOS) |
| **Data processed** | Merchant data, cardholder-related transaction metadata, employee data |
| **Drivers for ISO 27001** | Enterprise customers ask for certification; GDPR obligations and potential NIS2/DORA applicability; investor due diligence |
| **Current state** | No formal ISMS. Some good technical practices exist, but they are not documented or consistently applied |

## 2. Scope of the Assessment

**In scope:** the payment gateway platform, supporting AWS infrastructure, corporate IT, the Sofia office and remote work.
**Out of scope:** internal operations of third-party card networks and customer-side systems. Supplier dependencies and interfaces remain relevant to the risk assessment.

**Scope note:** This is the scope of the simulated review, not an approved ISMS scope. The regulatory status of NordPay and its card-data handling model are not established.

## 3. Methodology

1. Performed an illustrative, high-level review of ISMS clauses 4–10.
2. Selected 24 of the 93 Annex A controls based on the assumed payment-platform exposure, cloud dependencies, workforce and governance gaps. The other 69 are not assessed; no conclusion on their applicability is made.
3. Recorded simulated current-state observations and assigned provisional implementation ratings.
4. Identified gaps, proposed actions, expected validation evidence and risk-informed remediation priorities.
5. Developed a phased roadmap. A real review would request evidence, examine its coverage and recency, test implementation where appropriate, and validate findings with control owners.

**Rating scale**

| Status | Meaning in this case study |
|---|---|
| ✅ Implemented | Scenario describes a control as operating across the assumed relevant scope; effectiveness remains unverified |
| 🟡 Partial | Scenario describes an incomplete, informal or inconsistently applied control |
| 🔴 Not implemented | Scenario explicitly assumes the control or required process is absent |
| Not assessed / insufficient evidence | No supported conclusion can be drawn; excluded from implementation-status percentages |

**Priority criteria**

| Priority | Decision rule |
|---|---|
| High | Material exposure to unauthorized access, data compromise, disruption of critical payment services or significant notification/contractual failures; accelerate remediation |
| Medium | Material process or control weakness with less immediate exposure or compensating measures; schedule remediation |
| Low | Limited incremental exposure or maintenance/improvement of an existing control |

Priorities are qualitative professional-judgment examples, not calculated risk scores. A separate risk assessment would define likelihood, impact, treatment and acceptance criteria. All evidence entries below are requests for validation, not collected artifacts. Each control has a stable assessment ID (CA-); each clause has an ISMS review ID (ISMS-). A finding or action tracker can reference these IDs. Implemented ratings represent scenario assumptions, not independent assurance conclusions.

## 4. Executive Summary

Out of **24 controls reviewed**:

| Status | Count | Share |
|---|---|---|
| ✅ Implemented | 5 | 20.8% |
| 🟡 Partial | 13 | 54.2% |
| 🔴 Not implemented | 6 | 25.0% |

**Coverage:** 24/93 Annex A controls (25.8%); 19 of the 24 selected controls have a partial or absent implementation rating. These are sample metrics, not a certification readiness score.

**Overall assessment:** NordPay has a solid technical base (network security, anti-malware, background checks), but its security depends on individuals rather than on a managed system. The main gaps are **governance and process**: no risk-based incident response, no supplier security management, no tested continuity plan, no security awareness programme, and no vulnerability or monitoring process.

**Readiness for certification:** not ready. Illustrative planning assumption: **9 to 12 months**, subject to resources, risk treatment, implementation evidence and internal review. No audit outcome is predicted.

### Top 5 Risks

| # | Risk | Related controls | Priority |
|---|---|---|---|
| 1 | A security incident is handled ad hoc, which delays containment and may cause missed applicable notification deadlines | 5.24 | High |
| 2 | Known vulnerabilities in the AWS environment stay unpatched because there is no scanning or patch process | 8.8 | High |
| 3 | Attackers go unnoticed because logs are not centrally reviewed or monitored | 8.15, 8.16 | High |
| 4 | A supplier or cloud provider failure exposes customer data with no contractual security requirements in place | 5.19 | High |
| 5 | Employees fall for phishing because no regular training exists | 6.3 | High |

## 5. ISMS Requirements (Clauses 4–10)

| Review ID | Clause | Requirement | Status | Finding |
|---|---|---|---|---|
| ISMS-04 | 4 | Context of the organization, interested parties, ISMS scope | 🔴 | Scope and interested parties are not formally documented; relevance of climate change and related interested-party requirements has not been evaluated |
| ISMS-05 | 5 | Leadership, policy, roles | 🟡 | Management supports security verbally, but no signed security policy exists |
| ISMS-06 | 6 | Risk assessment and treatment, objectives | 🔴 | No risk methodology, no risk register, no Statement of Applicability (SoA) |
| ISMS-07 | 7 | Resources, competence, awareness, documented information | 🟡 | Knowledge sits with two engineers; no document control |
| ISMS-08 | 8 | Operational planning and control | 🟡 | Processes exist informally; not controlled or measured |
| ISMS-09 | 9 | Monitoring, internal audit, management review | 🔴 | No internal audit, no KPIs, no management review |
| ISMS-10 | 10 | Nonconformity and continual improvement | 🔴 | No corrective action process |

## 6. Annex A Control Assessment

### Theme A.5 – Organizational Controls

| Assessment ID | Annex A | Control | Status | Finding | Recommendation | Priority | Expected validation evidence |
|---|---|---|---|---|---|---|---|
| CA-001 | A.5.1 | Policies for information security | 🟡 | A short IT usage rule exists in the employee handbook; there is no approved top-level policy | Write, approve and publish an Information Security Policy and topic-specific policies | Medium | Approved policy, version history and communication record |
| CA-002 | A.5.2 | Information security roles and responsibilities | 🟡 | The CTO acts as the de facto security lead, but responsibilities are not formally assigned | Appoint an Information Security Manager; define a RACI | Medium | Role descriptions, approved RACI and assignment record |
| CA-003 | A.5.9 | Inventory of information and associated assets | 🟡 | Laptops are listed in a spreadsheet; cloud assets and data assets are not | Build a full asset inventory with owners and classification | Medium | Asset register and sample reconciliation to AWS inventory |
| CA-004 | A.5.15 | Access control | 🟡 | Access is granted on request without an approval workflow; no periodic review | Introduce role-based access, an approval process and quarterly access reviews | High | Access approval tickets and access-review records |
| CA-005 | A.5.19 | Information security in supplier relationships | 🔴 | No supplier list, no security clauses in contracts | Create a supplier register, classify suppliers by risk, add security requirements to contracts | High | Supplier register, risk reviews and sample contract clauses |
| CA-006 | A.5.24 | Incident management planning and preparation | 🔴 | No incident response plan, no defined roles, no reporting channel | Write an incident response procedure, set severity levels, run a tabletop exercise | High | Incident response plan, escalation contacts and exercise report |
| CA-007 | A.5.30 | ICT readiness for business continuity | 🔴 | No business impact analysis; recovery times are unknown | Perform a BIA; define RTO and RPO for the payment platform; write a continuity plan | High | BIA, approved RTO/RPO and recovery exercise results |
| CA-008 | A.5.31 | Legal, statutory, regulatory and contractual requirements | 🟡 | GDPR is understood by the DPO, but NIS2 and DORA applicability has not been assessed | Build a legal register; assess GDPR, NIS2, DORA and PSD2 applicability | Medium | Legal register and documented applicability analysis |
| CA-009 | A.5.34 | Privacy and protection of PII | ✅ | DPO appointed, records of processing exist, privacy notice published | Keep current; align with the ISMS | Low | Privacy notice, processing records and sample privacy review |

### Theme A.6 – People Controls

| Assessment ID | Annex A | Control | Status | Finding | Recommendation | Priority | Expected validation evidence |
|---|---|---|---|---|---|---|---|
| CA-010 | A.6.1 | Screening | ✅ | Background and reference checks are done for all new hires | Retain screening records and periodically validate coverage | Low | Redacted screening procedure and sampled completion records |
| CA-011 | A.6.3 | Information security awareness, education and training | 🔴 | No onboarding security training, no phishing exercises | Launch annual training plus quarterly phishing simulations | High | Training content, completion report and phishing exercise records |
| CA-012 | A.6.7 | Remote working | 🟡 | 15 staff work remotely; no remote working policy; VPN is optional | Publish a remote working policy; enforce VPN or zero-trust access; require disk encryption | Medium | Remote access policy, device settings and access logs |

### Theme A.7 – Physical Controls

| Assessment ID | Annex A | Control | Status | Finding | Recommendation | Priority | Expected validation evidence |
|---|---|---|---|---|---|---|---|
| CA-013 | A.7.2 | Physical entry | ✅ | Badge access, reception and visitor log in place | Review badge permissions twice a year | Low | Badge access list and visitor records (redacted) |
| CA-014 | A.7.7 | Clear desk and clear screen | 🟡 | Screen lock is enforced on laptops, but no clear desk rule exists | Add a clear desk and screen rule to the policy; spot checks | Low | Clear desk policy, lock configuration and inspection records |

### Theme A.8 – Technological Controls

| Assessment ID | Annex A | Control | Status | Finding | Recommendation | Priority | Expected validation evidence |
|---|---|---|---|---|---|---|---|
| CA-015 | A.8.1 | User endpoint devices | 🟡 | Company laptops are managed, but personal phones access email without controls | Introduce MDM or a BYOD policy; enforce encryption and screen lock | Medium | Device inventory, MDM policy and compliance export |
| CA-016 | A.8.5 | Secure authentication | 🟡 | MFA is enabled for administrators only | Enforce MFA for all users, starting with email, AWS and GitHub | High | Identity configuration and MFA coverage export |
| CA-017 | A.8.7 | Protection against malware | ✅ | EDR deployed on all company laptops and centrally managed | Extend reporting to monthly management metrics | Low | EDR coverage and alert management reports |
| CA-018 | A.8.8 | Management of technical vulnerabilities | 🔴 | No vulnerability scanning and no patch SLA | Enable automated scanning; define patch timelines (e.g. critical in 7 days) | High | Scan reports, patch tickets and SLA performance |
| CA-019 | A.8.13 | Information backup | 🟡 | Daily database backups exist, but restores have never been tested | Test restores quarterly; document the results | High | Backup job records and timed restore test report |
| CA-020 | A.8.15 | Logging | 🟡 | Logs are generated in AWS but are not centralized or protected from tampering | Centralize logs; restrict write and delete access; define retention | High | Log configuration, retention and access settings |
| CA-021 | A.8.16 | Monitoring activities | 🔴 | No one reviews alerts; no use cases defined | Define alert rules; consider a managed SOC or SIEM; assign alert owners | High | Alert rules, triage tickets and response records |
| CA-022 | A.8.20 | Network security | ✅ | Segmented VPCs, firewalls and security groups are documented | Review rules every six months | Low | Network diagram, firewall rules and review records |
| CA-023 | A.8.24 | Use of cryptography | 🟡 | Encryption in transit is used; key management is manual and undocumented | Write a cryptography policy; use managed key services with rotation | Medium | Key inventory, cryptography policy and rotation records |
| CA-024 | A.8.32 | Change management | 🟡 | Code reviews are done in GitHub, but infrastructure changes are not tracked | Introduce a formal change process for production, with approvals and rollback plans | Medium | Sample production change approvals, tests and rollback records |

## 7. Remediation Roadmap

### Phase 1 – First 90 days (foundation and quick wins)
- Appoint an Information Security Manager and get management commitment (clauses 5.1–5.3).
- Define ISMS scope and interested parties (clause 4).
- Run a formal risk assessment and create the risk register and Statement of Applicability (clause 6).
- Enforce MFA for all users (8.5).
- Start vulnerability scanning (8.8).
- Test a critical database restore and record recovery performance (8.13).
- Start access reviews and prioritize high-risk suppliers (5.15, 5.19).
- Write an incident response plan and run the first tabletop exercise (5.24).

### Phase 2 – Months 4 to 6 (core processes)
- Approve the information security policy set (5.1) and the remote working policy (6.7).
- Launch security awareness training (6.3).
- Build the asset inventory (5.9) and the supplier register (5.19).
- Centralize logging and set up monitoring (8.15, 8.16).
- Perform a business impact analysis and write a continuity plan (5.30).

### Phase 3 – Months 7 to 12 (verification and certification)
- Repeat restore tests and exercise the continuity plan (8.13, 5.30).
- Run an internal audit (clause 9.2) and a management review (9.3).
- Fix nonconformities (clause 10).
- Complete the full risk-based control review and SoA; verify readiness before scheduling Stage 1 and Stage 2 audits with an accredited certification body.

## 8. Mapping to Other Regulations (Indicative)

| Gap area | ISO 27001 control | GDPR | NIS2 (Art. 21) |
|---|---|---|---|
| Incident handling | 5.24 | Art. 33 (notification where required) | Incident handling; reporting under Art. 23 |
| Supplier security | 5.19 | Art. 28 (processors) | Supply chain security |
| Business continuity | 5.30, 8.13 | Art. 32 (availability and resilience) | Business continuity and crisis management |
| Authentication | 8.5 | Art. 32 (security of processing) | Multi-factor authentication |
| Vulnerability management | 8.8 | Art. 32 | Vulnerability handling |
| Awareness training | 6.3 | Art. 39 (DPO tasks include training) | Cyber hygiene and training |

**Applicability note:** GDPR Article 33 notification is required for qualifying personal data breaches, with a 72-hour deadline where feasible. NIS2 applicability is unconfirmed. DORA Article 2 includes payment institutions; the fictional company's authorization status and activities require clarification before concluding direct applicability. DORA Article 1(2) addresses its relationship to NIS2 for relevant financial entities. The mapping is indicative, not a legal determination.

## 9. Next Steps and Limitations

- This assessment covers 24 of 93 Annex A controls. A full ISMS review would determine necessary controls through risk treatment, compare them against all 93 Annex A controls, document applicability and justification in the SoA, and validate relevant controls with evidence.
- Ratings are based on fictional scenario assumptions. No actual interviews, documents, screenshots or configuration exports were reviewed. Expected evidence is not proof of implementation.
- Annex A control numbers follow the 2022 edition of ISO/IEC 27001. Check the current standard text before using this in a real engagement.

## 10. References

- ISO/IEC 27001:2022, *Information security management systems – Requirements*
- ISO/IEC 27002:2022, *Information security controls*
- Regulation (EU) 2016/679 (GDPR)
- Directive (EU) 2022/2555 (NIS2): https://eur-lex.europa.eu/eli/dir/2022/2555/oj
- Regulation (EU) 2022/2554 (DORA): https://eur-lex.europa.eu/eli/reg/2022/2554/oj
- ISO/IEC 27001:2022/Amd 1:2024 (Climate action changes): https://www.iso.org/standard/88435.html

---

*Created as a learning project. Feedback is welcome.*
