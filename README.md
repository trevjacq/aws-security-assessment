# AWS IAM Security Assessment — Prowler v4.6.0

**Author:** Trevor Young  
**Date:** May 2026  
**Tools:** Prowler v4.6.0, AWS CLI, Python 3.11  
**Scope:** AWS IAM (S3 included, no buckets found)  
**Account:** Personal AWS lab environment  

---

## Overview

Performed a baseline AWS security assessment against a personal AWS account using Prowler, an open-source cloud security scanner trusted by enterprise security teams. The goal was to identify IAM misconfigurations and validate the account's security posture against industry benchmarks including CIS AWS Foundations.

**63 checks executed in 17 seconds across all regions.**

| Result | Count | Percentage |
|--------|-------|------------|
| Passed | 19 | 54.29% |
| Failed | 16 | 45.71% |
| Total Resources Scanned | 10 | — |

---

## Environment & Tools

| Component | Detail |
|-----------|--------|
| Scanner | Prowler v4.6.0 |
| Cloud Provider | AWS |
| Services Scanned | IAM, S3 |
| Regions | All |
| Scan User | `prowler-scanner` (read-only IAM user) |
| Policies Attached | `SecurityAudit`, `ViewOnlyAccess` |
| Output Formats | JSON-OCSF, CSV, HTML |

**Security note:** A dedicated read-only IAM user (`prowler-scanner`) was created specifically for this assessment following the principle of least privilege. The root account was not used. Console access was disabled on the scanner user.

---

## Methodology

1. Created a dedicated IAM user (`prowler-scanner`) with read-only permissions (`SecurityAudit` + `ViewOnlyAccess` policies)
2. Configured AWS CLI with scoped credentials
3. Deployed Prowler v4.6.0 in an isolated Python 3.11 virtual environment
4. Executed a targeted scan against IAM and S3 services
5. Analyzed findings by severity and mapped to remediation steps
6. Prioritized findings by risk impact

---

## Findings Summary

### Critical Severity

#### 1. Root account MFA not enabled
- **Check ID:** `iam_root_mfa_enabled`
- **Resource:** `arn:aws:iam::696860996233:root`
- **Status:** FAIL
- **Description:** The AWS root account does not have multi-factor authentication enabled. The root account has unrestricted access to all resources in the account. If the root credentials are compromised, an attacker gains complete control of the environment with no ability to restrict access.
- **Risk:** An attacker who obtains the root email and password can access, modify, or delete all resources, incur unlimited charges, and lock out the legitimate account owner.
- **Remediation:**
  1. Log in to the AWS Console as root
  2. Navigate to **My Security Credentials** (top-right dropdown)
  3. Expand **Multi-factor authentication (MFA)**
  4. Click **Assign MFA device**
  5. Select **Authenticator app** (Google Authenticator, Authy, or similar)
  6. Scan the QR code and enter two consecutive codes to confirm
- **CIS Benchmark:** CIS AWS Foundations 1.5 — Enable MFA for the root account
- **Effort to fix:** Low (5 minutes)

---

#### 2. Root account hardware MFA not enabled
- **Check ID:** `iam_root_hardware_mfa_enabled`
- **Resource:** `arn:aws:iam:us-east-1:696860996233:mfa`
- **Status:** FAIL
- **Description:** The root account does not have a hardware MFA device (such as a YubiKey or AWS-provided hardware token) enrolled. Hardware MFA is more phishing-resistant than software authenticator apps.
- **Risk:** Software-based TOTP apps can be bypassed in sophisticated phishing attacks that intercept OTP codes in real time. Hardware tokens are not susceptible to this attack vector.
- **Remediation:**
  - For enterprise environments: purchase a FIDO2-compatible hardware key (YubiKey 5 series recommended) and enroll it as the root MFA device
  - For personal/lab environments: a software authenticator app (per finding #1) is an acceptable and significant security improvement
- **CIS Benchmark:** CIS AWS Foundations 1.6 — Hardware MFA for root
- **Effort to fix:** Low–Medium (depends on hardware procurement)

---

### Medium Severity

#### 3. IAM user `prowler-scanner` has no hardware MFA
- **Check ID:** `iam_user_hardware_mfa_enabled`
- **Resource:** `arn:aws:iam::696860996233:user/prowler-scanner`
- **Status:** FAIL
- **Description:** The `prowler-scanner` IAM user does not have any MFA device enrolled.
- **Risk in context:** This user has no console access (console login is disabled) and is used only for programmatic API access via CLI. The real-world risk is lower than it appears — MFA on console access is the primary control, and this user has no console access. However, best practice recommends MFA or short-lived credentials (via IAM roles and STS) for all IAM identities.
- **Remediation (best practice):**
  - For production environments: replace long-term access keys with short-lived credentials using IAM roles and `aws sts assume-role`
  - For this lab: acceptable to leave as-is given the read-only scope and no console access
- **Effort to fix:** Medium

---

### Low Severity

#### 4. No SAML identity provider configured
- **Check ID:** `iam_check_saml_providers_sts`
- **Resource:** `arn:aws:iam::696860996233:root`
- **Status:** FAIL
- **Description:** No SAML identity provider is configured, meaning users cannot authenticate via federated identity (e.g., Active Directory, Okta, or Google Workspace SSO).
- **Risk in context:** Expected finding for a personal AWS account. SAML federation is an enterprise pattern for organizations managing many users. No remediation required for this environment.
- **Remediation (enterprise context):** Integrate an IdP (Okta, Azure AD, Google Workspace) via AWS IAM Identity Center to enable SSO and eliminate the need for individual IAM users.
- **Effort to fix:** High (requires enterprise IdP)

---

## Passed Checks (Key Highlights)

| Check | Finding | Why It Matters |
|-------|---------|----------------|
| `iam_no_root_access_key` | Root has no active access keys | Prevents programmatic root access — a critical baseline control |
| `iam_user_administrator_access_policy` | `prowler-scanner` has no admin policy | Confirms least privilege was correctly applied |
| `iam_user_mfa_enabled_console_access` | `prowler-scanner` has no console password | No console access = no console MFA needed |
| `iam_avoid_root_usage` | Root not accessed in last 1 day | Root account is not being used for day-to-day operations |
| `iam_policy_cloudshell_admin_not_attached` | CloudShellFullAccess not attached to any entity | Prevents unrestricted shell access to AWS environment |

---

## Risk Prioritization Matrix

| Priority | Finding | Effort | Impact |
|----------|---------|--------|--------|
| 1 — Fix immediately | Root MFA not enabled | Low | Critical |
| 2 — Fix soon | Root hardware MFA | Medium | Critical |
| 3 — Best practice | Scanner user MFA / rotate to role-based auth | Medium | Medium |
| 4 — Not applicable | SAML provider | High | Low |

---

## Remediation Plan

### Immediate action (< 1 hour)
Enable MFA on the root account using an authenticator app. This single change addresses both critical findings and is the highest-impact security improvement available.

### Short term
Evaluate replacing the `prowler-scanner` long-term access keys with a short-lived credential approach using IAM roles. This eliminates the risk of key exposure entirely.

### Ongoing
- Run Prowler scans on a scheduled basis (weekly or after infrastructure changes)
- Expand scan scope to include EC2, VPC, CloudTrail, and Config when resources are added
- Track findings over time to measure security posture improvement

---

## Key Takeaways

- **Least privilege works.** The `prowler-scanner` user passed all permission-scope checks because it was correctly scoped to read-only access from the start.
- **MFA is the #1 IAM control.** Both critical findings are MFA gaps. Enabling root MFA is a 5-minute fix that closes the most severe attack surface in the account.
- **A fresh AWS account still has findings.** Even with no workloads deployed, 16 IAM checks failed — demonstrating why baseline security assessments matter before deploying any resources.
- **Read-only scanning is safe and effective.** Prowler executed 63 checks without modifying any resources, making it suitable for production environments.

---

## Tools & References

- [Prowler GitHub](https://github.com/prowler-cloud/prowler)
- [CIS AWS Foundations Benchmark](https://www.cisecurity.org/benchmark/amazon_web_services)
- [AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [MITRE ATT&CK T1078 — Valid Accounts](https://attack.mitre.org/techniques/T1078/)

---

*Assessment performed in a personal AWS lab environment for portfolio and skill development purposes.*
