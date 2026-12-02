# Control Mapping: NIST CSF 2.0 to SOC 2

**Company:** Northwind Cloud Analytics, Inc. (fictional) | **Version:** 1.0 | **Prepared:** December 2026

This table maps selected controls to **NIST CSF 2.0** categories and **SOC 2 Trust Services Criteria**, records the assumed current state, and lists the gap and action needed. It shows how one control can support more than one framework.

**Current state key:** Implemented | Partial | Not implemented

| # | Control | NIST CSF 2.0 | SOC 2 | Current state | Gap / Action | Priority |
|---|---|---|---|---|---|---|
| 1 | Security roles, responsibilities and leadership oversight defined | GV.RR, GV.OC | CC1.2, CC1.3 | Partial | Name a security owner and document responsibilities | Medium |
| 2 | Formal risk assessment performed at least annually | GV.RM, ID.RA | CC3.2, CC3.3 | Partial | Adopt this risk register; schedule semiannual review | High |
| 3 | Asset inventory (systems, data, SaaS apps) | ID.AM | CC6.1 | Partial | Build a maintained inventory with owners | Medium |
| 4 | MFA enforced for all users and admins | PR.AA | CC6.1 | Partial | Enforce MFA for 100% of accounts, prefer phishing-resistant methods | High |
| 5 | Joiner/mover/leaver process; access removed on termination | PR.AA | CC6.2 | Partial | Tie offboarding to HR with a same-day deprovisioning checklist | High |
| 6 | Least-privilege, role-based access | PR.AA | CC6.3 | Partial | Define roles; remove standing admin access | High |
| 7 | Quarterly user access reviews | PR.AA | CC6.2, CC6.3 | Not implemented | Start quarterly reviews with manager sign-off and evidence | High |
| 8 | Security awareness and phishing training | PR.AT | CC1.4, CC2.2 | Partial | Annual training plus phishing simulations; track completion | Medium |
| 9 | Encryption of data at rest and in transit | PR.DS | CC6.1, CC6.7 | Implemented | Maintain evidence (AWS config, TLS settings) | Low |
| 10 | Full-disk encryption and MDM on laptops | PR.DS, PR.PS | CC6.7 | Partial | Enforce through MDM; report on compliance monthly | Medium |
| 11 | Vulnerability scanning and patch management with SLAs | ID.RA, PR.PS | CC7.1 | Not implemented | Deploy scanner; set patch SLAs; track exceptions | High |
| 12 | Change management with peer review and approval | PR.PS | CC8.1 | Implemented | Keep pull-request approvals and deployment records as evidence | Low |
| 13 | Centralized logging and security alerting | DE.CM, DE.AE | CC7.2 | Not implemented | Enable CloudTrail org-wide, centralize logs, alert on critical events | High |
| 14 | Documented and tested incident response plan | RS.MA, RS.CO | CC7.3, CC7.4 | Not implemented | Write plan, define severity levels, run a tabletop exercise | High |
| 15 | Backups and tested recovery | PR.IR, RC.RP | A1.2, A1.3 | Partial | Automate backups; test restores quarterly and keep results | Medium |
| 16 | Third-party / vendor risk management | GV.SC | CC9.2 | Not implemented | Create vendor inventory; risk-rate vendors; review critical ones annually | Medium |

## Gap Summary

| Current state | Count |
|---|---|
| Implemented | 2 |
| Partial | 9 |
| Not implemented | 5 |

Controls 9 and 12 are implemented. Controls 7, 11, 13, 14 and 16 are not implemented. The remaining nine are partial.

## Observations

- Access control (rows 4-7) is the largest cluster of gaps and maps to the most frequently tested SOC 2 criteria (CC6.x), so it's the right first priority.
- Rows 13 and 14 (logging and incident response) are common reasons audits find exceptions, since evidence of alerts and testing has to exist before the audit period starts.
- Collecting evidence (screenshots, exports, tickets) from day one makes the eventual Type II audit much easier.

## References

- NIST Cybersecurity Framework 2.0 (nist.gov/cyberframework)
- AICPA SOC 2 Trust Services Criteria
