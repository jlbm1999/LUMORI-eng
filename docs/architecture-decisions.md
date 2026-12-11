# Architecture decisions

[← Back to the README](../README.md)

Lumori follows a very common AWS pattern for corporate websites: **a static site served from the edge with a minimal serverless backend**, all defined as code. The design follows the recommendations of the [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) and the best-practice guides for each service, scaled to the actual size of the project.

---

## Key characteristics

| Characteristic | What it means |
|---|---|
| **Serverless and pay-per-use** | There are no servers or resources running permanently. Lambda, API Gateway, S3 and CloudFront only charge for what is used. |
| **A single entry point at the edge** | CloudFront receives all traffic: it serves the website and routes the form to the backend, with the WAF in front and security headers on every response. |
| **Private origin** | The S3 bucket is not public: only CloudFront can read it, through Origin Access Control. |
| **Infrastructure as code** | Three CloudFormation stacks, separated by responsibility and reused in staging and production with different parameters. |
| **Layered security** | WAF, mandatory HTTPS, throttling, server-side validation, hCaptcha, least privilege and secrets in SSM. Each layer assumes the previous one may fail. |
| **Minimal maintenance** | There are no operating systems to patch and no capacity to size. Operations come down to deploying changes. |

---

## Why it fits Lumori

**Cost matched to the size of the business.** With the traffic of a corporate website, almost everything fits within the AWS free tiers. Production costs around **$9–10/month**, almost all of it for the WAF, and staging practically nothing. It can be destroyed and recreated with a single command, and an **AWS Budget of $15/month** flags any deviation ([cost details](costs.md)).

**Strong security at low cost.** The attack surface is small: a static website and a single API route. With no servers, the risks around patching and remote access disappear. The WAF, encryption in transit and at rest, and scoped permissions come built into the templates, so they do not depend on configuring anything by hand.

**Fast everywhere.** CloudFront caches content close to the user, compresses responses and uses HTTP/2 and HTTP/3. The backend only runs when someone submits the form.

**Reliable with no extra effort.** The managed services already spread the load across Availability Zones. There are timeouts on every hop, limited retries and throttling that caps abuse. The website can be regenerated from git at any time.

**Easy for one person to run.** Everything is deployed with a script and versioned templates. Staging allows every change to be tested before production, and every PR goes through automated security analysis.

**Efficient.** Resources are only consumed when there are requests. The cache avoids repeated work and staging takes up nothing while it is not in use.

---

## Drawbacks and what was not applied

### Limitations of the pattern itself

- **AWS lock-in.** CloudFront, Lambda and API Gateway do not move as-is to another provider. For a website of this size this is accepted in exchange for not maintaining any infrastructure of its own.
- **Cold starts.** The first request after a period of inactivity takes a little longer to respond. On a contact form it goes unnoticed.
- **Limited dynamic functionality.** The pattern is designed for static content with little server logic. If the website needed users, payments or an admin panel, pieces such as a database or authentication would have to be added.
- **Fixed cost of the WAF.** It is the only item that does not depend on traffic and it makes up almost the whole bill. It was accepted because it protects both the website and the form.

### Improvements that were left out

Lumori is a **small corporate website with little traffic and low exposure**: it has no registered users, no payments and no customer database. That is why the aim was a solid, secure foundation **without a large investment** in either money or maintenance. The following practices are mostly intended for critical workloads or large teams. They are identified for when the project grows:

| Improvement | Why it was not applied (for now) |
|---|---|
| **Separate AWS accounts** for staging and production | It requires managing AWS Organizations and cross-account permissions. For one person and two small environments, separating them by names, tags and stacks is enough. |
| **Technical alarms and alerts** (errors, WAF blocks) | At this volume the logs can easily be reviewed by hand. Spending, on the other hand, is monitored: the account has an [AWS Budget of $15/month](costs.md#spending-control). |
| **Access logs** for CloudFront, S3 and API Gateway | They add storage and, above all, need someone to analyse them. The Lambda logs and WAF metrics cover the essentials. |
| **All API traffic through CloudFront** | In production, the API was protected by throttling, server-side validation and hCaptcha, but its direct URL did not go through the WAF. The public version now solves this with a secret header between CloudFront and the Lambda (see [Security](security.md#hardening-in-the-public-version)). |
| **Continuous deployment and functional tests** | Deployments are infrequent and launched by hand with a script tested in staging. Automating them from CI would mean managing AWS credentials in GitHub (for example, with OIDC). |
| **Code review by a second person** | It is a one-person project. PRs go through automated checks, but nobody else reviews them. |
| **Optimised images** (WebP/AVIF, responsive sizes) | Some images are PNGs of up to 1 MB. CloudFront caches them, but converting them would reduce the page weight. |
| **Incident response and disaster recovery plans** | The website is regenerated from git and there is no data of its own to recover. A formal plan makes sense with customer data or a committed SLA. |

<sub>References: [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) · [Security best practices for S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) · [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) · [CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html) · [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)</sub>
