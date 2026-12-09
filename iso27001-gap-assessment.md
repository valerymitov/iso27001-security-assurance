# ISO/IEC 27001:2022 Gap Assessment – NordPay Solutions (Fictional Case Study)

> **Disclaimer:** NordPay Solutions is a fictional company created for educational and portfolio purposes. All facts, findings and scores are invented. This is a simplified example, not a certification audit.

| | |
|---|---|
| **Author** | Valery Mitov |
| **Standard** | ISO/IEC 27001:2022 (Annex A, 93 controls) |
| **Assessment type** | Desk-based gap assessment (documents + interviews, simulated) |
| **Date** | December 2026 |
| **Version** | 1.0 |

---

## 1. Company Profile (Fictional)

| Item | Description |
|---|---|
| **Company** | NordPay Solutions, a payment-processing start-up |
| **Employees** | 45 (30 in Sofia office, 15 working remotely) |
| **Services** | Online payment gateway for small e-commerce merchants in the EU |
| **IT environment** | Cloud-hosted (AWS), Microsoft 365, GitHub, Jira, laptops (Windows/macOS) |
| **Data processed** | Merchant data, cardholder-related transaction metadata, employee data |
| **Drivers for ISO 27001** | Enterprise customers ask for certification; NIS2 and GDPR pressure; investor due diligence |
| **Current state** | No formal ISMS. Some good technical practices exist, but they are not documented or consistently applied |

## 2. Scope of the Assessment

**In scope:** the payment gateway platform, supporting AWS infrastructure, corporate IT, the Sofia office and remote work.
**Out of scope:** third-party card networks and customer-side systems.

## 3. Methodology

1. Reviewed the ISMS requirements of clauses 4 to 10.
2. Selected **24 representative Annex A controls** across the four themes (Organizational, People, Physical, Technological). A full assessment would cover all 93.
3. Rated each control using the scale below.
4. Assigned priority based on likelihood and impact on the business (High / Medium / Low).
5. Produced a remediation roadmap.

**Rating scale**

| Status | Meaning |
|---|---|
| ✅ Implemented | Control is in place, documented and works as intended |
| 🟡 Partial | Control exists but is informal, incomplete or inconsistently applied |
| 🔴 Not implemented | No control, or no evidence of one |

## 4. Executive Summary

Out of **24 controls reviewed**:

| Status | Count | Share |
|---|---|---|
| ✅ Implemented | 5 | 21% |
| 🟡 Partial | 13 | 54% |
| 🔴 Not implemented | 6 | 25% |

**Overall assessment:** NordPay has a solid technical base (network security, anti-malware, background checks), but its security depends on individuals rather than on a managed system. The main gaps are **governance and process**: no risk-based incident response, no supplier security management, no tested continuity plan, no security awareness programme, and no vulnerability or monitoring process.

**Readiness for certification:** not ready. Estimated time to reach audit readiness: **9 to 12 months** with a dedicated owner.

### Top 5 Risks

| # | Risk | Related controls | Priority |
|---|---|---|---|
| 1 | A security incident is handled ad hoc, which delays containment and breaches notification duties (GDPR 72 hours, NIS2 early warning) | 5.24 | High |
| 2 | Known vulnerabilities in the AWS environment stay unpatched because there is no scanning or patch process | 8.8 | High |
| 3 | Attackers go unnoticed because logs are not centrally reviewed or monitored | 8.15, 8.16 | High |
| 4 | A supplier or cloud provider failure exposes customer data with no contractual security requirements in place | 5.19 | High |
| 5 | Employees fall for phishing because no regular training exists | 6.3 | High |

## 5. ISMS Requirements (Clauses 4–10)

| Clause | Requirement | Status | Finding |
|---|---|---|---|
| 4 | Context of the organization, interested parties, ISMS scope | 🔴 | Scope and interested parties are not defined or documented |
| 5 | Leadership, policy, roles | 🟡 | Management supports security verbally, but no signed security policy exists |
| 6 | Risk assessment and treatment, objectives | 🔴 | No risk methodology, no risk register, no Statement of Applicability (SoA) |
| 7 | Resources, competence, awareness, documented information | 🟡 | Knowledge sits with two engineers; no document control |
| 8 | Operational planning and control | 🟡 | Processes exist informally; not controlled or measured |
| 9 | Monitoring, internal audit, management review | 🔴 | No internal audit, no KPIs, no management review |
| 10 | Nonconformity and continual improvement | 🔴 | No corrective action process |

## 6. Annex A Control Assessment

### Theme A.5 – Organizational Controls

| ID | Control | Status | Finding | Recommendation | Priority |
|---|---|---|---|---|---|
| 5.1 | Policies for information security | 🟡 | A short IT usage rule exists in the employee handbook; there is no approved top-level policy | Write, approve and publish an Information Security Policy and topic-specific policies | Medium |
| 5.2 | Information security roles and responsibilities | 🟡 | The CTO acts as the de facto security lead, but responsibilities are not formally assigned | Appoint an Information Security Manager; define a RACI | Medium |
| 5.9 | Inventory of information and associated assets | 🟡 | Laptops are listed in a spreadsheet; cloud assets and data assets are not | Build a full asset inventory with owners and classification | Medium |
| 5.15 | Access control | 🟡 | Access is granted on request without an approval workflow; no periodic review | Introduce role-based access, an approval process and quarterly access reviews | High |
| 5.19 | Information security in supplier relationships | 🔴 | No supplier list, no security clauses in contracts | Create a supplier register, classify suppliers by risk, add security requirements to contracts | High |
| 5.24 | Incident management planning and preparation | 🔴 | No incident response plan, no defined roles, no reporting channel | Write an incident response procedure, set severity levels, run a tabletop exercise | High |
| 5.30 | ICT readiness for business continuity | 🔴 | No business impact analysis; recovery times are unknown | Perform a BIA; define RTO and RPO for the payment platform; write a continuity plan | High |
| 5.31 | Legal, statutory, regulatory and contractual requirements | 🟡 | GDPR is understood by the DPO, but NIS2 applicability has not been assessed | Build a legal register; assess NIS2 and PSD2 obligations | Medium |
| 5.34 | Privacy and protection of PII | ✅ | DPO appointed, records of processing exist, privacy notice published | Keep current; align with the ISMS | Low |

### Theme A.6 – People Controls

| ID | Control | Status | Finding | Recommendation | Priority |
|---|---|---|---|---|---|
| 6.1 | Screening | ✅ | Background and reference checks are done for all new hires | Document the process formally | Low |
| 6.3 | Information security awareness, education and training | 🔴 | No onboarding security training, no phishing exercises | Launch annual training plus quarterly phishing simulations | High |
| 6.7 | Remote working | 🟡 | 15 staff work remotely; no remote working policy; VPN is optional | Publish a remote working policy; enforce VPN or zero-trust access; require disk encryption | Medium |

### Theme A.7 – Physical Controls

| ID | Control | Status | Finding | Recommendation | Priority |
|---|---|---|---|---|---|
| 7.2 | Physical entry | ✅ | Badge access, reception and visitor log in place | Review badge permissions twice a year | Low |
| 7.7 | Clear desk and clear screen | 🟡 | Screen lock is enforced on laptops, but no clear desk rule exists | Add a clear desk and screen rule to the policy; spot checks | Low |

### Theme A.8 – Technological Controls

| ID | Control | Status | Finding | Recommendation | Priority |
|---|---|---|---|---|---|
| 8.1 | User endpoint devices | 🟡 | Company laptops are managed, but personal phones access email without controls | Introduce MDM or a BYOD policy; enforce encryption and screen lock | Medium |
| 8.5 | Secure authentication | 🟡 | MFA is enabled for administrators only | Enforce MFA for all users, starting with email, AWS and GitHub | High |
| 8.7 | Protection against malware | ✅ | EDR deployed on all company laptops and centrally managed | Extend reporting to monthly management metrics | Low |
| 8.8 | Management of technical vulnerabilities | 🔴 | No vulnerability scanning and no patch SLA | Enable automated scanning; define patch timelines (e.g. critical in 7 days) | High |
| 8.13 | Information backup | 🟡 | Daily database backups exist, but restores have never been tested | Test restores quarterly; document the results | High |
| 8.15 | Logging | 🟡 | Logs are generated in AWS but are not centralized or protected from tampering | Centralize logs; restrict write and delete access; define retention | High |
| 8.16 | Monitoring activities | 🔴 | No one reviews alerts; no use cases defined | Define alert rules; consider a managed SOC or SIEM; assign alert owners | High |
| 8.20 | Networks security | ✅ | Segmented VPCs, firewalls and security groups are documented | Review rules every six months | Low |
| 8.24 | Use of cryptography | 🟡 | Encryption in transit is used; key management is manual and undocumented | Write a cryptography policy; use managed key services with rotation | Medium |
| 8.32 | Change management | 🟡 | Code reviews are done in GitHub, but infrastructure changes are not tracked | Introduce a formal change process for production, with approvals and rollback plans | Medium |

## 7. Remediation Roadmap

### Phase 1 – First 90 days (foundation and quick wins)
- Appoint an Information Security Manager and get management commitment (clauses 5.1–5.3).
- Define ISMS scope and interested parties (clause 4).
- Run a formal risk assessment and create the risk register and Statement of Applicability (clause 6).
- Enforce MFA for all users (8.5).
- Start vulnerability scanning (8.8).
- Write an incident response plan and run the first tabletop exercise (5.24).

### Phase 2 – Months 4 to 6 (core processes)
- Approve the information security policy set (5.1) and the remote working policy (6.7).
- Launch security awareness training (6.3).
- Build the asset inventory (5.9) and the supplier register (5.19).
- Centralize logging and set up monitoring (8.15, 8.16).
- Perform a business impact analysis and write a continuity plan (5.30).

### Phase 3 – Months 7 to 12 (verification and certification)
- Test backups and the continuity plan (8.13, 5.30).
- Run an internal audit (clause 9.2) and a management review (9.3).
- Fix nonconformities (clause 10).
- Perform a Stage 1 and Stage 2 certification audit with an accredited body.

## 8. Mapping to Other Regulations (Indicative)

| Gap area | ISO 27001 control | GDPR | NIS2 (Art. 21) |
|---|---|---|---|
| Incident handling | 5.24 | Art. 33 (72-hour breach notification) | Incident handling and reporting |
| Supplier security | 5.19 | Art. 28 (processors) | Supply chain security |
| Business continuity | 5.30, 8.13 | Art. 32 (availability and resilience) | Business continuity and crisis management |
| Authentication | 8.5 | Art. 32 (security of processing) | Multi-factor authentication |
| Vulnerability management | 8.8 | Art. 32 | Vulnerability handling |
| Awareness training | 6.3 | Art. 39 (DPO tasks include training) | Cyber hygiene and training |

## 9. Next Steps and Limitations

- This assessment covers 24 of 93 controls. A real engagement would assess all of them, with evidence such as screenshots, configuration exports and interview records.
- Ratings are based on simulated interviews and documents.
- Annex A control numbers follow the 2022 edition of ISO/IEC 27001. Check the current standard text before using this in a real engagement.

## 10. References

- ISO/IEC 27001:2022, *Information security management systems – Requirements*
- ISO/IEC 27002:2022, *Information security controls*
- Regulation (EU) 2016/679 (GDPR)
- Directive (EU) 2022/2555 (NIS2)

---

*Created as a learning project. Feedback is welcome.*
