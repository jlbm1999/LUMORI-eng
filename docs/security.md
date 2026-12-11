# Security

[← Back to the README](../README.md)

The project applies **defence in depth**: each layer assumes the previous one may fail.

![Defence in depth](img/security-layers.png)

## Edge: AWS WAF (production)

| Rule | Priority | Purpose |
|---|---|---|
| Rate-based per IP | 0 | Limits requests per IP over 5-minute windows. |
| `AWSManagedRulesCommonRuleSet` | 1 | Generic OWASP Top 10 protection. |
| `AWSManagedRulesKnownBadInputsRuleSet` | 2 | Known malicious payloads. |
| `AWSManagedRulesAmazonIpReputationList` | 3 | Blocks IPs with a bad reputation (botnets, scanners). |

Every rule publishes metrics to CloudWatch and keeps request samples.

## HTTP headers

They are applied through a CloudFront *Response Headers Policy*, to both the static website and the API:

| Header | Value / effect |
|---|---|
| `Strict-Transport-Security` | 1 year · `includeSubDomains` · `preload` |
| `Content-Security-Policy` | `default-src 'self'` with an explicit allow-list of CDNs and hCaptcha · `object-src 'none'` · `form-action 'self'` · `base-uri 'self'` |
| `X-Frame-Options` | `DENY` (anti-clickjacking) |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

## Storage

- The S3 bucket has **all of Block Public Access enabled**. Only the specific CloudFront distribution can read it, through an `AWS:SourceArn` condition in the bucket policy.
- **Encryption at rest** (SSE-S3) and **versioning**, with old versions expiring automatically after 30 days.
- In production the bucket is kept even if the stack is deleted.

## AWS account access

- **The root user is not used for work.** Following AWS best practices, the root credentials are not used for day-to-day tasks or for deployments.
- Account administration and deployments with `deploy.sh` are done with **IAM roles** that have the privileges needed for each task.
- That way, if a working session or set of credentials were ever compromised, the impact would be limited to what that role allows, never the whole account.

## Identity and secrets

![Lambda IAM permissions](img/security-iam.png)

- There are no credentials or secrets in the code or in the repos. The hCaptcha *site key* is public by design; the *secret key* only exists in SSM.
- The deployment scripts check that the secret exists before deploying production and refuse to deploy if it is missing.

## Form protection

- A honeypot that is invisible to people (and left out of the tab order).
- hCaptcha verified on the server.
- A client-side sending limit (60 s), only to improve UX; the real control is in the WAF and in API Gateway throttling.
- Length and format validation in the Lambda, independent of the client's.

## Hardening in the public version

After the website was retired, the copy published at [lumori-templates-public](https://github.com/jlbm1999/lumori-templates-public) received some hardening that **was never deployed to production**:

- **Origin verification.** CloudFront adds an `X-Origin-Verify` header to `/contact` with a random secret stored in SSM. The Lambda rejects (403) requests without it, so the direct API Gateway URL can no longer be used to bypass the WAF or the security headers.
  - *Known limitations:* the secret is static (generated once per environment, with no automatic rotation). Also, since it is passed as a `NoEcho` CloudFormation parameter, it ends up stored in the CloudFront distribution configuration, where anyone allowed to read it can see it. This is a common pattern and enough for this case; to rotate it, change the value in SSM and run `deploy.sh` again.
- **The captcha fails closed in production.** If the Lambda cannot read the hCaptcha secret, or it is still the staging *placeholder*, the request is rejected instead of skipping verification.
- **Tighter IAM.** The Lambda can only use `ses:SendEmail` (not `SendRawEmail`), and only with the sender's identity.
- **Stricter CI.** The Checkov action is pinned to a specific commit, and every skipped check has a written justification.

## Security in the development lifecycle

Every pull request to `main` automatically goes through:

| Tool | What it analyses |
|---|---|
| **gitleaks** | Secrets across the whole git history. |
| **cfn-lint** | Syntax and semantic errors in CloudFormation. |
| **Checkov** | Insecure configurations in the IaC. |
| **Bandit** | Vulnerabilities in the Lambda's Python code. |
| **ShellCheck** | Errors and bad practices in the Bash scripts. |

More detail in [CI/CD](ci-cd.md).
