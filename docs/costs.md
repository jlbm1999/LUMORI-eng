# Costs

[← Back to the README](../README.md)

The architecture is **100% serverless and pay-per-use**: there are no instances, NAT Gateways, load balancers or public IPs billed by the hour. With the traffic of a corporate website, almost everything fits within the AWS free tiers and **the only significant fixed cost is the WAF**.

## Monthly breakdown in production

Estimate based on public AWS prices (`eu-west-1` / `us-east-1`) and traffic of up to a few tens of thousands of visits per month.

| Service | What is paid for | Estimated cost |
|---|---|---|
| **AWS WAF** | $5 per WebACL + $1 per rule (4 rules) + $0.60 per million requests | **~$9** |
| CloudFront | Always-free tier: 1 TB of data transfer out and 10 M requests per month | $0 |
| S3 | ~4 MB of website + old versions (expire after 30 days) | < $0.01 |
| Lambda | Always-free tier: 1 M invocations and 400,000 GB-s | $0 |
| API Gateway (HTTP API) | ~$1 per million requests; only form submissions reach it | < $0.01 |
| SES | $0.10 per 1,000 emails | < $0.01 |
| CloudWatch Logs · X-Ray | Under 5 GB of logs and 100,000 traces per month | $0 |
| SSM Parameter Store | Standard parameter encrypted with the AWS managed key | $0 |
| ACM · CloudFormation · CloudFront invalidations | Public certificates and stacks at no cost; `/*` counts as a single path (1,000 free per month) | $0 |
| **AWS total** | | **~$9–10/month** |

> [!IMPORTANT]
> **The WAF accounts for around 90% of the bill.** The four rules add up to 927 WCU, below the 1,500 included in the base price, so they generate no extra capacity charges.

## Costs outside AWS

| Item | Cost |
|---|---|
| `lumori.es` domain (external registrar, DNS included) | Annual renewal at the registrar's rate |
| hCaptcha | Free plan |
| GitHub Actions | Within the free minutes for private repos |
| Route 53 (optional, if DNS is migrated) | $0.50/month per hosted zone; *alias* queries to CloudFront are free |

## Staging

Staging deploys neither the WAF nor a custom domain, so everything stays within the free tiers: **~$0/month**. On top of that, `destroy.sh` removes it completely when it is not in use.

## How it scales

- The fixed cost (WAF) **does not change with traffic**. The variable cost starts to show from hundreds of thousands of visits per month, once CloudFront data transfer out exceeds 1 TB.
- The contact form is the only part with compute. Even under a flood of submissions, API Gateway *throttling* (2 rps, burst of 10) and the WAF *rate limit* cap spending on Lambda and SES.
- The CloudFront cache (`CachingOptimized`) means almost no requests reach S3.

## Spending control

The account has an **AWS Budget of $15/month** configured, which sends an alert if spending goes above that amount. The threshold sits slightly above the normal production cost (~$9–10/month), so any unexpected spending is caught early, without waiting for the bill.

## Possible optimisations

> [!TIP]
> **CloudFront flat-rate plans.** AWS offers monthly plans that bundle CloudFront and WAF (including a free tier with request and data transfer allowances). For a website of this size they can bring the production cost down to $0/month. Before switching, it is worth checking that the included allowances and rules cover this use case.

> [!NOTE]
> Indicative estimate based on public AWS prices; final amounts depend on actual traffic and on pricing changes. Check the [AWS Pricing Calculator](https://calculator.aws/) for up-to-date figures.
