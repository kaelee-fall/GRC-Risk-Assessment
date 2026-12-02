# GRC Project: Risk Assessment & Control Mapping (NIST CSF 2.0 / SOC 2)

**Live demo:** https://kaelee-security-demo.streamlit.app

A hands-on governance, risk and compliance (GRC) project built around a **fictional** company. It shows how I identify and score risks, map security controls to recognized frameworks, find gaps, and write policy.

> **Note:** Northwind Cloud Analytics, Inc. is a made-up company used for learning and portfolio purposes. No real organization, client or confidential information is used. This is not legal or audit advice.

## Scenario

Northwind Cloud Analytics is a 60-person B2B SaaS startup that hosts customer analytics data in AWS. Enterprise prospects are now asking for a **SOC 2 Type II** report, and leadership wants to know where the company stands and what to fix first.

## What's in this repo

| File | What it shows |
|---|---|
| [`01-risk-assessment.md`](01-risk-assessment.md) | Scope, scoring method (5x5 likelihood x impact), and a 10-item risk register with treatment plans |
| [`02-control-mapping.md`](02-control-mapping.md) | Controls mapped to NIST CSF 2.0 and SOC 2 Trust Services Criteria, with current state and gaps |
| [`03-access-control-policy.md`](03-access-control-policy.md) | A policy document covering least privilege, MFA, onboarding/offboarding and access reviews |

## Frameworks used

- NIST Cybersecurity Framework (CSF) 2.0
- SOC 2 Trust Services Criteria (Security, Availability)

## Key findings (summary)

- 6 of 10 risks rated **High**, driven by phishing, stale access, cloud misconfiguration, patching, vendors and logging.
- Biggest control gaps: access reviews, centralized logging/alerting, and a tested incident response plan.
- Recommended first 90 days: enforce MFA everywhere, start quarterly access reviews, centralize logs, and run an incident response tabletop.

## What I learned

The biggest thing I took from this project is how much GRC comes down to documentation and evidence. A control only counts if you can prove it exists, so I focused on writing things down clearly. I also learned that one control, like MFA, can satisfy several frameworks at once, so mapping NIST CSF to SOC 2 side by side saved a lot of duplicate work. The risk scoring taught me that part of the job is judgment, and being able to explain why you rated something the way you did matters as much as the number.

## Tools

Markdown, spreadsheets for scoring, NIST CSF 2.0 and AICPA SOC 2 criteria as references.
