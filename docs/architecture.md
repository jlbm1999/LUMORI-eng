# Architecture

[← Back to the README](../README.md)

## Overview

![Lumori architecture on AWS](img/aws-architecture.png)


## CloudFront routing

![CloudFront routing](img/cloudfront-routing.png)

| Behavior | Origin | Methods | Cache | Origin Request Policy |
|---|---|---|---|---|
| `Default (*)` | S3 via OAC | GET, HEAD, OPTIONS | `CachingOptimized` | `CORS-S3Origin` |
| `/contact` | API Gateway | All (POST + preflight) | `CachingDisabled` | `AllViewerExceptHostHeader` |

Both behaviors apply the **same security headers policy**, so the API also responds with HSTS, CSP, etc.

## CloudFormation stacks

The infrastructure is split into three stacks, each with a single responsibility. They are deployed in order and **each stack's outputs feed the next one**.

![CloudFormation stacks](img/cloudformation-stacks.png)

### Why three stacks?

- **Region constraint.** A WAF WebACL for CloudFront must live in `us-east-1`, while the rest of the workload lives in `eu-west-1`. That requires a separate stack.
- **Cost per environment.** The WAF is only deployed in production. Because it has its own stack, staging simply skips it.
- **Different lifecycles.** The backend (Lambda/API) and the hosting (S3/CloudFront) change at different paces. Separating them reduces the blast radius of each deployment.

> [!WARNING]
> A WAF WebACL for CloudFront must be deployed in `us-east-1`, even if the rest of the infrastructure is in `eu-west-1`. If it is created in another region, CloudFront cannot associate it.

### Parameters

Every stack receives `Environment` (`stg` | `prod`) and `ProjectName`. These are used to build resource names (`<env>-<project>-<resource>`) and the `IsProd` conditions, which adjust:

| Resource | stg | prod |
|---|---|---|
| Lambda log retention | 14 days | 90 days |
| Bucket `DeletionPolicy` | `Delete` | `Retain` |
| WAF | — | ✔ |
| Custom domain + ACM | — | ✔ |

In addition, `03-hosting` includes a **validation rule** (`Rules`) that makes the deployment fail before anything is created if a domain is given without its ACM certificate.
