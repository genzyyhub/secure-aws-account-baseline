# Secure AWS Account Baseline

A documented checklist of the hardening steps I applied to a fresh AWS account as the first
project in my cloud security journey. Goal: an account that is safe to build on — root locked
down, non-root admin access, full audit logging, and cost guardrails.

## What this account has
| Control | Status | Why it matters |
|---|---|---|
| Root MFA enabled | ✅ | Root is unrestricted; MFA stops takeover if the password leaks. |
| No root access keys | ✅ | Programmatic root keys are the worst thing to leak — none exist. |
| IAM admin user (non-root) | ✅ | Daily work happens as a named identity, not root. |
| MFA on IAM admin user | ✅ | Protects the day-to-day admin identity too. |
| CloudTrail (all regions) | ✅ | Every API call is logged for audit and incident response. |
| Budget alarm | ✅ | Emails me if monthly spend crosses the threshold. |

## IAM mental model (what I learned)
- IAM is **deny-by-default**; an explicit **Deny** always overrides an Allow.
- **User** = long-lived person identity. **Role** = assumed, short-lived credentials via STS (preferred).
- **Identity policy** attaches to the identity; **resource policy** attaches to the resource (e.g. S3 bucket policy) and enables cross-account access.

## Verify
```bash
aws sts get-caller-identity   # Arn ends in :user/<admin>, never :root
aws cloudtrail describe-trails --query 'trailList[].Name'
```

## Next steps
- Phase 2: 3-tier VPC + least-privilege IAM, secure S3 data store.

---
*Part of my 8-month cloud security roadmap. Built by Aryan Pandey.*
