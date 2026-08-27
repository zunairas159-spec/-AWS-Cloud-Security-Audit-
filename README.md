# AWS Cloud Security Audit — Cybersecurity Internship (Task 2)

## Overview
This project documents a cloud security audit performed on an AWS sandbox environment ("Sky is the Limit") as part of a cybersecurity internship. It covers IAM review, least-privilege access, logging, backups, web application firewall (WAF) configuration, and a reference to a public cybersecurity dataset from AWS Open Data.

## Objectives
- Review and harden IAM access
- Enable centralized logging for auditability
- Configure backups for data resilience
- Protect a web-facing resource with a WAF
- Reference a real-world public dataset relevant to cloud security

## Steps Performed

### 1. AWS Account Setup
Provisioned an AWS account through the training sandbox environment and logged into the AWS Management Console.

### 2. IAM & Account Security Audit
Reviewed IAM users and found **zero standing IAM users** — in line with AWS best practice, which recommends federated/team-based access over long-lived IAM credentials.

### 3. Least-Privilege IAM Policy
Created a purpose-specific IAM user, `s3-readonly-auditor`, with only the `AmazonS3ReadOnlyAccess` managed policy attached — no admin or write permissions.

### 4. CloudTrail Logging
Enabled a multi-region CloudTrail trail, `security-audit-trail`, confirmed in an active **Logging** state. This served as the log source for the audit.

### 5. Backup Configuration (AWS Backup)
Cross-region S3 replication wasn't possible because the sandbox blocked switching AWS regions. Pivoted to **AWS Backup**: created a backup vault and a daily backup plan (35-day retention), with an S3 bucket assigned as a protected resource.

### 6. Web Application Firewall (WAF)
Created a WAF Web ACL, `internee-pk-security-waf`, via the classic Web ACL flow. Configured a multi-layer rule set:
- Anti-DDoS protection
- IPv4/IPv6 allow/block rules
- Geo-filtering
- Rate-based rules

### 7. AWS Open Data Reference
Referenced the **NapierOne Mixed File Dataset** from AWS Open Data — tagged for cybersecurity, digital forensics, malware, and ransomware research (500,000+ files across 44 file types).

### 8. Documentation & Submission
Compiled all findings — IAM audit, CloudTrail, Backup, WAF, and the dataset reference — into a full report with screenshots and an honest troubleshooting section covering the region-switching limitation.

## Troubleshooting Notes
- **Region switching was blocked** in the sandbox environment, which prevented true cross-region S3 replication. AWS Backup was used as the resilience solution instead.
- The newer WAF setup wizard required a live resource to attach to, so the classic Web ACL creation flow was used instead.

## Tech Stack / Services Used
- AWS IAM
- AWS CloudTrail
- AWS Backup
- AWS WAF
- AWS Open Data

## Author
Cybersecurity Internship — Task 2 submission

## License
This repository is for educational/internship purposes.
