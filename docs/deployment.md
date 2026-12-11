# Deployment and environments

[← Back to the README](../README.md)

> [!TIP]
> The scripts and templates described here are published at [**lumori-templates-public**](https://github.com/jlbm1999/lumori-templates-public), a sanitized copy of the latest version of the original infrastructure repository.

The whole deployment is automated with a Bash script on top of the AWS CLI and CloudFormation. The same script serves both environments:

```bash
./deploy.sh stg                    # full staging
./deploy.sh prod                   # full production (asks for confirmation)
./deploy.sh prod --skip-waf        # reuses the already deployed WAF
./deploy.sh prod --website-only    # only uploads the website and invalidates the cache
./destroy.sh stg                   # removes all of staging (refuses to touch prod)
```

> [!CAUTION]
> `destroy.sh` refuses to touch production, and `deploy.sh prod` requires typing `yes` before it continues.

## The `deploy.sh` pipeline

```mermaid
flowchart TB
    START(["./deploy.sh &lt;env&gt;"]) --> PRE["Pre-flight checks<br/>AWS CLI · zip · credentials · account"]
    PRE --> CONF{"env = prod?"}
    CONF -- "yes" --> ASK["Explicit confirmation<br/>(type 'yes')"]
    CONF -- "no" --> SECRET
    ASK --> SECRET{"Does the secret<br/>exist in SSM?"}
    SECRET -- "no · stg" --> PH["Creates a placeholder<br/>(captcha disabled)"]
    SECRET -- "no · prod" --> FAIL(["✗ Abort"])
    SECRET -- "yes" --> WO
    PH --> WO{"--website-only?"}

    WO -- "yes" --> SYNC
    WO -- "no" --> WAFQ{"prod?"}
    WAFQ -- "yes" --> WAF["Stack 01 · WAF<br/>(us-east-1)"]
    WAFQ -- "no" --> PKG
    WAF --> PKG["Packages the Lambda (.zip)"]
    PKG --> API["Stack 02 · Contact API"]
    API --> CODE["Updates the Lambda code"]
    CODE --> HOST["Stack 03 · Hosting<br/>(receives ApiGatewayDomain + WAF ARN)"]
    HOST --> CORS["Sets ALLOWED_ORIGIN<br/>to the final domain"]
    CORS --> SYNC["aws s3 sync --delete<br/>(static website)"]
    SYNC --> INV["CloudFront invalidation /*"]
    INV --> DONE(["✓ Summary: URL, bucket, distribution"])
```

## Staging versus production

![Staging versus production](img/environments-stg-prod.png)

| | staging | production |
|---|---|---|
| WAF | No | Yes |
| Domain | `*.cloudfront.net` | custom domain |
| hCaptcha | Disabled | Enabled |
| S3 `DeletionPolicy` | `Delete` | `Retain` |
| Log retention | 14 days | 90 days |
| Approximate cost ([details](costs.md)) | ~$0/month | ~$9–10/month |

## Safe teardown of staging

`destroy.sh` leaves the account clean of staging resources:

```mermaid
flowchart LR
    G{"env = prod?"} -- "yes" --> X(["✗ Refuses"])
    G -- "no" --> C["Confirmation<br/>by typing the environment"]
    C --> E["Empties the bucket:<br/>objects, versions<br/>and delete markers"]
    E --> D3["Deletes stack 03"]
    D3 --> D2["Deletes stack 02"]
    D2 --> P["Deletes the SSM placeholder"]
    P --> OK(["✓ Environment removed"])
```

> [!NOTE]
> Emptying the versions before deleting is necessary because CloudFormation cannot delete a versioned bucket that still has content.

## DNS and domain

- The TLS certificate is issued in **ACM (us-east-1)** for the apex domain and its subdomains, and is validated through DNS.
- The distribution accepts both the apex domain and `www` as *aliases*.
- When it finishes, the script prints the final URL of the website and of the contact endpoint.
