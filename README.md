# LenzOne

**A service-management platform for managed AKS operations.** LenzOne standardizes how operations teams take in
requests, get approvals, execute infrastructure changes, and verify the results, and it keeps the audit evidence
for each step.

I design and build it hands-on: application code, Azure infrastructure as code, and the CI/CD pipeline.

> The product source is private. This repository is a short public overview for portfolio review.
> A live walkthrough is available on request.

## Overview

| | |
|---|---|
| Role | Architect and hands-on developer |
| Period | October 2026 – present |
| Scale | 960+ commits, 60+ backend service domains |
| Backend | Python, FastAPI, PostgreSQL |
| Frontend | Nuxt 3, Vue 3, Vuetify |
| Infrastructure | Terraform on Azure (Container Apps, PostgreSQL Flexible Server, Key Vault, Container Registry, Application Gateway WAF) |
| CI/CD | Azure Pipelines with SBOM generation, image scanning and signing, and approval-gated releases |
| Status | DEV running on Azure; staging and production defined in Terraform |

## Architecture

```mermaid
flowchart LR
  user([Operators]) -->|HTTPS| agw[Application Gateway WAF]
  subgraph vnet[Azure VNet - private endpoints]
    agw --> fe[Frontend<br/>Container App]
    fe --> be[Backend API<br/>Container App]
    be --> pg[(PostgreSQL)]
    be --> kv[Key Vault]
  end
  be -.-> mon[Azure Monitor]
```

## Highlights

- **Change governance:** intake → approval → execution → verification, with separation of duties and audit records.
- **Private by default:** data services behind private endpoints; secrets read from Key Vault with managed identities.
- **Secure delivery:** every build produces an SBOM and a vulnerability scan; production releases deploy only an
  approved, signed build.

## Contact

InHwan Jung — Cloud Solution Architect (Azure, AKS, Platform Engineering), Seoul

© 2026 InHwan Jung. All rights reserved.
