# Lumori — Corporate website and AWS infrastructure

<p><a href="https://jlbm1999.github.io/LUMORI-eng/"><b>🌐 View the documentation as a web page →</b></a></p> <!-- web-link -->

> End-to-end personal project: design and development of the **Lumori** website (premium fragrance vending machines in Madrid nightlife venues) and of all the cloud infrastructure behind it, deployed as code on AWS.

This repository is a **technical showcase**. It explains what was built, how it is organised and why certain decisions were made.

> [!NOTE]
> The infrastructure code is available at [**lumori-templates-public**](https://github.com/jlbm1999/lumori-templates-public), a sanitized copy of the latest version of the original repository, which will not be published. The website code and the original graphic assets remain private. The **lumori.es** website is no longer available: the business ceased operating and its resources were decommissioned.

## Preview

<details>
<summary><b>▶ Watch a walkthrough of the website</b> (GIF, ~13 MB)</summary>
<br>

![Scrolling walkthrough of the Lumori website](docs/img/web/lumori-scroll.gif)

<sub>Desktop walkthrough of the landing page: hero, what Lumori is, how it works, venues, space for brands and contact form. Recorded from the last published version. The website itself is in Spanish.</sub>

</details>

---

## Business

**Lumori** installed **premium fragrance vending machines** in nightlife venues. Anyone could spray on a perfume worth more than €300 for a couple of euros. The process was simple: choose a fragrance, pay by card or phone (contactless) and the machine sprayed the perfume on the spot.

The machines were located in **nightclubs in Madrid**, and the model was designed to expand to hotels and gyms. There were two revenue streams: use of the machines and their role as **advertising space** for brands that wanted to reach that audience.

The website was the business's commercial shop window. It presented the product, showed where to find the machines and served as a contact channel for venues interested in installing one and for brands interested in advertising.

---

## Summary

| Area | What it includes |
|---|---|
| **Frontend** | Static landing page with semantic HTML5, CSS3 with custom properties and vanilla JavaScript. No framework and no build step. |
| **Backend** | Serverless contact form: API Gateway HTTP API → Lambda (Python 3.12) → Amazon SES. |
| **Hosting** | Private S3 bucket served only through CloudFront (OAC), HTTP/2 and HTTP/3, TLS 1.2+ and a custom domain. |
| **Security** | AWS WAF, security headers and CSP, hCaptcha, honeypot, throttling, least-privilege IAM and secrets in SSM. |
| **IaC** | 3 CloudFormation stacks with chained outputs and a deployment script for two environments (`stg` / `prod`). |
| **CI/CD** | GitHub Actions: secret scanning, cfn-lint, Checkov, Bandit, ShellCheck and automatic semantic versioning. |

---

## Architecture

![Lumori architecture on AWS](docs/img/aws-architecture.png)

<sub>Vector version: [`docs/img/aws-architecture.svg`](docs/img/aws-architecture.svg) · Icons: [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)</sub>


A single domain and a single CloudFront distribution serve **both the website and the API**. The `/contact` path is sent to API Gateway and everything else is served from S3. This way:

- the browser makes **same-origin** requests (no CORS issues and no need to expose the API URL);
- **a single WAF** protects both the website and the backend at the edge (in the [public version](#code-organisation-and-repositories), the Lambda also rejects requests that do not come through CloudFront);
- the S3 bucket is **not public**: only CloudFront can read it, thanks to Origin Access Control.

📄 More detail in [`docs/architecture.md`](docs/architecture.md).

---

## Documentation

| Document | Contents |
|---|---|
| [Architecture](docs/architecture.md) | Components, CloudFront routing and CloudFormation stacks. |
| [Contact form](docs/contact-form.md) | Complete flow of a request, with its validations and responses. |
| [Security](docs/security.md) | Defence in depth, layer by layer. |
| [Deployment and environments](docs/deployment.md) | The `deploy.sh` pipeline and the differences between staging and production. |
| [CI/CD](docs/ci-cd.md) | GitHub Actions workflows and automatic versioning. |
| [Frontend](docs/frontend.md) | Landing page structure, UX decisions and accessibility. |
| [Costs](docs/costs.md) | Monthly breakdown by service, staging versus production, and optimisations. |
| [Architecture decisions](docs/architecture-decisions.md) | Why this serverless pattern fits Lumori, its limitations and the improvements that were left out. |

---

## Tech stack

**Frontend:** HTML5 · CSS3 (custom properties, *mobile-first* responsive design) · JavaScript ES2020+ · Bootstrap 5 (grid) · Bootstrap Icons · AOS · Swiper · Google Fonts

**Cloud (AWS):** CloudFront · S3 · WAFv2 · API Gateway v2 (HTTP API) · Lambda · SES · SSM Parameter Store · IAM · CloudWatch Logs · X-Ray · ACM · CloudFormation

**Tooling:** Bash · AWS CLI · GitHub Actions · gitleaks · cfn-lint · Checkov · Bandit · ShellCheck

---

## Code organisation and repositories

| Repository | Contents | Visibility |
|---|---|---|
| [`lumori-templates-public`](https://github.com/jlbm1999/lumori-templates-public) | Infrastructure: CloudFormation templates, contact form Lambda, deployment scripts and workflows | **Public** |
| `lumori-templates` | Original infrastructure repository | Private (will not be published) |
| `lumori-web-page` | Frontend: HTML, CSS, JavaScript and brand assets | Private |

> [!IMPORTANT]
> [`lumori-templates-public`](https://github.com/jlbm1999/lumori-templates-public) is a **sanitized copy of the latest version** of `lumori-templates` (not a GitHub fork: the original is private and will not be published). In the copy, values specific to the AWS account (such as the ACM certificate) have been replaced with *placeholders*. Some security hardening that never reached production was added afterwards; it is described in [Security](docs/security.md#hardening-in-the-public-version).
>
> The frontend repository (`lumori-web-page`) is not published: it is a simple static landing page and its code has no particular technical relevance. You can see the result in the [preview](#preview), and it is described in [`docs/frontend.md`](docs/frontend.md).

```mermaid
flowchart LR
    subgraph WEB["📦 lumori-web-page"]
        direction TB
        W1["index.html"]
        W2["error.html (404)"]
        W3["styles/styles.css"]
        W4["js/scripts.js"]
        W5["assets/"]
        W6[".github/workflows"]
    end

    subgraph TPL["📦 lumori-templates · public as lumori-templates-public"]
        direction TB
        T1["cloudformation/<br/>01-waf-global<br/>02-contact-api<br/>03-hosting"]
        T2["src/lambda/<br/>contact-form-lambda.py"]
        T3["src/bash/<br/>deploy.sh · destroy.sh"]
        T4[".github/workflows"]
    end

    T3 -- "packages and deploys" --> T1
    T3 -- "uploads code" --> T2
    T3 -- "aws s3 sync + invalidation" --> WEB
```

The website and the infrastructure live in **separate repositories**: each has its own lifecycle and its own versioning (`vX.Y.Z`). The deployment script in `lumori-templates` takes the website from the sibling repository and publishes it.

---

## Highlights

- **Near-zero cost in staging.** The `stg` environment deploys neither the WAF nor a custom domain, and it can be destroyed completely with a single command (which also empties the bucket versions).
- **Protected production.** The bucket and its data are kept even if the stack is deleted (`DeletionPolicy: Retain`), the script asks for explicit confirmation and logs are retained for longer.
- **No secrets in the code.** The hCaptcha secret lives in SSM as a `SecureString` and the Lambda reads it at start-up, with an IAM permission limited to that parameter.
- **Friendly errors.** 403 and 404 responses from S3/OAC are rewritten to a custom 404 page.
- **Aligned with AWS Well-Architected.** The design follows AWS best practices, scaled to the size of the project. The [decisions and pending improvements](docs/architecture-decisions.md) are documented.
- **Security on every push.** Every PR to `main` goes through secret, IaC, Python and shell analysis. Every merge creates a semantic tag and a GitHub Release.

---

## Author

**José Luis Bernáldez Morales** — founder of Lumori. Design, development and infrastructure.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jlbernaldezmorales-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jlbernaldezmorales/)

---

<sub>© Lumori. All rights reserved. This repository is for portfolio purposes: it does not include source code or brand assets. The infrastructure code is published at [lumori-templates-public](https://github.com/jlbm1999/lumori-templates-public).</sub>
