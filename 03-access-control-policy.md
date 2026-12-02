# Access Control Policy

**Company:** Northwind Cloud Analytics, Inc. (fictional)
**Policy owner:** IT Lead | **Approver:** Head of Operations
**Version:** 1.0 | **Effective date:** January 1, 2027 | **Next review:** January 2028

## 1. Purpose

To make sure access to company systems and customer data is limited to authorized people, for approved purposes, and only as long as needed.

## 2. Scope

Applies to all employees, contractors and third parties who use Northwind systems, including the AWS production environment, corporate SaaS tools, source code repositories and company laptops.

## 3. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| IT Lead | Owns this policy, provisions and removes access, runs access reviews |
| Managers | Approve access requests for their team and complete quarterly reviews |
| All users | Protect credentials, report suspected compromise, use access only for work |
| Compliance Lead | Keeps evidence and checks the policy is followed |

## 4. Policy Statements

### 4.1 Least privilege
Users receive the minimum access needed to do their jobs. Access is granted by role, not by individual request, wherever possible.

### 4.2 Authentication
- Multi-factor authentication (MFA) is **required** for all accounts, including email, identity provider, cloud console and source control.
- Phishing-resistant MFA (security keys or passkeys) is required for administrators.
- Passwords must be at least 14 characters and stored in the company password manager. Shared passwords are not allowed.

### 4.3 Access requests and approval
- Access requests must be submitted through the ticketing system and approved by the user's manager and, for production or customer data, by the system owner.
- Every approval is recorded in the ticket as audit evidence.

### 4.4 Joiners, movers and leavers
- **Joiners:** Access is provisioned based on the user's role within 2 business days of their start date.
- **Movers:** Access that no longer matches the new role is removed within 5 business days of the change.
- **Leavers:** All access is disabled on or before the last working day (same day for involuntary terminations), and company devices are collected.

### 4.5 Privileged access
- Administrator access is limited to named individuals with a business need.
- Admin actions use separate admin accounts or just-in-time elevation, not everyday accounts.
- Privileged activity is logged and reviewed monthly.

### 4.6 Access reviews
- Managers and system owners review user access **quarterly**.
- Unneeded access is removed within 10 business days of the review.
- Review results and sign-offs are retained as evidence for at least 12 months.

### 4.7 Remote access
Access to production systems requires a managed, encrypted device and MFA. Access from untrusted or unmanaged devices is not permitted.

### 4.8 Logging
Authentication events and privileged actions are logged centrally and retained for at least 12 months.

## 5. Exceptions

Exceptions require written approval from the Head of Operations, a documented business reason, compensating controls, and an expiration date no longer than 90 days.

## 6. Enforcement

Violations may result in access revocation and disciplinary action, up to and including termination of employment or contract.

## 7. Related Frameworks

| Requirement | NIST CSF 2.0 | SOC 2 |
|---|---|---|
| MFA and authentication | PR.AA | CC6.1 |
| Provisioning and removal | PR.AA | CC6.2 |
| Least privilege and RBAC | PR.AA | CC6.3 |
| Access reviews | PR.AA | CC6.2, CC6.3 |
| Logging and monitoring | DE.CM | CC7.2 |

## 8. Version History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | December 2026 | Kaelee Fall | Initial draft |
