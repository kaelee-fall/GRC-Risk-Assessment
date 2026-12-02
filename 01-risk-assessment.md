# Risk Assessment: Northwind Cloud Analytics, Inc.

**Prepared:** December 2026 | **Version:** 1.0 | **Status:** Draft for leadership review

## 1. Scope

- **In scope:** Production AWS environment, corporate laptops, SaaS tools (email, identity provider, ticketing, source control), customer data stored and processed in the platform, key third-party vendors.
- **Out of scope:** Physical office security (fully remote company), personal devices.
- **Assets of highest value:** Customer analytics data, production infrastructure, source code, employee identities and credentials.

## 2. Method

Each risk is scored with a **5x5 matrix**: Likelihood (1-5) x Impact (1-5) = Score (1-25).

| Score | Rating | Expected response |
|---|---|---|
| 1-5 | Low | Accept or monitor |
| 6-11 | Medium | Plan treatment within 6-12 months |
| 12-19 | High | Treat within 90 days |
| 20-25 | Critical | Treat immediately, escalate to leadership |

**Likelihood:** 1 = rare, 3 = possible within a year, 5 = expected/frequent.
**Impact:** 1 = negligible, 3 = moderate (customer-visible disruption), 5 = severe (major data breach, loss of customers, regulatory exposure).

Scores are based on assumed conditions for this fictional company and are meant to demonstrate the method.

## 3. Risk Register

| ID | Risk | Asset | L | I | Score | Rating | Treatment | Framework ref | Owner |
|---|---|---|---|---|---|---|---|---|---|
| R1 | Phishing leads to employee credential compromise | Identities, email | 4 | 4 | 16 | High | Enforce phishing-resistant MFA, security awareness training, email filtering | PR.AA, PR.AT / CC6.1 | IT Lead |
| R2 | Excessive or stale access (e.g., ex-employee accounts left active) | Identities, production | 4 | 3 | 12 | High | Automated offboarding, quarterly access reviews, least privilege | PR.AA / CC6.2, CC6.3 | IT Lead |
| R3 | Misconfigured cloud storage exposes customer data | Customer data (AWS) | 3 | 5 | 15 | High | Block public access by default, config monitoring, peer review of infrastructure changes | PR.DS, PR.PS / CC6.1, CC8.1 | Eng Manager |
| R4 | Unpatched vulnerabilities in production systems | Production infrastructure | 3 | 4 | 12 | High | Vulnerability scanning, patch SLAs (critical within 7 days), tracked remediation | ID.RA, PR.PS / CC7.1 | Eng Manager |
| R5 | Ransomware on corporate endpoints | Laptops, SaaS data | 2 | 5 | 10 | Medium | Endpoint protection (EDR), backups, least privilege, patching | PR.PS, DE.CM / CC6.8 | IT Lead |
| R6 | Third-party vendor or subprocessor breach | Customer data, vendors | 3 | 4 | 12 | High | Vendor risk reviews, security questionnaires, contract clauses, vendor inventory | GV.SC / CC9.2 | Compliance Lead |
| R7 | Insufficient logging delays breach detection | All systems | 3 | 4 | 12 | High | Centralize logs, enable CloudTrail, alerting on critical events, retain 12 months | DE.CM, DE.AE / CC7.2 | Eng Manager |
| R8 | Lost or stolen unencrypted laptop | Laptops, local data | 3 | 3 | 9 | Medium | Enforce full-disk encryption, MDM, remote wipe | PR.DS / CC6.7 | IT Lead |
| R9 | Backups fail or cannot be restored | Customer data, production | 2 | 5 | 10 | Medium | Automated backups, quarterly restore tests, documented recovery process | PR.IR, RC.RP / A1.2, A1.3 | Eng Manager |
| R10 | Insider misuse of customer data | Customer data | 2 | 4 | 8 | Medium | Role-based access, audit logging, background checks, confidentiality agreements | PR.AA, DE.CM / CC6.3 | Compliance Lead |

## 4. Heat Map (count of risks)

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 | | | | | |
| 4 | | | R2 | R1 | |
| 3 | | | R8 | R4, R6, R7 | R3 |
| 2 | | | | R10 | R5, R9 |
| 1 | | | | | |

## 5. Prioritized Recommendations

1. **Days 1-30:** Enforce MFA for all users, disable stale accounts, turn on S3 Block Public Access account-wide (R1, R2, R3).
2. **Days 31-60:** Centralize logging and alerting, start vulnerability scanning with patch SLAs (R4, R7).
3. **Days 61-90:** Launch quarterly access reviews, begin vendor risk reviews, and run an incident response tabletop exercise (R2, R6).
4. **Ongoing:** Test backup restores quarterly, review this register every six months.

## 6. Residual Risk

After the actions above, the expected result is that no risk remains High. Leadership should formally accept any remaining Medium risks and record the acceptance with a named approver and review date.
