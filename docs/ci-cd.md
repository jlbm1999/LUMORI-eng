# CI/CD

[← Back to the README](../README.md)

Both project repositories (website and infrastructure) use GitHub Actions with two workflows: **security checks** on every PR and **automatic versioning** on every merge to `main`. The infrastructure workflows can be seen in [lumori-templates-public](https://github.com/jlbm1999/lumori-templates-public/tree/main/.github/workflows).

## Workflow

```mermaid
gitGraph
    commit id: "base"
    branch feature
    checkout feature
    commit id: "change"
    commit id: "fix"
    checkout main
    merge feature id: "PR merge" tag: "v0.0.2"
    branch feature-2
    checkout feature-2
    commit id: "new feature [minor]"
    checkout main
    merge feature-2 tag: "v0.1.0"
```

```mermaid
flowchart LR
    PR["Pull request → main"] --> SC
    subgraph SC["Security checks (in parallel)"]
        direction TB
        G["gitleaks<br/>secrets in the history"]
        CL["cfn-lint<br/>CFN templates"]
        CK["Checkov<br/>IaC security"]
        BD["Bandit<br/>Python"]
        SH["ShellCheck<br/>Bash"]
    end
    SC -- "all OK" --> M["Merge to main"]
    M --> T["Auto-tag"]
    T --> R["GitHub Release vX.Y.Z"]
```

In the website repository only the secret scan runs; the other tools are specific to the infrastructure.

## Automatic semantic versioning

Every push to `main` creates an annotated tag and a GitHub Release. The type of bump is decided by the message of the last commit:

```mermaid
flowchart LR
    MSG["Commit message"] --> Q1{"contains [major]?"}
    Q1 -- "yes" --> MA["vX+1.0.0"]
    Q1 -- "no" --> Q2{"contains [minor]?"}
    Q2 -- "yes" --> MI["vX.Y+1.0"]
    Q2 -- "no" --> PA["vX.Y.Z+1 (patch)"]
    MA & MI & PA --> TAG["git tag -a + push"] --> REL["gh release create"]
```

- If there is no previous tag, it starts from `v0.0.0`.
- Token permissions are kept to the minimum: `contents: read` for the analyses and `contents: write` only for the job that creates tags.
